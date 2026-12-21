# 바디핏 시작하기

[English](../GettingStarted.md)

앱에 SDK 를 넣고, 바디핏을 찾고, 사용자의 체성분을 측정합니다.

## 개요

측정은 세 단계입니다. 바디핏을 찾고, 그 바디핏으로 사용자를 측정하고, 결과를 저장합니다.
이 글은 Android Studio 의 새 프로젝트처럼 Kotlin 코루틴, `ViewModel`, Jetpack Compose 로 각 단계를 설명한 뒤,
같은 흐름을 리스너로 보여 줍니다. 앱을 Java 로 작성한다면 [Java 에서 SDK 쓰기](UsingFromJava.md)를 참고하세요.

<a id="add-the-sdk-to-your-project"></a>

## 프로젝트에 SDK 넣기

바디핏 SDK 는 Android 7.0(API 레벨 24) 이상을 지원합니다. 앱을 빌드하려면 다음이 필요합니다.

- Android Gradle Plugin 8.0 이상, `compileSdk` 34 이상.
- Gradle 을 실행할 JDK 17 이상. 앱의 `compileOptions` 는 Android Studio 프로젝트 템플릿처럼 Java 11 로
  두어도 됩니다.
- 앱이 Kotlin 을 쓴다면 Kotlin 2.0 이상. Java 로만 작성한 앱에는 Kotlin 플러그인이 필요 없습니다.

1. `settings.gradle.kts` 에 바디핏 저장소를 추가합니다.

```kotlin
dependencyResolutionManagement {
    repositories {
        google()
        mavenCentral()
        maven("https://bfitappcoach.github.io/bodyfit-sdk-android")
    }
}
```

2. 앱 모듈의 `build.gradle.kts` 에 SDK 를 추가합니다.

```kotlin
dependencies {
    implementation("kr.bfit:bodyfit-sdk:1.5.0")
}
```

3. 같은 `build.gradle.kts` 에서 앱을 SDK 가 지원하는 ABI 로 한정합니다.

```kotlin
android {
    defaultConfig {
        ndk {
            abiFilters += listOf("arm64-v8a", "armeabi-v7a", "x86_64")
        }
    }
}
```

SDK 는 arm64-v8a · armeabi-v7a · x86_64 네이티브 코드를 담고 있고, 32비트 x86 코드는 담고 있지 않습니다.
Jetpack Compose 를 비롯한 몇몇 라이브러리는 32비트 x86 코드를 담고 있습니다. 이 설정이 없으면 32비트
x86 기기나 에뮬레이터가 그 코드로 앱을 설치하고, 앱이 SDK 를 쓸 때 강제 종료됩니다. 이 설정이 있으면 그런
기기에는 앱이 설치되지 않습니다.

SDK 가 Kotlin 코루틴을 함께 가져오므로 따로 추가하지 않아도 됩니다.

이 글의 예제는 Compose 의 `viewModel()` 도 씁니다. 앱 모듈에 `lifecycle-viewmodel-compose` 가 아직 없다면,
프로젝트의 다른 `androidx.lifecycle` 라이브러리와 같은 버전으로 추가하세요.

```kotlin
dependencies {
    implementation("androidx.lifecycle:lifecycle-viewmodel-compose:<lifecycle 버전>")
}
```

