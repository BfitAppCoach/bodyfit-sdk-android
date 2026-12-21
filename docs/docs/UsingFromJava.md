# Using the SDK from Java

[한국어](ko/UsingFromJava.md)

Use the SDK from an app written in Java, with listeners instead of coroutines.

## Overview

The SDK is written in Kotlin, and Java code can use all of it except `Bodyfit.scan()` and
`Bodyfit.measure()`, which return Kotlin flows. From Java, call `Bodyfit.startScan()` and
`Bodyfit.startMeasure()` instead. They report the same scales and events to a listener, and return a
`BodyfitTask` that you cancel to stop.

This guide uses the AppCompat and ViewModel libraries that come with Android Studio's Empty Views Activity
template. The other guides explain each step in more detail with Kotlin; the behavior is the same.

## Set up your project

Add the repository and the SDK as described in [Getting Started](GettingStarted.md#add-the-sdk-to-your-project).
In a Java app:

- You don't need the Kotlin Gradle plugin. The Kotlin standard library and Kotlin coroutines come with the
  SDK as dependencies.
- You need JDK 17 or later to run Gradle. Your app's `compileOptions` can stay at Java 11, as in Android
  Studio's project templates.

All public types are in the `kr.bfit.bodyfit` package.

## Create the SDK

Create one `Bodyfit` for your whole app in your `Application` class, and register the class in
`AndroidManifest.xml` with `android:name=".MyApplication"`.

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

`new Bodyfit(context)` calls listener methods on the main thread. To use another thread, pass an
`Executor`: `new Bodyfit(this, executor)`. To pass the main thread explicitly, use
`ContextCompat.getMainExecutor(this)`.

## Request Bluetooth permissions

The SDK doesn't request permissions; request them before you scan or measure. See
[Request Bluetooth permissions](GettingStarted.md#request-bluetooth-permissions) for which permissions you
need on each Android version.

This example registers the permission launcher in `onCreate`. A field initializer also works, but on JDK 21
and later, javac's `-Xlint:all` warns about it (`this-escape`).

The "Find my scale" button requests the permissions and starts scanning when they're granted. This screen
also responds to the errors that stop a scan: it asks the person to turn on Bluetooth, asks for the
permissions again, or opens the location settings.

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
        findButton.setText("Find my scale");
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

        // Registered in onCreate to avoid javac's this-escape warning.
        requestPermissions = registerForActivityResult(
                new ActivityResultContracts.RequestMultiplePermissions(),
                results -> {
                    if (!results.containsValue(false)) {
                        viewModel.startScanning();
                    } else if (canAskAgain(results)) {
                        statusText.setText("Allow nearby devices to find your scale.");
                    } else {
                        // Only Settings can grant it now. Explain why, then call openAppSettings().
                        statusText.setText("Allow nearby devices in Settings.");
                    }
                });
        enableBluetooth = registerForActivityResult(
                new ActivityResultContracts.StartActivityForResult(),
                result -> {
                    if (result.getResultCode() == RESULT_OK) {
                        // Bluetooth is on now. Scan again.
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

    // After a denial, this is false when Android won't show the request again.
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
                // The SDK reports this only when your app has the permissions, so you can ask right away.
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

- After a denial, `shouldShowRequestPermissionRationale` returns `false` for a permission that Android won't
  ask for again. Only Settings can grant it then: explain why your app needs Bluetooth, and call
  `openAppSettings()`.
- On Android 12 and later, `ACTION_REQUEST_ENABLE` needs the `BLUETOOTH_CONNECT` permission. The SDK reports
  `BLUETOOTH_OFF` only when your app has the permissions, so after that error you can ask right away.
- `LOCATION_OFF` happens only on Android 11 and earlier.
- When the person turns on Bluetooth, the result is `RESULT_OK`, and the screen scans again.

## Find a scale

`startScan()` reports each scale once through `ScanListener.onFound`, unless you pass `true` for
`reportsWeightChanges`. Scanning has no time limit: it continues until you cancel the `BodyfitTask`.
`BodyfitError.NOT_FOUND` applies only to measuring, so stop scanning yourself — for example, when the person
picks a scale, or after 30 seconds.

Keep the tasks in a `ViewModel`, so that rotating the screen doesn't stop them, and cancel them in
`onCleared()`, when the screen closes. A `Handler` stops the scan after 30 seconds. `stopScanning()` and
`onFailed` remove it, so that an earlier timer doesn't stop a new scan.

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

    // The scaleId of the scale the person picked. null until then.
    public LiveData<String> getPickedScaleId() {
        return pickedScaleId;
    }

    // The error that stopped the scan. null after clearError().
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
                status.setValue(found.size() + " scales found");
            }

            @Override
            public void onFailed(@NonNull BodyfitError failure) {
                handler.removeCallbacksAndMessages(null);
                error.setValue(failure);
            }
        });
        // Scanning doesn't stop by itself. Stop after 30 seconds.
        handler.postDelayed(this::stopScanning, 30_000);
    }

    // When the person picks a scale:
    public void pick(FoundScale scale) {
        stopScanning();
        pickedScaleId.setValue(scale.getScaleId());
    }

    // When the person picks a scale, or after 30 seconds:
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

After you cancel the task, no more listener methods are called. Cancelling isn't an error, so `onFailed`
isn't called either.

Show the scales, and call `pick()` when the person taps one. `pick()` stops scanning and keeps the scale's
`scaleId` for the measurement. In `MeasureActivity.onCreate()`:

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

## Measure a person

Call `startMeasure()` before the person steps on the scale. Java sees two versions: `startMeasure(scaleId,
profile, listener)`, and `startMeasure(scaleId, profile, displayUnit, listener)` with the unit the scale shows
during the measurement. `new Profile(172, 35, Sex.MALE)` takes the height in centimeters, the age, and the
sex, in that order.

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

    // true from measure() until the measurement ends or stop() is called.
    public LiveData<Boolean> getMeasuring() {
        return measuring;
    }

    public void measure(String scaleId) {
        if (Boolean.TRUE.equals(measuring.getValue())) {
            return;
        }
        measuring.setValue(true);
        // Height in cm, age, sex.
        Profile profile = new Profile(172, 35, Sex.MALE);
        measurement = bodyfit.startMeasure(scaleId, profile, new MeasureListener() {
            @Override
            public void onEvent(@NonNull MeasureEvent event) {
                handle(event);
            }

            @Override
            public void onFailed(@NonNull BodyfitError error) {
                measuring.setValue(false);
                status.setValue("Measurement failed: " + error);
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
            status.setValue(String.format(Locale.US, "%." + Metric.WEIGHT.getDecimalPlaces() + "f kg, no body composition: %s", record.getWeightKg(), reason));
            save(record);
        }
    }

    private void save(SealedRecord record) {
        // Your app's own storage: store record.getBytes() with the time of the measurement.
    }
}
```

In `MeasureActivity.onCreate()`, get a `MeasureViewModel` too, keep it in a `measureViewModel` field, and
start measuring with the picked scale's `scaleId`:

```java
measureViewModel = new ViewModelProvider(this).get(MeasureViewModel.class);
measureViewModel.getStatus().observe(this, statusText::setText);
Button measureButton = new Button(this);
measureButton.setText("Start measuring");
measureButton.setOnClickListener(view -> {
    String scaleId = viewModel.getPickedScaleId().getValue();
    if (scaleId != null) {
        measureViewModel.measure(scaleId);
    }
});
content.addView(measureButton);
```

## Handle the events

`MeasureEvent` has four kinds of events. `handle()` above checks each with `instanceof`, and reads its
values with getters.
Kotlin properties become getters in Java: `kg` is `getKg()`, and `stable` is `getStable()`, not
`isStable()`.


`MeasureEvent` and `CalculationOutcome` are sealed. With Java 21 or later, you can use a pattern `switch`
over them without a `default` branch.

## Keep the screen on and stop in the background

Keep the screen on while a measurement runs, and stop the measurement when your app goes to the background.
[Showing Measurement Progress](ShowingMeasurementProgress.md) explains why. `MeasureViewModel` above tells
whether a measurement is running through `getMeasuring()`. In `MeasureActivity.onCreate()`:

```java
measureViewModel.getMeasuring().observe(this, measuring -> {
    if (measuring) {
        getWindow().addFlags(WindowManager.LayoutParams.FLAG_KEEP_SCREEN_ON);
    } else {
        getWindow().clearFlags(WindowManager.LayoutParams.FLAG_KEEP_SCREEN_ON);
    }
});
```

Stop the measurement in `onStop()`, unless the Activity is only being recreated for a configuration change
such as rotation:

```java
@Override
protected void onStop() {
    super.onStop();
    if (!isChangingConfigurations()) {
        measureViewModel.stop();
    }
}
```

## Read the result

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
            MetricValue value = result.getMetrics().get(metric);  // Never null.
            text.append(metric.name()).append(": ")
                    .append(String.format(Locale.US, "%." + metric.getDecimalPlaces() + "f", value.getValue()));
            if (!metric.getUnit().isEmpty()) {
                text.append(' ').append(metric.getUnit());
            }
            Level level = value.getLevel();  // null for metrics without a judgment.
            if (level != null) {
                text.append(" (").append(level.name()).append(')');
            }
            text.append('\n');
        }
        return text.toString();
    }

    static String heartRate(SealedRecord record) {
        Integer beatsPerMinute = record.getHeartRateBeatsPerMinute();  // null if not measured.
        return beatsPerMinute != null ? beatsPerMinute + " bpm" : "-";
    }
}
```

- `getMetrics().get(metric)` is never `null`: every result has all 27 metrics. To go through them in order,
  use `Metric.values()`.
- `MetricValue.getLevel()` and `getLevelIndex()` return `null` for the two metrics without a judgment,
  `WATER_PERCENT` and `MUSCLE_PERCENT`.
- `SealedRecord.getHeartRateBeatsPerMinute()` returns an `Integer`, which is `null` if the heart rate wasn't
  measured.
- `Metric.getUnit()` is an empty string for six metrics; see
  [What's in a result](GettingStarted.md#whats-in-a-result).

## Handle errors and calculate again

Two `getError()` methods return different types:

- `BodyfitException.getError()` and `onFailed(BodyfitError)` give a `BodyfitError`: the scan, the
  measurement, or reading a record stopped.
- `MeasureEvent.Rejected.getError()` and `CalculationOutcome.Rejected.getError()` give a
  `CalculationError`: the measurement finished, but body composition couldn't be calculated.

A Java `switch` statement doesn't warn when a later version of the SDK adds an entry to `BodyfitError` or
`CalculationError`. Keep a `default` branch for those entries, as `respond()` above and this example do:

```java
import kr.bfit.bodyfit.BodyfitError;

final class ErrorMessages {
    private ErrorMessages() {
    }

    static String message(BodyfitError error) {
        switch (error) {
            case BLUETOOTH_OFF:
                return "Turn on Bluetooth.";
            case PERMISSION_DENIED:
                return "Allow nearby devices (or location) in Settings.";
            case LOCATION_OFF:
                return "Turn on location.";
            case NOT_FOUND:
                return "Step on the scale briefly to turn it on, then try again.";
            case DISCONNECTED:
                return "Stay close to the scale and try again.";
            case SCALE_POWERED_OFF:
                return "Step on the scale as soon as it turns on, and stay on until the result appears.";
            case OVERLOADED:
                return "The weight is over the scale's limit.";
            case TIMEOUT:
                return "Try again.";
            case BUSY:
                return "Wait a moment and try again.";
            case WIFI_JOIN_FAILED:
                return "Check the Wi-Fi password and try again near the router.";
            case SERVER_UNREACHABLE:
                return "Check that the Wi-Fi network is connected to the internet.";
            case LOW_BATTERY:
                return "Charge the scale and try again.";
            case INVALID_RECORD:
                return "This record can't be read.";
            case UNSUPPORTED_RECORD_VERSION:
                return "Update the app to read this record.";
            default:
                // CONNECTION_FAILED, INTERNAL_ERROR, and entries that later versions add.
                return "Try again.";
        }
    }
}
```

`BodyfitException` is a checked exception in Java. The `SealedRecord` constructor and `Bodyfit.calculate()`
declare it, so catch it:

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
                return "No body composition: " + reason;
            }
        } catch (BodyfitException exception) {
            BodyfitError error = exception.getError();
            return "Can't read the record: " + error;
        }
    }
}
```

For what to tell the person about each error, see [Handling Errors](HandlingErrors.md).

## Read the SDK version

`Bodyfit.sdkVersion` in Kotlin is the static method `Bodyfit.getSdkVersion()` in Java.

```java
String versionText = "Bodyfit SDK " + Bodyfit.getSdkVersion();
```
