# Java 에서 SDK 쓰기

[English](../UsingFromJava.md)

Java 로 작성한 앱에서 코루틴 대신 리스너로 SDK 를 씁니다.

## 개요

SDK 는 Kotlin 으로 작성되었고, Java 코드도 SDK 전부를 쓸 수 있습니다. 다만 Kotlin 플로우를 돌려주는
`Bodyfit.scan()` 과 `Bodyfit.measure()` 는 쓸 수 없으므로, Java 에서는 대신 `Bodyfit.startScan()` 과
`Bodyfit.startMeasure()` 를 호출합니다. 두 메서드는 같은 바디핏과 이벤트를 리스너로 알려 주고, 멈출 때
취소하는 `BodyfitTask` 를 돌려줍니다.

이 글은 Android Studio 의 Empty Views Activity 템플릿에 들어 있는 AppCompat 과 ViewModel 라이브러리를
씁니다. 각 단계는 다른 안내 글에서 Kotlin 으로 더 자세히 설명하며, 동작은 같습니다.

## 프로젝트 설정

[바디핏 시작하기](GettingStarted.md#add-the-sdk-to-your-project)에 나온 대로 저장소와 SDK 를 추가합니다.
Java 앱에서는:

- Kotlin Gradle 플러그인이 필요 없습니다. Kotlin 표준 라이브러리와 Kotlin 코루틴은 SDK 의 의존성으로 함께
  옵니다.
- Gradle 을 실행할 JDK 17 이상이 필요합니다. 앱의 `compileOptions` 는 Android Studio 프로젝트 템플릿처럼
  Java 11 로 두어도 됩니다.

공개 타입은 모두 `kr.bfit.bodyfit` 패키지에 있습니다.

## SDK 만들기

앱 전체에서 `Bodyfit` 을 하나만 만들어 `Application` 클래스에 두고, 이 클래스를 `AndroidManifest.xml` 에
`android:name=".MyApplication"` 으로 등록합니다.

```java
import android.app.Application;
import kr.bfit.bodyfit.Bodyfit;

public class MyApplication extends Application {
    private Bodyfit bodyfit;

    @Override
    public void onCreate() {
        super.onCreate();
        bodyfit = new Bodyfit(this);
    }

    public Bodyfit getBodyfit() {
        return bodyfit;
    }
}
```

`new Bodyfit(context)` 는 리스너 메서드를 메인 스레드에서 호출합니다. 다른 스레드를 쓰려면 `Executor` 를
넘기세요: `new Bodyfit(this, executor)`. 메인 스레드를 직접 넘기려면 `ContextCompat.getMainExecutor(this)`
를 씁니다.

## 블루투스 권한 요청하기

SDK 는 권한을 요청하지 않으므로, 바디핏을 찾거나 측정하기 전에 앱이 요청하세요. Android 버전마다 필요한
권한은 [블루투스 권한 요청하기](GettingStarted.md#request-bluetooth-permissions)를 참고하세요.

이 예제는 권한 런처를 `onCreate` 에서 등록합니다. 필드 초기화로도 동작하지만, JDK 21 이상에서는 javac 의
`-Xlint:all` 이 경고(`this-escape`)를 냅니다.

"내 바디핏 찾기" 버튼은 권한을 요청하고, 허용되면 찾기를 시작합니다. 이 화면은 찾기를 멈춘 오류에도
대응합니다. 사용자에게 블루투스를 켜 달라고 하거나, 권한을 다시 요청하거나, 위치 설정을 엽니다.

```java
import android.Manifest;
import android.bluetooth.BluetoothAdapter;
import android.content.Intent;
import android.net.Uri;
import android.os.Build;
import android.os.Bundle;
import android.provider.Settings;
import android.widget.Button;
import android.widget.LinearLayout;
import android.widget.TextView;
import androidx.activity.result.ActivityResultLauncher;
import androidx.activity.result.contract.ActivityResultContracts;
import androidx.appcompat.app.AppCompatActivity;
import androidx.core.app.ActivityCompat;
import androidx.lifecycle.ViewModelProvider;
import java.util.Map;
import kr.bfit.bodyfit.BodyfitError;

public class MeasureActivity extends AppCompatActivity {
    private ActivityResultLauncher<String[]> requestPermissions;
    private ActivityResultLauncher<Intent> enableBluetooth;
    private ScaleViewModel viewModel;
    private TextView statusText;
    private LinearLayout content;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        Button findButton = new Button(this);
        findButton.setText("내 바디핏 찾기");
        findButton.setOnClickListener(view -> onFindMyScaleClicked());
        statusText = new TextView(this);
        content = new LinearLayout(this);
        content.setOrientation(LinearLayout.VERTICAL);
        content.addView(findButton);
        content.addView(statusText);
        setContentView(content);

        viewModel = new ViewModelProvider(this).get(ScaleViewModel.class);
        viewModel.getStatus().observe(this, statusText::setText);
        viewModel.getError().observe(this, error -> {
            if (error != null) {
                viewModel.clearError();
                respond(error);
            }
        });

        // javac 의 this-escape 경고를 피하려고 onCreate 에서 등록합니다.
        requestPermissions = registerForActivityResult(
                new ActivityResultContracts.RequestMultiplePermissions(),
                results -> {
                    if (!results.containsValue(false)) {
                        viewModel.startScanning();
                    } else if (canAskAgain(results)) {
                        statusText.setText("바디핏을 찾으려면 근처 기기를 허용해 주세요.");
                    } else {
                        // 이제 설정에서만 허용할 수 있습니다. 이유를 설명한 뒤 openAppSettings() 를 호출하세요.
                        statusText.setText("설정에서 근처 기기를 허용해 주세요.");
                    }
                });
        enableBluetooth = registerForActivityResult(
                new ActivityResultContracts.StartActivityForResult(),
                result -> {
                    if (result.getResultCode() == RESULT_OK) {
                        // 블루투스가 켜졌으면 다시 찾습니다.
                        viewModel.startScanning();
                    }
                });
    }

    void onFindMyScaleClicked() {
        requestPermissions.launch(bluetoothPermissions());
    }

    static String[] bluetoothPermissions() {
        if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.S) {
            return new String[] {Manifest.permission.BLUETOOTH_SCAN, Manifest.permission.BLUETOOTH_CONNECT};
        } else {
            return new String[] {Manifest.permission.ACCESS_FINE_LOCATION};
        }
    }

    // 거절한 뒤에 이 값이 false 이면 Android 가 요청 창을 다시 띄우지 않습니다.
    private boolean canAskAgain(Map<String, Boolean> results) {
        for (Map.Entry<String, Boolean> result : results.entrySet()) {
            if (!result.getValue() && ActivityCompat.shouldShowRequestPermissionRationale(this, result.getKey())) {
                return true;
            }
        }
        return false;
    }

    private void respond(BodyfitError error) {
        switch (error) {
            case BLUETOOTH_OFF:
                // SDK 는 앱에 권한이 있을 때만 이 오류를 알리므로, 바로 요청해도 됩니다.
                enableBluetooth.launch(new Intent(BluetoothAdapter.ACTION_REQUEST_ENABLE));
                break;
            case PERMISSION_DENIED:
                requestPermissions.launch(bluetoothPermissions());
                break;
            case LOCATION_OFF:
                openLocationSettings();
                break;
            default:
                statusText.setText(ErrorMessages.message(error));
                break;
        }
    }

    void openAppSettings() {
        startActivity(new Intent(Settings.ACTION_APPLICATION_DETAILS_SETTINGS,
                Uri.fromParts("package", getPackageName(), null)));
    }

    void openLocationSettings() {
        startActivity(new Intent(Settings.ACTION_LOCATION_SOURCE_SETTINGS));
    }
}
```

- 거절한 뒤에 `shouldShowRequestPermissionRationale` 이 `false` 를 돌려주는 권한은 Android 가 다시 묻지
  않습니다. 그때는 설정에서만 허용할 수 있으므로, 앱이 블루투스를 왜 쓰는지 설명하고 `openAppSettings()` 를
  호출하세요.
- Android 12 이상에서는 `ACTION_REQUEST_ENABLE` 에 `BLUETOOTH_CONNECT` 권한이 필요합니다. SDK 는 앱에 권한이
  있을 때만 `BLUETOOTH_OFF` 를 알리므로, 이 오류를 받은 뒤에는 바로 요청해도 됩니다.
- `LOCATION_OFF` 는 Android 11 이하에서만 생깁니다.
- 사용자가 블루투스를 켜면 `RESULT_OK` 가 돌아오고, 화면이 다시 찾습니다.

## 바디핏 찾기

`startScan()` 은 찾은 바디핏을 하나씩 한 번만 `ScanListener.onFound` 로 알려 줍니다(`reportsWeightChanges` 에
`true` 를 넘기면 무게가 바뀔 때마다 다시 알려 줍니다). 찾기에는 시간 제한이 없어서, `BodyfitTask` 를 취소할
때까지 계속 찾습니다. `BodyfitError.NOT_FOUND` 는 측정에만 해당하므로, 찾기는 앱이 직접 멈춰야 합니다.
예를 들어 사용자가 바디핏을 고르거나 30초가 지나면 멈춥니다.

작업은 `ViewModel` 에 두어 화면을 돌려도 멈추지 않게 하고, 화면을 닫을 때인 `onCleared()` 에서 취소하세요.
30초 뒤에는 `Handler` 가 찾기를 멈춥니다. `stopScanning()` 과 `onFailed` 가 이 타이머를 지우므로, 앞선
타이머가 새 찾기를 멈추지 않습니다.

```java
import android.app.Application;
import android.os.Handler;
import android.os.Looper;
import androidx.annotation.NonNull;
import androidx.lifecycle.AndroidViewModel;
import androidx.lifecycle.LiveData;
import androidx.lifecycle.MutableLiveData;
import java.util.ArrayList;
import java.util.List;
import kr.bfit.bodyfit.Bodyfit;
import kr.bfit.bodyfit.BodyfitError;
import kr.bfit.bodyfit.BodyfitTask;
import kr.bfit.bodyfit.FoundScale;
import kr.bfit.bodyfit.ScanListener;

public class ScaleViewModel extends AndroidViewModel {
    private final Bodyfit bodyfit;
    private final Handler handler = new Handler(Looper.getMainLooper());
    private final List<FoundScale> found = new ArrayList<>();
    private final MutableLiveData<List<FoundScale>> scales = new MutableLiveData<>(new ArrayList<>());
    private final MutableLiveData<String> pickedScaleId = new MutableLiveData<>();
    private final MutableLiveData<String> status = new MutableLiveData<>("");
    private final MutableLiveData<BodyfitError> error = new MutableLiveData<>();
    private BodyfitTask scan;

    public ScaleViewModel(@NonNull Application application) {
        super(application);
        bodyfit = ((MyApplication) application).getBodyfit();
    }

    public LiveData<String> getStatus() {
        return status;
    }

    public LiveData<List<FoundScale>> getScales() {
        return scales;
    }

    // 사용자가 고른 바디핏의 scaleId. 고르기 전에는 null 입니다.
    public LiveData<String> getPickedScaleId() {
        return pickedScaleId;
    }

    // 찾기를 멈춘 오류. clearError() 뒤에는 null 입니다.
    public LiveData<BodyfitError> getError() {
        return error;
    }

    public void clearError() {
        error.setValue(null);
    }

    public void startScanning() {
        stopScanning();
        found.clear();
        scales.setValue(new ArrayList<>(found));
        scan = bodyfit.startScan(new ScanListener() {
            @Override
            public void onFound(@NonNull FoundScale scale) {
                found.add(scale);
                scales.setValue(new ArrayList<>(found));
                status.setValue(found.size() + "대를 찾았습니다");
            }

            @Override
            public void onFailed(@NonNull BodyfitError failure) {
                handler.removeCallbacksAndMessages(null);
                error.setValue(failure);
            }
        });
        // 찾기는 저절로 멈추지 않습니다. 30초 뒤에 멈춥니다.
        handler.postDelayed(this::stopScanning, 30_000);
    }

    // 사용자가 바디핏을 고르면:
    public void pick(FoundScale scale) {
        stopScanning();
        pickedScaleId.setValue(scale.getScaleId());
    }

    // 사용자가 바디핏을 고르거나 30초가 지나면:
    public void stopScanning() {
        handler.removeCallbacksAndMessages(null);
        if (scan != null) {
            scan.cancel();
            scan = null;
        }
    }

    @Override
    protected void onCleared() {
        stopScanning();
    }
}
```

작업을 취소한 뒤에는 리스너 메서드가 더 호출되지 않습니다. 취소는 오류가 아니므로 `onFailed` 도 호출되지
않습니다.

찾은 바디핏을 화면에 보여 주고, 사용자가 하나를 누르면 `pick()` 을 호출하세요. `pick()` 은 찾기를 멈추고
측정에 쓸 `scaleId` 를 기억합니다. `MeasureActivity.onCreate()` 에서:

```java
LinearLayout scaleButtons = new LinearLayout(this);
scaleButtons.setOrientation(LinearLayout.VERTICAL);
content.addView(scaleButtons);
viewModel.getScales().observe(this, scales -> {
    scaleButtons.removeAllViews();
    for (FoundScale scale : scales) {
        Button button = new Button(this);
        button.setText(scale.getScaleId());
        button.setOnClickListener(view -> viewModel.pick(scale));
        scaleButtons.addView(button);
    }
});
```

## 사용자 측정하기

사용자가 바디핏에 올라서기 전에 `startMeasure()` 를 호출합니다. Java 에서는 두 가지로 보입니다.
`startMeasure(scaleId, profile, listener)` 와, 측정하는 동안 바디핏이 보여 줄 단위를 받는
`startMeasure(scaleId, profile, displayUnit, listener)` 입니다. `new Profile(172, 35, Sex.MALE)` 은 키(cm),
나이, 성별 순서로 받습니다.

```java
import android.app.Application;
import androidx.annotation.NonNull;
import androidx.lifecycle.AndroidViewModel;
import androidx.lifecycle.LiveData;
import androidx.lifecycle.MutableLiveData;
import java.util.Locale;
import kr.bfit.bodyfit.BodyResult;
import kr.bfit.bodyfit.Bodyfit;
import kr.bfit.bodyfit.BodyfitError;
import kr.bfit.bodyfit.BodyfitTask;
import kr.bfit.bodyfit.CalculationError;
import kr.bfit.bodyfit.MeasureEvent;
import kr.bfit.bodyfit.MeasureListener;
import kr.bfit.bodyfit.MeasurePhase;
import kr.bfit.bodyfit.Metric;
import kr.bfit.bodyfit.Profile;
import kr.bfit.bodyfit.SealedRecord;
import kr.bfit.bodyfit.Sex;

public class MeasureViewModel extends AndroidViewModel {
    private final Bodyfit bodyfit;
    private final MutableLiveData<String> status = new MutableLiveData<>("");
    private final MutableLiveData<Boolean> measuring = new MutableLiveData<>(false);
    private BodyfitTask measurement;

    public MeasureViewModel(@NonNull Application application) {
        super(application);
        bodyfit = ((MyApplication) application).getBodyfit();
    }

    public LiveData<String> getStatus() {
        return status;
    }

    // measure() 부터 측정이 끝나거나 stop() 을 호출할 때까지 true 입니다.
    public LiveData<Boolean> getMeasuring() {
        return measuring;
    }

    public void measure(String scaleId) {
        if (Boolean.TRUE.equals(measuring.getValue())) {
            return;
        }
        measuring.setValue(true);
        // 키(cm), 나이, 성별.
        Profile profile = new Profile(172, 35, Sex.MALE);
        measurement = bodyfit.startMeasure(scaleId, profile, new MeasureListener() {
            @Override
            public void onEvent(@NonNull MeasureEvent event) {
                handle(event);
            }

            @Override
            public void onFailed(@NonNull BodyfitError error) {
                measuring.setValue(false);
                status.setValue("측정하지 못했습니다: " + error);
            }
        });
    }

    public void stop() {
        if (measurement != null) {
            measurement.cancel();
            measurement = null;
        }
        measuring.setValue(false);
    }

    @Override
    protected void onCleared() {
        stop();
    }

    private void handle(MeasureEvent event) {
        if (event instanceof MeasureEvent.Phase) {
            MeasurePhase phase = ((MeasureEvent.Phase) event).getPhase();
            status.setValue(phase.name());
        } else if (event instanceof MeasureEvent.Weight) {
            MeasureEvent.Weight weight = (MeasureEvent.Weight) event;
            String settled = weight.getStable() ? "" : " …";
            status.setValue(String.format(Locale.US, "%." + Metric.WEIGHT.getDecimalPlaces() + "f kg%s", weight.getKg(), settled));
        } else if (event instanceof MeasureEvent.Done) {
            MeasureEvent.Done done = (MeasureEvent.Done) event;
            measuring.setValue(false);
            BodyResult result = done.getResult();
            status.setValue(ResultText.describe(result));
            save(done.getRecord());
        } else if (event instanceof MeasureEvent.Rejected) {
            MeasureEvent.Rejected rejected = (MeasureEvent.Rejected) event;
            measuring.setValue(false);
            CalculationError reason = rejected.getError();
            SealedRecord record = rejected.getRecord();
            status.setValue(String.format(Locale.US, "%." + Metric.WEIGHT.getDecimalPlaces() + "f kg, 체성분 없음: %s", record.getWeightKg(), reason));
            save(record);
        }
    }

    private void save(SealedRecord record) {
        // 앱의 저장소: record.getBytes() 를 측정 시각과 함께 저장합니다.
    }
}
```

`MeasureActivity.onCreate()` 에서 `MeasureViewModel` 도 가져와 `measureViewModel` 필드에 두고, 고른 바디핏의
`scaleId` 로 측정을 시작하세요:

```java
measureViewModel = new ViewModelProvider(this).get(MeasureViewModel.class);
measureViewModel.getStatus().observe(this, statusText::setText);
Button measureButton = new Button(this);
measureButton.setText("측정 시작");
measureButton.setOnClickListener(view -> {
    String scaleId = viewModel.getPickedScaleId().getValue();
    if (scaleId != null) {
        measureViewModel.measure(scaleId);
    }
});
content.addView(measureButton);
```

## 이벤트 처리하기

`MeasureEvent` 에는 네 가지 이벤트가 있습니다. 위의 `handle()` 은 각각 `instanceof` 로 확인하고, 값은
getter 로 읽습니다.
Kotlin 속성은 Java 에서 getter 가 됩니다. `kg` 는 `getKg()`, `stable` 은 `isStable()` 이 아니라
`getStable()` 입니다.


`MeasureEvent` 와 `CalculationOutcome` 은 sealed 타입입니다. Java 21 이상에서는 `default` 없이 패턴
`switch` 로 처리할 수 있습니다.

## 화면을 켜 두고 백그라운드에서 멈추기

측정하는 동안에는 화면을 켜 두고, 앱이 백그라운드로 가면 측정을 멈추세요. 이유는
[측정 과정 보여 주기](ShowingMeasurementProgress.md)에 있습니다. 위의 `MeasureViewModel` 은 측정 중인지를
`getMeasuring()` 으로 알려 줍니다. `MeasureActivity.onCreate()` 에서:

```java
measureViewModel.getMeasuring().observe(this, measuring -> {
    if (measuring) {
        getWindow().addFlags(WindowManager.LayoutParams.FLAG_KEEP_SCREEN_ON);
    } else {
        getWindow().clearFlags(WindowManager.LayoutParams.FLAG_KEEP_SCREEN_ON);
    }
});
```

화면을 돌려 Activity 를 다시 만드는 경우가 아니면 `onStop()` 에서 측정을 멈춥니다:

```java
@Override
protected void onStop() {
    super.onStop();
    if (!isChangingConfigurations()) {
        measureViewModel.stop();
    }
}
```

## 결과 읽기

```java
import java.util.Locale;
import kr.bfit.bodyfit.BodyResult;
import kr.bfit.bodyfit.Level;
import kr.bfit.bodyfit.Metric;
import kr.bfit.bodyfit.MetricValue;
import kr.bfit.bodyfit.SealedRecord;

final class ResultText {
    private ResultText() {
    }

    static String describe(BodyResult result) {
        StringBuilder text = new StringBuilder();
        for (Metric metric : Metric.values()) {
            MetricValue value = result.getMetrics().get(metric);  // null 이 아닙니다.
            text.append(metric.name()).append(": ")
                    .append(String.format(Locale.US, "%." + metric.getDecimalPlaces() + "f", value.getValue()));
            if (!metric.getUnit().isEmpty()) {
                text.append(' ').append(metric.getUnit());
            }
            Level level = value.getLevel();  // 판정이 없는 지표는 null 입니다.
            if (level != null) {
                text.append(" (").append(level.name()).append(')');
            }
            text.append('\n');
        }
        return text.toString();
    }

    static String heartRate(SealedRecord record) {
        Integer beatsPerMinute = record.getHeartRateBeatsPerMinute();  // 측정하지 못했으면 null 입니다.
        return beatsPerMinute != null ? beatsPerMinute + " bpm" : "-";
    }
}
```

- `getMetrics().get(metric)` 은 `null` 이 아닙니다. 결과에는 27개 지표가 모두 들어 있습니다. 순서대로 훑으려면
  `Metric.values()` 를 씁니다.
- 판정이 없는 두 지표 `WATER_PERCENT` 와 `MUSCLE_PERCENT` 는 `MetricValue.getLevel()` 과 `getLevelIndex()`
  가 `null` 을 돌려줍니다.
- `SealedRecord.getHeartRateBeatsPerMinute()` 는 `Integer` 를 돌려주며, 심박수를 측정하지 못했으면 `null`
  입니다.
- 지표 여섯 개는 `Metric.getUnit()` 이 빈 문자열입니다. [결과에 든 것](GettingStarted.md#whats-in-a-result)을
  참고하세요.

## 오류 다루기와 다시 계산하기

두 `getError()` 는 서로 다른 타입을 돌려줍니다.

- `BodyfitException.getError()` 와 `onFailed(BodyfitError)` 는 `BodyfitError` 를 줍니다. 찾기, 측정, 기록
  읽기가 멈췄다는 뜻입니다.
- `MeasureEvent.Rejected.getError()` 와 `CalculationOutcome.Rejected.getError()` 는 `CalculationError` 를
  줍니다. 측정은 끝났지만 체성분을 계산하지 못했다는 뜻입니다.

Java 의 `switch` 문은 나중 버전의 SDK 가 `BodyfitError` 나 `CalculationError` 에 항목을 더해도 경고하지
않습니다. 위의 `respond()` 와 이 예제처럼, 그런 항목을 위해 `default` 를 남겨 두세요.

```java
import kr.bfit.bodyfit.BodyfitError;

final class ErrorMessages {
    private ErrorMessages() {
    }

    static String message(BodyfitError error) {
        switch (error) {
            case BLUETOOTH_OFF:
                return "블루투스를 켜 주세요.";
            case PERMISSION_DENIED:
                return "설정에서 근처 기기(또는 위치)를 허용해 주세요.";
            case LOCATION_OFF:
                return "위치를 켜 주세요.";
            case NOT_FOUND:
                return "바디핏에 잠깐 올라서서 켠 뒤 다시 시도해 주세요.";
            case DISCONNECTED:
                return "바디핏 가까이에서 다시 시도해 주세요.";
            case SCALE_POWERED_OFF:
                return "바디핏이 켜지면 바로 올라서고, 결과가 나올 때까지 내려오지 마세요.";
            case OVERLOADED:
                return "바디핏이 측정할 수 있는 체중을 넘었습니다.";
            case TIMEOUT:
                return "다시 시도해 주세요.";
            case BUSY:
                return "잠시 뒤에 다시 시도해 주세요.";
            case WIFI_JOIN_FAILED:
                return "Wi-Fi 비밀번호를 확인하고 공유기 가까이에서 다시 시도해 주세요.";
            case SERVER_UNREACHABLE:
                return "인터넷에 연결된 Wi-Fi 인지 확인해 주세요.";
            case LOW_BATTERY:
                return "바디핏을 충전한 뒤 다시 시도해 주세요.";
            case INVALID_RECORD:
                return "이 기록은 읽을 수 없습니다.";
            case UNSUPPORTED_RECORD_VERSION:
                return "이 기록을 읽으려면 앱을 업데이트해 주세요.";
            default:
                // CONNECTION_FAILED, INTERNAL_ERROR, 그리고 나중 버전에서 더해지는 항목.
                return "다시 시도해 주세요.";
        }
    }
}
```

Java 에서 `BodyfitException` 은 checked 예외입니다. `SealedRecord` 생성자와 `Bodyfit.calculate()` 가 이
예외를 선언하므로 잡아서 처리하세요.

```java
import kr.bfit.bodyfit.Bodyfit;
import kr.bfit.bodyfit.BodyfitError;
import kr.bfit.bodyfit.BodyfitException;
import kr.bfit.bodyfit.CalculationError;
import kr.bfit.bodyfit.CalculationOutcome;
import kr.bfit.bodyfit.Profile;
import kr.bfit.bodyfit.SealedRecord;
import kr.bfit.bodyfit.Sex;

final class Recalculation {
    private Recalculation() {
    }

    static String recalculate(Bodyfit bodyfit, byte[] storedBytes) {
        try {
            SealedRecord record = new SealedRecord(storedBytes);
            Profile profile = new Profile(172, 36, Sex.MALE);
            CalculationOutcome outcome = bodyfit.calculate(record, profile);
            if (outcome instanceof CalculationOutcome.Success) {
                return ResultText.describe(((CalculationOutcome.Success) outcome).getResult());
            } else {
                CalculationError reason = ((CalculationOutcome.Rejected) outcome).getError();
                return "체성분 없음: " + reason;
            }
        } catch (BodyfitException exception) {
            BodyfitError error = exception.getError();
            return "기록을 읽을 수 없습니다: " + error;
        }
    }
}
```

오류마다 사용자에게 무엇을 알릴지는 [오류 다루기](HandlingErrors.md)를 참고하세요.

## SDK 버전 읽기

Kotlin 의 `Bodyfit.sdkVersion` 은 Java 에서 정적 메서드 `Bodyfit.getSdkVersion()` 입니다.

```java
String versionText = "Bodyfit SDK " + Bodyfit.getSdkVersion();
```
