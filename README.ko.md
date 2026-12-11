# Android 용 바디핏 SDK

[English](README.md)

바디핏을 찾고, 블루투스로 체성분을 측정하고, 저장한 결과를 다시 계산합니다.

## 요구 사항

- Android 7.0(API 레벨 24) 이상
- Android Gradle Plugin 8.0 이상, `compileSdk` 34 이상
- Gradle 을 실행할 JDK 17 이상. 앱의 `compileOptions` 는 Android Studio 프로젝트 템플릿처럼 Java 11 로 두어도
  됩니다.
- 앱이 Kotlin 을 쓴다면 Kotlin 2.0 이상. Java 로만 작성한 앱에는 Kotlin 플러그인이 필요 없습니다.
- 실제 기기. Android 에뮬레이터는 블루투스로 바디핏에 연결할 수 없습니다.
- SDK 는 arm64-v8a · armeabi-v7a · x86_64 네이티브 코드를 담고 있고, 32비트 x86 코드는 담고 있지 않습니다.
  설치에 나온 대로 `ndk.abiFilters` 로 앱을 이 ABI 들로 한정하세요.

## 설치

`settings.gradle.kts` 에 저장소를 추가합니다.

```kotlin
dependencyResolutionManagement {
    repositories {
        google()
        mavenCentral()
        maven("https://bfitappcoach.github.io/bodyfit-sdk-android")
    }
}
```

앱 모듈의 `build.gradle.kts` 에 SDK 를 추가합니다.

```kotlin
dependencies {
    implementation("kr.bfit:bodyfit-sdk:1.0.0")
}
```

같은 `build.gradle.kts` 에서 앱을 SDK 의 ABI 로 한정합니다. Jetpack Compose 를 비롯한 몇몇 라이브러리는
32비트 x86 코드를 담고 있어서, 이 설정이 없으면 32비트 x86 기기나 에뮬레이터가 앱을 설치하고 앱이 SDK 를 쓸 때
강제 종료됩니다.

```kotlin
android {
    defaultConfig {
        ndk {
            abiFilters += listOf("arm64-v8a", "armeabi-v7a", "x86_64")
        }
    }
}
```

## 앱 설정

SDK 의 매니페스트가 필요한 블루투스 권한을 선언합니다. SDK 는 권한을 요청하지 않으므로, 바디핏을 찾거나
측정하기 전에 앱이 요청하세요.

- Android 12 이상: `BLUETOOTH_SCAN` 과 `BLUETOOTH_CONNECT`
- Android 11 이하: `ACCESS_FINE_LOCATION`, 그리고 위치 켜기

## 빠른 시작

이 예제는 Jetpack Compose 를 쓰는 Android Studio 의 Empty Activity 템플릿으로 만든 새 프로젝트에 맞습니다.
`viewModel()` 도 쓰므로, 앱 모듈에 `androidx.lifecycle:lifecycle-viewmodel-compose` 를 다른
`androidx.lifecycle` 라이브러리와 같은 버전으로 추가하세요. Jetpack Compose 를 쓰므로 설치에 나온 ABI 설정도
필요합니다.

앱 전체에서 `Bodyfit` 을 하나만 만들어 `Application` 클래스에 두고, 이 클래스를 `AndroidManifest.xml` 에
`android:name=".MyApplication"` 으로 등록합니다. 사용자가 바디핏에 올라서기 전에 `measure()` 를 호출합니다.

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
                // 바디핏을 찾습니다. 찾기는 저절로 멈추지 않으므로 30초가 지나면 그만둡니다.
                val scale = withTimeoutOrNull(30.seconds) { bodyfit.scan().first() }
                if (scale == null) {
                    message = "바디핏을 찾지 못했습니다. 바디핏에 올라서서 켜 주세요."
                    return@launch
                }

                // 사용자를 측정합니다.
                val profile = Profile(heightCm = 172, age = 35, sex = Sex.MALE)

                bodyfit.measure(scale.scaleId, profile).collect { event ->
                    when (event) {
                        is MeasureEvent.Phase -> message = event.phase.name
                        is MeasureEvent.Weight -> message = "%.${Metric.WEIGHT.decimalPlaces}f kg".format(event.kg)
                        is MeasureEvent.Done -> {
                            val fat = event.result.metrics.getValue(Metric.FAT_PERCENT)
                            message = "체지방률: %.${Metric.FAT_PERCENT.decimalPlaces}f %%".format(fat.value)
                            save(event.record)
                        }
                        is MeasureEvent.Rejected -> {
                            message = "%.${Metric.WEIGHT.decimalPlaces}f kg, 체성분 없음: ${event.error}".format(event.record.weightKg)
                            save(event.record)
                        }
                    }
                }
            } catch (exception: BodyfitException) {
                message = "오류: ${exception.error}"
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
    // SDK 는 권한을 요청하지 않습니다. 권한을 요청한 뒤 시작합니다.
    val requestPermissions = rememberLauncherForActivityResult(
        ActivityResultContracts.RequestMultiplePermissions()
    ) { results ->
        if (results.values.all { it }) viewModel.quickStart()
    }

    Column(Modifier.safeDrawingPadding()) {
        Button(onClick = { requestPermissions.launch(bluetoothPermissions) }) {
            Text("측정")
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

`save()` 는 앱의 저장소를 뜻합니다. 단계마다, 오류마다 무엇을 보여 줄지는 안내 글을 참고하세요.

## 문서

- [안내 글(한국어)](https://bfitappcoach.github.io/bodyfit-sdk-android/docs/ko/). Java 로 작성한 앱을 위한 글도 있습니다.
- [안내 글(영어)](https://bfitappcoach.github.io/bodyfit-sdk-android/docs/)
- [API 문서(영어)](https://bfitappcoach.github.io/bodyfit-sdk-android/api/)

## 라이선스

[LICENSE](LICENSE) 를 참고하세요.

## 문의

문의는 바디핏 담당자에게 연락해 주세요.
