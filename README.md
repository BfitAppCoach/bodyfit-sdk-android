# Bodyfit SDK for Android

[한국어](README.ko.md)

Find Bodyfit scales, measure body composition over Bluetooth, and recalculate stored results.

## Requirements

- Android 7.0 (API level 24) or later
- Android Gradle Plugin 8.0 or later, and `compileSdk` 34 or later
- JDK 17 or later to run Gradle. Your app's `compileOptions` can stay at Java 11, as in Android Studio's
  project templates.
- Kotlin 2.0 or later, if your app uses Kotlin. An app written only in Java doesn't need the Kotlin plugin.
- A real device. The Android Emulator can't reach a scale over Bluetooth.
- The SDK includes native code for arm64-v8a, armeabi-v7a, and x86_64, but not for 32-bit x86. Limit your
  app to these ABIs with `ndk.abiFilters`, as shown in Installation.

## Installation

Add the repository to `settings.gradle.kts`:

```kotlin
dependencyResolutionManagement {
    repositories {
        google()
        mavenCentral()
        maven("https://bfitappcoach.github.io/bodyfit-sdk-android")
    }
}
```

Add the SDK to your app module's `build.gradle.kts`:

```kotlin
dependencies {
    implementation("kr.bfit:bodyfit-sdk:1.0.1")
}
```

Limit your app to the SDK's ABIs in the same `build.gradle.kts`. Jetpack Compose and some other libraries
include 32-bit x86 code; without this filter, a 32-bit x86 device or emulator installs your app, and your
app crashes when it uses the SDK.

```kotlin
android {
    defaultConfig {
        ndk {
            abiFilters += listOf("arm64-v8a", "armeabi-v7a", "x86_64")
        }
    }
}
```

## App setup

The SDK's manifest declares the Bluetooth permissions it needs. The SDK doesn't request them; request
them before you scan or measure:

- Android 12 and later: `BLUETOOTH_SCAN` and `BLUETOOTH_CONNECT`
- Android 11 and earlier: `ACCESS_FINE_LOCATION`, with location turned on

## Quick start

This example fits a new project from Android Studio's Empty Activity template, which uses Jetpack Compose.
It also uses `viewModel()`, so add `androidx.lifecycle:lifecycle-viewmodel-compose` to your app module, in
the same version as your other `androidx.lifecycle` libraries. Because it uses Jetpack Compose, it also needs
the ABI filter from Installation.

Create one `Bodyfit` for your whole app in your `Application` class, and register the class in
`AndroidManifest.xml` with `android:name=".MyApplication"`. Call `measure()` before the person steps on the
scale.

```kotlin
import android.Manifest
import android.app.Application
import android.os.Build
import android.os.Bundle
import androidx.activity.ComponentActivity
import androidx.activity.compose.rememberLauncherForActivityResult
import androidx.activity.compose.setContent
import androidx.activity.result.contract.ActivityResultContracts
import androidx.compose.foundation.layout.Column
import androidx.compose.foundation.layout.safeDrawingPadding
import androidx.compose.material3.Button
import androidx.compose.material3.Text
import androidx.compose.runtime.Composable
import androidx.compose.runtime.getValue
import androidx.compose.runtime.mutableStateOf
import androidx.compose.runtime.setValue
import androidx.compose.ui.Modifier
import androidx.lifecycle.AndroidViewModel
import androidx.lifecycle.viewModelScope
import androidx.lifecycle.viewmodel.compose.viewModel
import kotlinx.coroutines.flow.first
import kotlinx.coroutines.launch
import kotlinx.coroutines.withTimeoutOrNull
import kr.bfit.bodyfit.*
import kotlin.time.Duration.Companion.seconds

class MyApplication : Application() {
    val bodyfit by lazy { Bodyfit(this) }
}

class MeasureViewModel(application: Application) : AndroidViewModel(application) {
    private val bodyfit = getApplication<MyApplication>().bodyfit

    var message by mutableStateOf("")
        private set

    fun quickStart() {
        viewModelScope.launch {
            try {
                // Find a scale. Scanning doesn't stop by itself, so give up after 30 seconds.
                val scale = withTimeoutOrNull(30.seconds) { bodyfit.scan().first() }
                if (scale == null) {
                    message = "No scale found. Step on the scale to turn it on."
                    return@launch
                }

                // Measure a person.
                val profile = Profile(heightCm = 172, age = 35, sex = Sex.MALE)

                bodyfit.measure(scale.scaleId, profile).collect { event ->
                    when (event) {
                        is MeasureEvent.Phase -> message = event.phase.name
                        is MeasureEvent.Weight -> message = "%.${Metric.WEIGHT.decimalPlaces}f kg".format(event.kg)
                        is MeasureEvent.Done -> {
                            val fat = event.result.metrics.getValue(Metric.FAT_PERCENT)
                            message = "Body fat: %.${Metric.FAT_PERCENT.decimalPlaces}f %%".format(fat.value)
                            save(event.record)
                        }
                        is MeasureEvent.Rejected -> {
                            message = "%.${Metric.WEIGHT.decimalPlaces}f kg, no body composition: ${event.error}".format(event.record.weightKg)
                            save(event.record)
                        }
                    }
                }
            } catch (exception: BodyfitException) {
                message = "Error: ${exception.error}"
            }
        }
    }
}

val bluetoothPermissions =
    if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.S) {
        arrayOf(Manifest.permission.BLUETOOTH_SCAN, Manifest.permission.BLUETOOTH_CONNECT)
    } else {
        arrayOf(Manifest.permission.ACCESS_FINE_LOCATION)
    }

@Composable
fun MeasureScreen(viewModel: MeasureViewModel = viewModel()) {
    // The SDK doesn't request permissions. Request them, then start.
    val requestPermissions = rememberLauncherForActivityResult(
        ActivityResultContracts.RequestMultiplePermissions()
    ) { results ->
        if (results.values.all { it }) viewModel.quickStart()
    }

    Column(Modifier.safeDrawingPadding()) {
        Button(onClick = { requestPermissions.launch(bluetoothPermissions) }) {
            Text("Measure")
        }
        Text(viewModel.message)
    }
}

class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContent { MeasureScreen() }
    }
}
```

`save()` stands for your app's own storage. See the guides for what to show in each phase and for each error.

## Documentation

- [Guides](https://bfitappcoach.github.io/bodyfit-sdk-android/docs/), including one for apps written in Java
- [API reference](https://bfitappcoach.github.io/bodyfit-sdk-android/api/)

## License

See [LICENSE](LICENSE).

## Support

For support, contact your Bodyfit representative.