SDK 의 매니페스트가 필요한 블루투스 권한을 선언하고, Gradle 이 그것을 앱의 매니페스트에 합칩니다.
앱이 위치도 쓴다면 [앱이 위치를 직접 쓰는 경우](#if-your-app-uses-location-itself)를 읽어 보세요.

<a id="request-bluetooth-permissions"></a>

## 블루투스 권한 요청하기

SDK 는 권한을 요청하지 않습니다. 바디핏을 찾거나 측정하기 전에 앱이 요청하세요.

- Android 12 이상: `BLUETOOTH_SCAN` 과 `BLUETOOTH_CONNECT`.
- Android 11 이하: `ACCESS_FINE_LOCATION`. Android 가 블루투스 기기를 찾는 데 위치를 쓰므로 위치도 켜져
  있어야 합니다.

```kotlin
val bluetoothPermissions =
    if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.S) {
        arrayOf(Manifest.permission.BLUETOOTH_SCAN, Manifest.permission.BLUETOOTH_CONNECT)
    } else {
        arrayOf(Manifest.permission.ACCESS_FINE_LOCATION)
    }

@Composable
fun FindScaleButton(onGranted: () -> Unit, onDenied: (canAskAgain: Boolean) -> Unit) {
    val activity = LocalActivity.current
    val requestPermissions = rememberLauncherForActivityResult(
        ActivityResultContracts.RequestMultiplePermissions()
    ) { results ->
        if (results.values.all { it }) {
            onGranted()
        } else {
            // 거절한 뒤에 이 값이 false 이면 Android 가 요청 창을 다시 띄우지 않습니다.
            val canAskAgain = activity != null && results.filterValues { !it }.keys.any {
                ActivityCompat.shouldShowRequestPermissionRationale(activity, it)
            }
            onDenied(canAskAgain)
        }
    }

    Button(onClick = { requestPermissions.launch(bluetoothPermissions) }) {
        Text("내 바디핏 찾기")
    }
}
```

사용자가 권한을 거절하면 `shouldShowRequestPermissionRationale` 로 다시 요청할 수 있는지 알 수 있습니다.
거절한 뒤에 이 값이 `false` 이면 Android 가 요청 창을 다시 띄우지 않으며, 설정에서만 권한을 줄 수
있습니다. 앱에 블루투스가 왜 필요한지 설명하고, 설정에서 앱의 화면을 열어 주세요.
[오류 다루기](HandlingErrors.md#respond-to-bodyfit-errors)를 참고하세요.

앱에 이미 권한이 있는지 확인하려면, 예를 들어 사용자에게 블루투스를 켜 달라고 요청하기 전에는
`ContextCompat.checkSelfPermission` 을 씁니다.

```kotlin
fun hasBluetoothPermissions(context: Context): Boolean =
    bluetoothPermissions.all {
        ContextCompat.checkSelfPermission(context, it) == PackageManager.PERMISSION_GRANTED
    }
```

View 를 쓰는 Activity 에서는 `registerForActivityResult` 로 런처를 속성이나 `onCreate` 에서 등록합니다.
나머지는 같습니다.

권한이 없으면 찾기와 측정이 `BodyfitError.PERMISSION_DENIED` 로 실패합니다.

<a id="if-your-app-uses-location-itself"></a>

### 앱이 위치를 직접 쓰는 경우

SDK 의 매니페스트는 권한 두 가지에 제한을 걸어, 바디핏만 쓰는 앱이 Android 12 이상에서 위치 권한을
요청하지 않아도 되게 합니다.

- `ACCESS_FINE_LOCATION` 과 `ACCESS_COARSE_LOCATION` 은 Android 11 이하에서만 선언됩니다
  (`maxSdkVersion="30"`).
- `BLUETOOTH_SCAN` 은 `usesPermissionFlags="neverForLocation"` 으로 선언됩니다.

Gradle 은 이 제한을 앱이 직접 선언한 같은 권한에도 경고 없이 합칩니다.
앱이 지도를 보여 주거나, 위치로 출석을 확인하거나, 비콘을 찾는다면 Android 12 이상에서 그 기능이
깨집니다. 위치 권한을 더는 요청하지 않게 되고, 찾기 결과에서 비콘이 걸러집니다.

앱의 선언을 지키려면 매니페스트 병합기가 SDK 의 제한을 빼도록 지정합니다.

```xml
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:tools="http://schemas.android.com/tools">

    <!-- 앱이 모든 Android 버전에서 위치를 씁니다. -->
    <uses-permission
        android:name="android.permission.ACCESS_FINE_LOCATION"
        tools:remove="android:maxSdkVersion" />

    <!-- 앱이 비콘처럼 블루투스 찾기 결과로 위치를 알아낼 때만 넣습니다. -->
    <uses-permission
        android:name="android.permission.BLUETOOTH_SCAN"
        tools:remove="android:usesPermissionFlags" />
</manifest>
```

`neverForLocation` 을 빼면 Android 12 이상에서 블루투스 기기를 찾을 때마다 `ACCESS_FINE_LOCATION` 이
필요합니다. 바디핏을 찾거나 측정하기 전에 `BLUETOOTH_SCAN`, `BLUETOOTH_CONNECT` 와 함께 요청하세요.
그러지 않으면 SDK 가 바디핏을 찾지 못합니다.

## SDK 만들기

앱 전체에서 `Bodyfit` 을 하나만 만들어 `Application` 클래스에 두고 계속 씁니다.

```kotlin
import kr.bfit.bodyfit.*

class MyApplication : Application() {
    val bodyfit by lazy { Bodyfit(this) }
}
```

이 클래스를 `AndroidManifest.xml` 에 등록합니다.

```xml
<application android:name=".MyApplication">
    <!-- 기존 속성과 Activity 는 그대로 둡니다. -->
</application>
```

`Bodyfit` 을 만드는 것만으로는 권한을 요청하지 않습니다. 리스너 메서드는 다른 executor 를 넘기지 않으면
메인 스레드에서 호출됩니다.

이 글의 예제는 `AndroidViewModel` 에서 application 을 통해 SDK 를 가져옵니다. `AndroidViewModel` 은
Compose 의 `viewModel()` 이 팩토리 없이 만들 수 있습니다.

## 바디핏 찾기

`Bodyfit.scan()` 은 찾은 바디핏을 하나씩 한 번만 내보냅니다(`reportsWeightChanges = true` 를 넘기면 무게가
바뀔 때마다 다시 내보냅니다). 찾기에는 시간 제한이 없어서, 플로우를 수집하는 코루틴을 취소할 때까지 계속
찾습니다. `BodyfitError.NOT_FOUND` 는 측정에만 해당하므로, 찾기는 앱이 직접 멈춰야 합니다. 예를 들어 30초가
지나거나 사용자가 바디핏을 고르면 멈춥니다.

플로우는 `ViewModel` 에서 수집하세요. 그러면 화면을 돌려도 찾기가 이어지고, 화면을 닫으면 멈춥니다.

```kotlin
class ScaleViewModel(application: Application) : AndroidViewModel(application) {
    private val bodyfit = getApplication<MyApplication>().bodyfit
    private val preferences = application.getSharedPreferences("bodyfit", Context.MODE_PRIVATE)
    private var scanJob: Job? = null

    val scales = mutableStateListOf<FoundScale>()
    var error by mutableStateOf<BodyfitError?>(null)
        private set

    fun startScanning() {
        scanJob?.cancel()
        scales.clear()
        error = null
        scanJob = viewModelScope.launch {
            try {
                // 찾기는 저절로 멈추지 않습니다. 30초 뒤에 멈춥니다.
                withTimeoutOrNull(30.seconds) {
                    bodyfit.scan().collect { scale -> scales += scale }
                }
            } catch (exception: BodyfitException) {
                error = exception.error
            }
        }
    }

    // 사용자가 바디핏을 고르면:
    fun pick(scale: FoundScale) {
        scanJob?.cancel()
        preferences.edit { putString("scaleId", scale.scaleId) }
    }
}
```

시간이 다 되거나 작업을 취소하면 찾기는 오류 없이 멈추고, `catch` 블록은 실행되지 않습니다.

바디핏은 켜져 있는 동안, 그리고 꺼진 뒤 약 10분 동안 찾을 수 있습니다. 그 뒤에는 바디핏에 잠깐 올라서서
켜야 합니다. 배터리가 부족한 바디핏은 충전하기 전까지 찾지 못할 수 있습니다.
찾기는 앱이 화면에 떠 있는 동안에만 동작합니다.

사용자가 바디핏을 고르면 찾기를 멈춘 뒤 측정하세요.

가까이에 바디핏이 여러 대 있으면 `FoundScale.rssi` 로 정렬해 가장 가까운 것을 먼저 보여 줍니다.

```kotlin
val closestFirst = scales.sortedByDescending { it.rssi }
```
고른 바디핏의 `scaleId` 를 저장해 두세요. 다음부터는 찾지 않고 바로 측정할 수 있습니다.

Android 는 앱이 찾기를 시작하는 횟수를 제한합니다. 30초 안에 찾기를 다섯 번 넘게 시작하면 시스템이 한동안
결과를 알려 주지 않으며, 이때 오류도 내지 않습니다. 찾기는 반복해서 돌리지 말고 사용자가 요청할 때
시작하세요.

## 사용자 측정하기

`Profile` 로 사용자를 설명한 뒤, 사용자가 바디핏에 올라서기 전에 `Bodyfit.measure()` 를 호출합니다.
SDK 가 바디핏에 연결하고, 꺼져 있으면 켜고, 측정이 진행되는 대로 알려 줍니다.

순서가 중요합니다. 바디핏은 체중이 안정되는 순간에 SDK 가 이미 연결되어 있어야 체성분을 측정합니다.
사용자가 먼저 올라서고 앱이 `measure()` 를 늦게 호출하면, 바디핏은 체중만 보여 주고 꺼집니다.

측정도 `ViewModel` 에서 실행하세요. 그러면 화면을 돌려도 측정이 멈추지 않습니다.

```kotlin
class MeasureViewModel(application: Application) : AndroidViewModel(application) {
    private val bodyfit = getApplication<MyApplication>().bodyfit
    private var measureJob: Job? = null

    var status by mutableStateOf("")
        private set
    var weightKg by mutableStateOf<Double?>(null)
        private set
    var result by mutableStateOf<BodyResult?>(null)
        private set
    var record by mutableStateOf<SealedRecord?>(null)
        private set
    var rejectionReason by mutableStateOf<CalculationError?>(null)
        private set
    var error by mutableStateOf<BodyfitError?>(null)
        private set

    fun measure(scaleId: String) {
        if (measureJob?.isActive == true) return
        val profile = Profile(heightCm = 172, age = 35, sex = Sex.MALE)

        measureJob = viewModelScope.launch {
            try {
                bodyfit.measure(scaleId, profile).collect { event ->
                    when (event) {
                        is MeasureEvent.Phase -> status = describe(event.phase)
                        is MeasureEvent.Weight -> weightKg = event.kg
                        is MeasureEvent.Done -> {
                            result = event.result
                            record = event.record
                            save(event.record)
                        }
                        is MeasureEvent.Rejected -> {
                            // 체성분을 계산하지 못한 이유입니다.
                            rejectionReason = event.error
                            record = event.record
                            save(event.record)
                        }
                    }
                }
            } catch (exception: BodyfitException) {
                error = exception.error
            }
        }
    }
}
```

화면에서 측정을 시작합니다.

```kotlin
@Composable
fun MeasureScreen(scaleId: String, viewModel: MeasureViewModel = viewModel()) {
    Column {
        Button(onClick = { viewModel.measure(scaleId) }) {
            Text("측정 시작")
        }
        Text(viewModel.status)
        Text(viewModel.weightKg?.let { "%.${Metric.WEIGHT.decimalPlaces}f kg".format(it) } ?: "-")
        viewModel.rejectionReason?.let { Text(describe(it)) }
    }
}
```

마지막 이벤트는 둘 중 하나입니다. 전체 `BodyResult` 가 담긴 `MeasureEvent.Done`, 또는 체성분을 계산하지
못했을 때의 `MeasureEvent.Rejected` 입니다. `MeasureEvent.Rejected.error` 가 그 이유를 알려 줍니다. 사용자에게
무엇을 알릴지는 [오류 다루기](HandlingErrors.md#respond-to-calculation-errors)를 참고하세요. 거절된 측정도
기록에 체중이 들어 있고, 심박수를 측정했다면 심박수도 들어 있습니다.

측정하는 동안 바디핏 화면에 파운드로 보이게 하려면 `displayUnit = WeightUnit.POUND` 를 넘기세요. 결과는 늘
킬로그램입니다.

## 결과 읽기

`BodyResult` 의 `BodyResult.metrics` 에 체중을 포함한 27개 지표가 모두 들어 있습니다. 모든 지표가 늘 있으므로
`getValue` 로 하나씩 꺼내 쓰면 됩니다.

심박수는 체성분 지표가 아닙니다. `BodyResult.heartRate` 에 판정과 함께 있고, 기록에는 숫자만 있습니다:
`SealedRecord.heartRateBeatsPerMinute`. 바디핏은 심박수를 맨 마지막에, 사용자가 손잡이를 계속 잡고 있는 동안
측정합니다. 끝까지 측정하지 못했으면 둘 다 `null` 입니다.

```kotlin
@Composable
fun ResultView(result: BodyResult, record: SealedRecord) {
    Column {
        Text("%.${Metric.WEIGHT.decimalPlaces}f kg".format(result.metrics.getValue(Metric.WEIGHT).value))
        Text(record.heartRateBeatsPerMinute?.let { "$it bpm" } ?: "-")

        // 모든 지표, Metric 순서대로.
        Metric.entries.forEach { metric ->
            val value = result.metrics.getValue(metric)
            MetricRow(name = nameOf(metric), value = value.value, unit = metric.unit, level = value.level)
        }
    }
}
```

SDK 는 지표나 판정의 이름을 주지 않습니다. 앱이 지원하는 언어로 앱에서 이름을 붙이세요.

<a id="whats-in-a-result"></a>

### 결과에 든 것

| 부분 | 속성 | 담긴 것 |
|---|---|---|
| 지표 | `metrics` | 27개 지표 전부. `MetricValue` 마다 `value`, `bounds`, `levelIndex`, `level`, `levels` 가 있습니다. |
| 심박수 | `heartRate` | 분당 심박수와 그 판정을 담은 `MetricValue`. 측정하지 못했으면 `null`. |
| 체형 | `bodyType` | 체지방률과 근육량으로 판정한 아홉 가지 체형 중 하나. |
| 건강 평가 | `healthAssessment` | 체성분 점수로 판정한 다섯 가지 평가 중 하나. |
| 하루 권장 열량 | `dailyCalorieKcal` | 하루 권장 섭취 열량(kcal). |
| 부위 | `segments.leftArm`, `segments.rightArm`, `segments.trunk`, `segments.leftLeg`, `segments.rightLeg` | 부위마다 `fat` 과 `muscle`. 각각 `kg`, `percentOfStandard`, `level` 이 있습니다. |
| 균형 | `segments.balance` | 여섯 값: `muscleArms`, `muscleLegs`, `muscleUpperLower`, `fatArms`, `fatLegs`, `fatUpperLower`. |
| 체중 목표 | `targets` | `idealWeightKg`, `targetWeightKg`, `weightChangeKg`, `fatChangeKg`, `muscleChangeKg`. |

보여 줄 때 알아 둘 것:

- 지표 여섯 개는 `Metric.unit` 이 빈 문자열입니다: `BMI`, `VISCERAL_FAT`, `BODY_AGE`, `BODY_SCORE`,
  `WAIST_HIP_RATIO`, `SKELETAL_MUSCLE_INDEX`. 이 지표는 숫자 뒤에 공백을 붙이지 마세요.
- 값은 지표의 `decimalPlaces` 자릿수로 반올림돼 있습니다. 아래 예제의 `format()` 처럼 그 자릿수만큼
  소수를 보여 주세요.
- `WEIGHT` 지표의 값은 `SealedRecord.weightKg` 와, `heartRate` 의 값은 `SealedRecord.heartRateBeatsPerMinute` 와
  같습니다.
- `healthAssessment` 는 `BODY_SCORE` 지표의 값으로 판정하지만, 칸은 그 지표의 `levels` 와 다릅니다.
  경계에 걸친 점수는 아래 칸에 듭니다. 점수 70 은 `SUBHEALTHY` 이고, 지표의 `level` 은 `FAIR` 입니다.
- 부위의 `percentOfStandard` 는 그 부위의 양을 SDK 가 이 사용자에 맞춰 정한 표준량과 비교한 값입니다.
  100 이면 표준량과 같습니다. 부위에는 `level` 은 있지만 `bounds` 는 없습니다.
- 균형은 두 쪽이 얼마나 차이 나는지를 알려 주며, 어느 쪽이 더 큰지는 알려 주지 않습니다.
  `muscleUpperLower` 와 `fatUpperLower` 는 팔과 다리를 비교하며, 몸통은 들어가지 않습니다.
- `targets` 의 변화량은 늘려야 하면 양수, 줄여야 하면 음수입니다. `weightChangeKg` 는 `fatChangeKg` 와
  `muscleChangeKg` 를 더한 값입니다. `muscleChangeKg` 는 음수가 되지 않고, `fatChangeKg` 는 양수도 음수도 될
  수 있습니다.

다음 예제는 모든 부분을 보여 줍니다.

```kotlin
fun format(metric: Metric, value: MetricValue): String {
    val number = "%.${metric.decimalPlaces}f".format(value.value)
    return if (metric.unit.isEmpty()) number else "$number ${metric.unit}"
}

@Composable
fun ResultDetails(result: BodyResult) {
    Column {
        Metric.entries.forEach { metric ->
            val value = result.metrics.getValue(metric)
            val level = value.level?.let { " (${nameOf(it)})" } ?: ""
            Text("${nameOf(metric)}: ${format(metric, value)}$level")
        }
        Text("체형: ${nameOf(result.bodyType)}")
        Text("건강 평가: ${nameOf(result.healthAssessment)}")
        result.heartRate?.let { heartRate ->
            val level = heartRate.level?.let { " (${nameOf(it)})" } ?: ""
            Text("심박수: ${heartRate.value.toInt()} bpm$level")
        }
        Text("하루 권장 열량: ${result.dailyCalorieKcal} kcal")

        val segments = result.segments
        listOf(
            "왼팔" to segments.leftArm,
            "오른팔" to segments.rightArm,
            "몸통" to segments.trunk,
            "왼다리" to segments.leftLeg,
            "오른다리" to segments.rightLeg,
        ).forEach { (name, segment) ->
            for ((part, value) in listOf("근육" to segment.muscle, "지방" to segment.fat)) {
                Text("$name $part: %.1f kg, 표준의 %.0f%%, ${nameOf(value.level)}"
                    .format(value.kg, value.percentOfStandard))
            }
        }

        val balance = segments.balance
        Text("근육 균형: 팔 ${nameOf(balance.muscleArms)}, 다리 ${nameOf(balance.muscleLegs)}, " +
            "팔과 다리 ${nameOf(balance.muscleUpperLower)}")
        Text("지방 균형: 팔 ${nameOf(balance.fatArms)}, 다리 ${nameOf(balance.fatLegs)}, " +
            "팔과 다리 ${nameOf(balance.fatUpperLower)}")

        val targets = result.targets
        Text("이상 체중: %.1f kg, 목표 체중: %.1f kg".format(targets.idealWeightKg, targets.targetWeightKg))
        Text("목표까지: %+.1f kg (지방 %+.1f kg, 근육 %+.1f kg)"
            .format(targets.weightChangeKg, targets.fatChangeKg, targets.muscleChangeKg))
    }
}
```

### 구간 막대 그리기

지표의 `bounds` 는 구간 막대를 칸으로 나누고, `levels` 는 칸마다 이름을 붙입니다.

- `levels` 는 `bounds` 보다 하나 적고, `levels[levelIndex]` 가 `level` 입니다.
- `WATER_PERCENT` 와 `MUSCLE_PERCENT` 는 판정이 없습니다. `bounds` 와 `levels` 가 비어 있고, `levelIndex` 와
  `level` 은 `null` 입니다.
- 판정은 `value` 를 `bounds` 와 비교하지 말고 `level` 이나 `levelIndex` 로 읽으세요.

칸은 모두 같은 너비로 그리고, `levelIndex` 의 칸을 강조하세요. 양 끝 값은 0 과 130 kg 처럼 멀리 떨어질 수
있어서, 칸 너비를 값에 비례하게 그리면 가운데 칸이 너무 좁아집니다.

```kotlin
@Composable
fun RangeBar(value: MetricValue) {
    // 판정마다 칸 하나, 모두 같은 너비.
    Row(horizontalArrangement = Arrangement.spacedBy(2.dp)) {
        value.levels.forEachIndexed { index, level ->
            Column(Modifier.weight(1f)) {
                Box(
                    Modifier
                        .fillMaxWidth()
                        .height(8.dp)
                        .background(
                            if (index == value.levelIndex) MaterialTheme.colorScheme.primary
                            else MaterialTheme.colorScheme.surfaceVariant
                        )
                )
                Text(nameOf(level), style = MaterialTheme.typography.labelSmall)
            }
        }
    }
}
```

## 기록 저장하기

끝난 측정에는 언제나 `SealedRecord` 가 함께 옵니다. 그 `bytes` 를 사용자의 데이터와 함께 저장하세요.
나중에 나이나 키가 바뀌면 기록을 `Bodyfit.calculate()` 에 넘겨, 다시 측정하지 않고 새 결과를 받을 수
있습니다. [기록 저장과 다시 계산하기](StoringAndRecalculatingResults.md)를 참고하세요.

```kotlin
fun save(record: SealedRecord) {
    database.insertMeasurement(record = record.bytes, measuredAt = System.currentTimeMillis())
}
```

## 리스너로 쓰기

코루틴을 쓰지 않으려면 `Bodyfit.startMeasure()` 를 호출하고 같은 이벤트를 `MeasureListener` 로 받습니다.
리스너 메서드는 기본으로 메인 스레드에서 호출됩니다. 측정이 더 필요 없으면 돌려받은 `BodyfitTask` 를
취소하세요. `ViewModel` 에서는 `onCleared()` 에서 취소하면, 화면을 돌려도 측정이 멈추지 않습니다.

```kotlin
class MeasureViewModel(application: Application) : AndroidViewModel(application), MeasureListener {
    private val bodyfit = getApplication<MyApplication>().bodyfit
    private var measurement: BodyfitTask? = null

    fun startMeasuring(scaleId: String, profile: Profile) {
        measurement = bodyfit.startMeasure(scaleId, profile, listener = this)
    }

    override fun onCleared() {
        measurement?.cancel()
    }

    override fun onEvent(event: MeasureEvent) {
        // 위 예제와 같이 이벤트를 처리합니다.
    }

    override fun onFailed(error: BodyfitError) {
        // 오류를 보여 줍니다.
    }
}
```

Java 코드도 같은 리스너 API 를 씁니다. [Java 에서 SDK 쓰기](UsingFromJava.md)를 참고하세요.

## 다음 글

- [측정 과정 보여 주기](ShowingMeasurementProgress.md)
- [기록 저장과 다시 계산하기](StoringAndRecalculatingResults.md)
- [오류 다루기](HandlingErrors.md)
- [Java 에서 SDK 쓰기](UsingFromJava.md)
