# Getting Started with Bodyfit

[한국어](ko/GettingStarted.md)

Add the SDK to your app, find a scale, and measure a person's body composition.

## Overview

A measurement takes three steps: find a scale, measure the person on it, and save the result.
This guide walks through each step with Kotlin coroutines, a `ViewModel`, and Jetpack Compose, as in a new
Android Studio project. Then it shows the same flow with a listener. If your app is written in Java, see
[Using the SDK from Java](UsingFromJava.md).

## Add the SDK to your project

Bodyfit supports Android 7.0 (API level 24) and later. To build your app, you need:

- Android Gradle Plugin 8.0 or later, and `compileSdk` 34 or later.
- JDK 17 or later to run Gradle. Your app's `compileOptions` can stay at Java 11, as in Android Studio's
  project templates.
- Kotlin 2.0 or later, if your app uses Kotlin. An app written only in Java doesn't need the Kotlin plugin.

1. Add the Bodyfit repository to `settings.gradle.kts`:

```kotlin
dependencyResolutionManagement {
    repositories {
        google()
        mavenCentral()
        maven("https://bfitappcoach.github.io/bodyfit-sdk-android")
    }
}
```

2. Add the SDK to your app module's `build.gradle.kts`:

```kotlin
dependencies {
    implementation("kr.bfit:bodyfit-sdk:1.4.0")
}
```

3. Limit your app to the ABIs the SDK supports, in the same `build.gradle.kts`:

```kotlin
android {
    defaultConfig {
        ndk {
            abiFilters += listOf("arm64-v8a", "armeabi-v7a", "x86_64")
        }
    }
}
```

The SDK includes native code for arm64-v8a, armeabi-v7a, and x86_64, but not for 32-bit x86. Jetpack
Compose and some other libraries include 32-bit x86 code. Without this filter, a 32-bit x86 device or
emulator installs your app with that code, and your app crashes when it uses the SDK. With the filter, such a
device doesn't install your app.

The SDK brings Kotlin coroutines with it, so you don't need to add them yourself.

The examples in this guide also use `viewModel()` in Compose. If your app module doesn't have
`lifecycle-viewmodel-compose` yet, add it in the same version as the other `androidx.lifecycle` libraries in
your project:

```kotlin
dependencies {
    implementation("androidx.lifecycle:lifecycle-viewmodel-compose:<lifecycle version>")
}
```

The SDK's manifest declares the Bluetooth permissions it needs, and Gradle merges them into your app's manifest.
If your app also uses location, read [If your app uses location itself](#if-your-app-uses-location-itself).

## Request Bluetooth permissions

The SDK doesn't request permissions. Request them before you scan or measure:

- Android 12 and later: `BLUETOOTH_SCAN` and `BLUETOOTH_CONNECT`.
- Android 11 and earlier: `ACCESS_FINE_LOCATION`. Location must also be turned on, because Android needs it
  to scan for Bluetooth devices.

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
            // After a denial, this is false when Android won't show the request again.
            val canAskAgain = activity != null && results.filterValues { !it }.keys.any {
                ActivityCompat.shouldShowRequestPermissionRationale(activity, it)
            }
            onDenied(canAskAgain)
        }
    }

    Button(onClick = { requestPermissions.launch(bluetoothPermissions) }) {
        Text("Find my scale")
    }
}
```

If the person denies a permission, `shouldShowRequestPermissionRationale` tells whether you can ask again.
When it returns `false` after a denial, Android won't show the request again, and only Settings can grant
the permission. Explain why your app needs Bluetooth, and open your app's page in Settings; see
[Handling Errors](HandlingErrors.md#respond-to-bodyfit-errors).

To check whether your app already has the permissions, for example before you ask the person to turn on
Bluetooth, use `ContextCompat.checkSelfPermission`:

```kotlin
fun hasBluetoothPermissions(context: Context): Boolean =
    bluetoothPermissions.all {
        ContextCompat.checkSelfPermission(context, it) == PackageManager.PERMISSION_GRANTED
    }
