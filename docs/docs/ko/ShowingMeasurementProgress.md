# 측정 과정 보여 주기

[English](../ShowingMeasurementProgress.md)

측정 단계와 실시간 체중으로 사용자를 안내합니다.

## 개요

측정이 진행되는 동안 `Bodyfit.measure()` 는 두 가지를 내보냅니다. 측정이 새 단계로 넘어갈 때의
`MeasureEvent.Phase`, 그리고 바디핏 위의 체중이 바뀔 때마다의 `MeasureEvent.Weight` 입니다.
이 둘로 사용자에게 다음에 할 일을 알려 주세요.

## 단계 따라가기

단계는 아래 순서로 옵니다. 각 단계는 시작될 때 알려 줍니다.

| 단계 | 일어나는 일 | 보여 줄 문구 |
|---|---|---|
| `CONNECTING` | SDK 가 바디핏을 찾아 연결하고 있습니다. | "바디핏에 연결하는 중…" |
| `PREPARING` | 연결되었습니다. SDK 가 바디핏을 준비시키고 있습니다. | "준비 중…" |
| `STEP_ON` | 바디핏이 준비되었고 아무도 올라서지 않았습니다. | "바디핏에 올라서 주세요." |
| `WEIGHING` | 누군가 바디핏 위에 있습니다. | "움직이지 말고 서 계세요." |
| `IMPEDANCE` | 바디핏이 체성분을 측정하고 있습니다. | "손잡이를 잡고 가만히 계세요." |
| `HEART_RATE` | 바디핏이 심박수를 측정하고 있습니다. | "손잡이를 계속 잡고 계세요." |
| `CALCULATING` | 바디핏의 측정이 끝났습니다. SDK 가 결과를 계산하고 있습니다. | "계산 중…" |

체성분을 측정하기 전에는 사용자가 올라섰다 내려오는 데 따라 단계가 `STEP_ON` 과 `WEIGHING` 사이를 오갈 수
있습니다. 바디핏이 준비되었을 때 사용자가 이미 올라서 있으면 `STEP_ON` 은 건너뜁니다.

`STEP_ON` 이 시작되면 사용자는 약 10초 안에 올라서야 합니다. 아무도 올라서지 않으면 바디핏이 꺼지고
플로우가 `BodyfitError.SCALE_POWERED_OFF` 가 담긴 `BodyfitException` 을 던집니다. 바디핏을 다시 켜려면
`measure()` 를 다시 호출하세요.

바디핏 본체의 화면도 올라서라는 안내와 손잡이를 잡으라는 안내를 보여 줍니다. 본체 화면에는 결과가 나오지
않으므로, 결과는 앱에서 보여 주세요.

측정할 때마다 바디핏의 시계도 휴대폰의 현재 시각과 시간대로 맞춰집니다. 바디핏은 시각을 24시간제로
보여 줍니다.

```kotlin
fun describe(phase: MeasurePhase): String = when (phase) {
    MeasurePhase.CONNECTING -> "바디핏에 연결하는 중…"
    MeasurePhase.PREPARING -> "준비 중…"
    MeasurePhase.STEP_ON -> "바디핏에 올라서 주세요."
    MeasurePhase.WEIGHING -> "움직이지 말고 서 계세요."
    MeasurePhase.IMPEDANCE -> "손잡이를 잡고 가만히 계세요."
    MeasurePhase.HEART_RATE -> "손잡이를 계속 잡고 계세요."
    MeasurePhase.CALCULATING -> "계산 중…"
}
```

## 실시간 체중 보여 주기

`MeasureEvent.Weight` 는 체중이 바뀌는 대로 알려 줍니다. 체중이 안정되면 `stable` 이 `true` 가 되므로,
움직이는 체중은 흐리게, 안정된 체중은 또렷하게 보여 줄 수 있습니다. 가장 최근의 `MeasureEvent.Weight` 를
`ViewModel` 에 두고 보여 주세요.

```kotlin
@Composable
fun LiveWeight(weight: MeasureEvent.Weight) {
    Text(
        text = "%.${Metric.WEIGHT.decimalPlaces}f kg".format(weight.kg),
        modifier = Modifier.alpha(if (weight.stable) 1f else 0.5f),
    )
}
```

체중은 바디핏이 파운드로 표시하고 있어도 언제나 킬로그램으로 옵니다. 파운드로 보여 주려면 바꿔서 씁니다.

```kotlin
val pounds = kg / 0.45359237
```

## 끝날 때까지 바디핏 위에 있게 하기

측정은 `MeasureEvent.Done` 또는 `MeasureEvent.Rejected` 로 끝납니다. 그때까지 바디핏 위에 서서 손잡이를
잡고 있도록 사용자에게 안내하세요. 그러지 않으면 언제 벗어났느냐에 따라 결과가 달라집니다.

- 체중이 안정되기 전에 내려오면, 바디핏이 약 10초 뒤에 꺼지고 플로우가
  `BodyfitError.SCALE_POWERED_OFF` 가 담긴 `BodyfitException` 을 던집니다.
- 체중이 안정된 뒤에 내려오거나 손잡이를 놓으면, 측정이 `MeasureEvent.Rejected` 로 끝납니다.
  기록에는 체중만 있고 체성분은 없습니다.

체중이 182.5 kg 을 넘으면 바디핏이 꺼지므로 플로우가 `BodyfitError.OVERLOADED` 로 실패하고, 측정이 90초 안에 끝나지 않으면
`BodyfitError.TIMEOUT` 으로 실패합니다. 모든 오류는 [오류 다루기](HandlingErrors.md)를 참고하세요.

## 화면을 켜 두기

측정은 1분 넘게 걸릴 수 있고, 사용자는 손잡이를 잡고 있는 동안 휴대폰을 만질 수 없습니다. 그동안 화면이
꺼지면 결과가 오기 전에 시스템이 앱을 멈출 수 있습니다. 측정하는 동안 화면을 켜 두고, 측정이 끝나면
다시 꺼질 수 있게 하세요.

Compose 에서는 컴포저블이 보이는 동안 뷰의 `keepScreenOn` 을 켭니다.

```kotlin
@Composable
fun KeepScreenOn() {
    val view = LocalView.current
    DisposableEffect(view) {
        view.keepScreenOn = true
        onDispose { view.keepScreenOn = false }
    }
}
```

측정이 진행 중인지는 `ViewModel` 에서 기록합니다.

```kotlin
var isMeasuring by mutableStateOf(false)
    private set

fun measure(scaleId: String, profile: Profile) {
    if (isMeasuring) return
    isMeasuring = true
    measureJob = viewModelScope.launch {
        try {
            bodyfit.measure(scaleId, profile).collect { event -> show(event) }
        } catch (exception: BodyfitException) {
            error = exception.error
        } finally {
            isMeasuring = false
        }
    }
}

fun stop() {
    measureJob?.cancel()
}
```

그리고 측정하는 동안에만 화면을 켜 둡니다.

```kotlin
if (viewModel.isMeasuring) {
    KeepScreenOn()
}
```

View 를 쓰는 Activity 에서는 측정을 시작할 때 창에 `WindowManager.LayoutParams.FLAG_KEEP_SCREEN_ON` 을
더하고, 측정이 끝나면 지우세요.

## 사용자가 화면을 떠나면 멈추기

`viewModelScope` 에서 플로우를 수집하면, 사용자가 화면을 닫을 때 측정이 멈춥니다. `ViewModel` 이 정리되면서
코루틴이 취소되고, SDK 가 측정을 멈추고 연결을 끊습니다. 이벤트는 더 오지 않습니다. 화면을 돌려도
`ViewModel` 은 남아 있으므로 측정은 멈추지 않습니다.

측정을 Activity 의 `lifecycleScope` 에서 수집하지 마세요. 기본 설정에서는 화면을 돌리면 Activity 가 다시
만들어지면서 측정이 취소됩니다.

앱이 백그라운드로 갈 때도 멈추려면, 화면이 멈출 때 측정을 취소하세요. 다만 화면 회전 같은 구성 변경으로
Activity 가 다시 만들어지는 중이면 취소하지 않습니다.

```kotlin
@Composable
fun StopWhenInBackground(viewModel: MeasureViewModel) {
    val activity = LocalActivity.current
    LifecycleEventEffect(Lifecycle.Event.ON_STOP) {
        if (activity?.isChangingConfigurations != true) {
            viewModel.stop()
        }
    }
}
```

View 를 쓰는 Activity 에서는 `onStop()` 에서 같은 일을 합니다. `isChangingConfigurations` 가 `false` 일
때만 취소하세요.