```

In an Activity that uses Views, register the launcher with `registerForActivityResult` in a property or in
`onCreate`. The rest is the same.

If the permissions are missing, scanning and measuring fail with `BodyfitError.PERMISSION_DENIED`.

### If your app uses location itself

The SDK's manifest limits two permissions so that an app that only uses Bodyfit never has to ask for
location on Android 12 and later:

- `ACCESS_FINE_LOCATION` and `ACCESS_COARSE_LOCATION` are declared for Android 11 and earlier only
  (`maxSdkVersion="30"`).
- `BLUETOOTH_SCAN` is declared with `usesPermissionFlags="neverForLocation"`.

Gradle merges these limits into your app's own declarations of the same permissions, without a warning.
If your app shows a map, checks attendance by location, or scans for beacons, this breaks it on Android 12
and later: the location permission is no longer requested, and beacons are filtered out of scan results.

To keep your own declarations, tell the manifest merger to drop the SDK's limits:

```xml
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:tools="http://schemas.android.com/tools">

    <!-- Your app uses location on every Android version. -->
    <uses-permission
        android:name="android.permission.ACCESS_FINE_LOCATION"
        tools:remove="android:maxSdkVersion" />

    <!-- Only if your app derives location from Bluetooth scans, such as beacons. -->
    <uses-permission
        android:name="android.permission.BLUETOOTH_SCAN"
        tools:remove="android:usesPermissionFlags" />
</manifest>
```

If you remove `neverForLocation`, Android requires `ACCESS_FINE_LOCATION` for every Bluetooth scan on
Android 12 and later. Request it along with `BLUETOOTH_SCAN` and `BLUETOOTH_CONNECT` before you scan or
measure, or the SDK can't find scales.

## Create the SDK

Create one `Bodyfit` for your whole app and keep it in your `Application` class:

```kotlin
import kr.bfit.bodyfit.*

class MyApplication : Application() {
    val bodyfit by lazy { Bodyfit(this) }
}
```

Register the class in `AndroidManifest.xml`:

```xml
<application android:name=".MyApplication">
    <!-- Keep your existing attributes and activities. -->
</application>
```

Creating `Bodyfit` doesn't request permissions. Listener methods are called on the main thread unless you
pass another executor.

The examples in this guide get the SDK from the application in an `AndroidViewModel`, which Compose's
`viewModel()` can create without a factory.

## Find a scale

`Bodyfit.scan()` emits each scale it finds once, unless you pass `reportsWeightChanges = true`. Scanning has
no time limit: it continues until you cancel the coroutine that collects the flow. `BodyfitError.NOT_FOUND`
applies only to measuring, so your app has to stop scanning itself — for example, after 30 seconds, or when
the person picks a scale.

Collect the flow in a `ViewModel`. Scanning then continues when the screen rotates, and stops when the
screen closes.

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
                // Scanning doesn't stop by itself. Stop after 30 seconds.
                withTimeoutOrNull(30.seconds) {
                    bodyfit.scan().collect { scale -> scales += scale }
                }
            } catch (exception: BodyfitException) {
                error = exception.error
            }
        }
    }

    // When the person picks a scale:
    fun pick(scale: FoundScale) {
        scanJob?.cancel()
        preferences.edit { putString("scaleId", scale.scaleId) }
    }
}
```

When the time runs out or you cancel the job, scanning stops without an error, and the `catch` block doesn't
run.

A scale can be found while it's turned on and for about 10 minutes after it turns off. After that,
step on the scale briefly to turn it on. A scale with a low battery may not be found until it's charged.
Scanning works only while your app is in the foreground.

When the person picks a scale, stop scanning, then measure.

When several scales are nearby, sort them by `FoundScale.rssi` to show the closest one first:

```kotlin
val closestFirst = scales.sortedByDescending { it.rssi }
```
Save the `scaleId` of the chosen scale. Next time, you can measure with it without scanning.

Android limits how often an app can start scanning: if your app starts more than five scans within
30 seconds, the system silently stops reporting results for a while. Start a scan when the person asks for
one, not in a loop.

## Measure a person

Describe the person with a `Profile`, then call `Bodyfit.measure()` before they step on the scale.
The SDK connects to the scale, turns it on if it's off, and reports the measurement as it goes.

The order matters. The scale measures body composition only if the SDK is already connected when the
weight settles. If the person steps on first and your app calls `measure()` late, the scale shows only the
weight and turns off.

Run the measurement in a `ViewModel` too, so that rotating the screen doesn't stop it:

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
                            // Why body composition couldn't be calculated.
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

Start the measurement from your screen:

```kotlin
@Composable
fun MeasureScreen(scaleId: String, viewModel: MeasureViewModel = viewModel()) {
    Column {
        Button(onClick = { viewModel.measure(scaleId) }) {
            Text("Start measuring")
        }
        Text(viewModel.status)
        Text(viewModel.weightKg?.let { "%.${Metric.WEIGHT.decimalPlaces}f kg".format(it) } ?: "-")
        viewModel.rejectionReason?.let { Text(describe(it)) }
    }
}
```

The last event is either `MeasureEvent.Done` with the full `BodyResult`, or `MeasureEvent.Rejected` when
body composition couldn't be calculated. `MeasureEvent.Rejected.error` tells why; see
[Handling Errors](HandlingErrors.md#respond-to-calculation-errors) for what to tell the person. A rejected
measurement still has the weight, and the heart rate if it was measured, in its record.

To have the scale show pounds during the measurement, pass `displayUnit = WeightUnit.POUND`. Results are
always in kilograms.

## Read the result

A `BodyResult` has all 27 metrics in `BodyResult.metrics`, including the weight. Every metric is always present,
so you can read each one with `getValue`.

Heart rate isn't a body composition metric. `BodyResult.heartRate` has it with its judgment, and the record has the
number alone: `SealedRecord.heartRateBeatsPerMinute`. The scale measures heart rate last, while the person keeps
holding the handle. If it didn't finish, both are `null`.

```kotlin
@Composable
fun ResultView(result: BodyResult, record: SealedRecord) {
    Column {
        Text("%.${Metric.WEIGHT.decimalPlaces}f kg".format(result.metrics.getValue(Metric.WEIGHT).value))
        Text(record.heartRateBeatsPerMinute?.let { "$it bpm" } ?: "-")

        // Every metric, in the order of Metric.
        Metric.entries.forEach { metric ->
            val value = result.metrics.getValue(metric)
            MetricRow(name = nameOf(metric), value = value.value, unit = metric.unit, level = value.level)
        }
    }
}
```

The SDK doesn't name metrics or levels. Name them in your app, in the languages your app supports.

### What's in a result

| Part | Property | What it has |
|---|---|---|
| Metrics | `metrics` | All 27 metrics. Each `MetricValue` has `value`, `bounds`, `levelIndex`, `level`, and `levels`. |
| Heart rate | `heartRate` | A `MetricValue` with the heart rate in beats per minute and its judgment. `null` when it wasn't measured. |
| Body type | `bodyType` | One of nine body types, judged from body fat percent and muscle mass. |
| Health assessment | `healthAssessment` | One of five assessments, judged from the body score. |
| Daily calories | `dailyCalorieKcal` | The recommended daily calorie intake, in kcal. |
| Segments | `segments.leftArm`, `segments.rightArm`, `segments.trunk`, `segments.leftLeg`, `segments.rightLeg` | The `fat` and `muscle` of each body segment. Each has `kg`, `percentOfStandard`, and `level`. |
| Balance | `segments.balance` | Six values: `muscleArms`, `muscleLegs`, `muscleUpperLower`, `fatArms`, `fatLegs`, and `fatUpperLower`. |
| Weight goals | `targets` | `idealWeightKg`, `targetWeightKg`, `weightChangeKg`, `fatChangeKg`, and `muscleChangeKg`. |

A few things to know when you show them:

- `Metric.unit` is an empty string for six metrics: `BMI`, `VISCERAL_FAT`, `BODY_AGE`, `BODY_SCORE`,
  `WAIST_HIP_RATIO`, and `SKELETAL_MUSCLE_INDEX`. Don't add a space after the number for them.
- Each value is rounded to its metric's `decimalPlaces`. Show it with that many decimal places, as
  `format()` does in the example below.
- The `WEIGHT` metric has the same value as `SealedRecord.weightKg`, and `heartRate` has the same value as
  `SealedRecord.heartRateBeatsPerMinute`.
- `healthAssessment` is judged from the value of the `BODY_SCORE` metric, but its ranges differ from that
  metric's `levels`: a score on a boundary falls in the lower range. A score of 70 is `SUBHEALTHY`, while
  the metric's `level` is `FAIR`.
- A segment's `percentOfStandard` compares its mass with a standard amount that the SDK works out for this
  person. 100 means the mass equals the standard amount. Segments have a `level`, but no `bounds`.
- Balance tells how far two sides differ, not which side is larger. `muscleUpperLower` and `fatUpperLower`
  compare the arms with the legs; the trunk isn't part of them.
- In `targets`, changes are positive to gain and negative to lose. `weightChangeKg` is `fatChangeKg` plus
  `muscleChangeKg`. `muscleChangeKg` is never negative, while `fatChangeKg` can be either.

This example shows every part:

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
        Text("Body type: ${nameOf(result.bodyType)}")
        Text("Health: ${nameOf(result.healthAssessment)}")
        result.heartRate?.let { heartRate ->
            val level = heartRate.level?.let { " (${nameOf(it)})" } ?: ""
            Text("Heart rate: ${heartRate.value.toInt()} bpm$level")
        }
        Text("Daily calories: ${result.dailyCalorieKcal} kcal")

        val segments = result.segments
        listOf(
            "Left arm" to segments.leftArm,
            "Right arm" to segments.rightArm,
            "Trunk" to segments.trunk,
            "Left leg" to segments.leftLeg,
            "Right leg" to segments.rightLeg,
        ).forEach { (name, segment) ->
            for ((part, value) in listOf("muscle" to segment.muscle, "fat" to segment.fat)) {
                Text("$name $part: %.1f kg, %.0f%% of standard, ${nameOf(value.level)}"
                    .format(value.kg, value.percentOfStandard))
            }
        }

        val balance = segments.balance
        Text("Muscle balance: arms ${nameOf(balance.muscleArms)}, legs ${nameOf(balance.muscleLegs)}, " +
            "arms and legs ${nameOf(balance.muscleUpperLower)}")
        Text("Fat balance: arms ${nameOf(balance.fatArms)}, legs ${nameOf(balance.fatLegs)}, " +
            "arms and legs ${nameOf(balance.fatUpperLower)}")

        val targets = result.targets
        Text("Ideal weight: %.1f kg, target weight: %.1f kg".format(targets.idealWeightKg, targets.targetWeightKg))
        Text("To reach it: %+.1f kg (fat %+.1f kg, muscle %+.1f kg)"
            .format(targets.weightChangeKg, targets.fatChangeKg, targets.muscleChangeKg))
    }
}
```

### Draw a range bar

A metric's `bounds` divide its range bar into ranges, and its `levels` name them:

- `levels` has one fewer element than `bounds`, and `levels[levelIndex]` is `level`.
- `WATER_PERCENT` and `MUSCLE_PERCENT` have no judgment. Their `bounds` and `levels` are empty, and their
  `levelIndex` and `level` are `null`.
- Read the judgment from `level` or `levelIndex`, not by comparing `value` with `bounds`.

Draw the ranges at equal widths, and highlight the one at `levelIndex`. The outer ends can be far apart, for
example 0 and 130 kg, so widths in proportion to the bounds make the middle ranges too narrow.

```kotlin
@Composable
fun RangeBar(value: MetricValue) {
    // One range per level, all the same width.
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

## Save the record

Every finished measurement comes with a `SealedRecord`. Store its `bytes` with the person's data. When their
age or height changes, pass the record to `Bodyfit.calculate()` to get an updated result without measuring
again. See [Storing and Recalculating Results](StoringAndRecalculatingResults.md).

```kotlin
fun save(record: SealedRecord) {
    database.insertMeasurement(record = record.bytes, measuredAt = System.currentTimeMillis())
}
```

## Use a listener instead

If you'd rather not use coroutines, call `Bodyfit.startMeasure()` and receive the same events through a
`MeasureListener`. Listener methods are called on the main thread by default. Cancel the `BodyfitTask` it
returns when you no longer need the measurement. In a `ViewModel`, cancel it in `onCleared()`, so that
rotating the screen doesn't stop the measurement.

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
        // Handle events as in the example above.
    }

    override fun onFailed(error: BodyfitError) {
        // Show the error.
    }
}
```

Java code uses the same listener API. See [Using the SDK from Java](UsingFromJava.md).

## Next steps

- [Showing Measurement Progress](ShowingMeasurementProgress.md)
- [Storing and Recalculating Results](StoringAndRecalculatingResults.md)
- [Handling Errors](HandlingErrors.md)
- [Using the SDK from Java](UsingFromJava.md)
