# Showing Measurement Progress

[한국어](ko/ShowingMeasurementProgress.md)

Guide the person through a measurement with its phases and live weight.

## Overview

While a measurement runs, `Bodyfit.measure()` emits two kinds of progress: `MeasureEvent.Phase` when the
measurement moves to a new phase, and `MeasureEvent.Weight` whenever the weight on the scale changes.
Use them to tell the person what to do next.

## Follow the phases

Phases arrive in this order. Each phase is reported when it begins.

| Phase | What's happening | What to show |
|---|---|---|
| `CONNECTING` | The SDK is searching for the scale and connecting to it. | "Connecting to the scale…" |
| `PREPARING` | Connected. The SDK is getting the scale ready. | "Getting ready…" |
| `STEP_ON` | The scale is ready and nobody is on it. | "Step on the scale." |
| `WEIGHING` | Someone is on the scale. | "Stand still." |
| `IMPEDANCE` | The scale is measuring body composition. | "Hold the handle and stay still." |
| `HEART_RATE` | The scale is measuring heart rate. | "Keep holding the handle." |
| `CALCULATING` | The scale has finished. The SDK is calculating the result. | "Calculating…" |

Before body composition is measured, the phase can go back and forth between `STEP_ON` and `WEIGHING` as
the person steps on and off. If the person is already on the scale when it's ready, `STEP_ON` is skipped.

When `STEP_ON` begins, the person has about 10 seconds to step on. If nobody steps on, the scale turns off
and the flow throws a `BodyfitException` with `BodyfitError.SCALE_POWERED_OFF`. Call `measure()` again to
turn the scale back on.

The scale's own screen also tells the person to step on and to hold the handle. It doesn't show the
result, so show the result in your app.

Each measurement also sets the scale's clock to the phone's current time and time zone. The scale shows
the time in 24-hour format.

```kotlin
fun describe(phase: MeasurePhase): String = when (phase) {
    MeasurePhase.CONNECTING -> "Connecting to the scale…"
    MeasurePhase.PREPARING -> "Getting ready…"
    MeasurePhase.STEP_ON -> "Step on the scale."
    MeasurePhase.WEIGHING -> "Stand still."
    MeasurePhase.IMPEDANCE -> "Hold the handle and stay still."
    MeasurePhase.HEART_RATE -> "Keep holding the handle."
    MeasurePhase.CALCULATING -> "Calculating…"
}
```

## Show the live weight

`MeasureEvent.Weight` reports the weight as it changes. `stable` becomes `true` once the weight has
settled, so you can show the moving weight lightly and the settled weight clearly. Keep the latest
`MeasureEvent.Weight` in your `ViewModel`, and show it:

```kotlin
@Composable
fun LiveWeight(weight: MeasureEvent.Weight) {
    Text(
        text = "%.${Metric.WEIGHT.decimalPlaces}f kg".format(weight.kg),
        modifier = Modifier.alpha(if (weight.stable) 1f else 0.5f),
    )
}
```

The weight is always in kilograms, even when the scale shows pounds. To show pounds, convert it:

```kotlin
val pounds = kg / 0.45359237
```

## Keep the person on the scale until the end

The measurement ends with `MeasureEvent.Done` or `MeasureEvent.Rejected`. Ask the person to stay on the
scale and hold the handle until then. What happens if they don't depends on when:

- If they step off before the weight settles, the scale turns off after about 10 seconds and the flow
  throws a `BodyfitException` with `BodyfitError.SCALE_POWERED_OFF`.
- If they step off or let go of the handle after the weight settles, the measurement ends with
  `MeasureEvent.Rejected`. The record has the weight but no body composition.

The flow also fails with `BodyfitError.OVERLOADED` if the weight goes over 182.5 kg, because the scale
turns off, and with
`BodyfitError.TIMEOUT` if the measurement doesn't finish within 90 seconds. See
[Handling Errors](HandlingErrors.md) for every error.

## Keep the screen on

A measurement can take more than a minute, and the person can't touch the phone while holding the handle.
If the screen turns off during that time, the system can stop your app before the result arrives. Keep the
screen on while a measurement runs, and let it turn off again when the measurement ends.

In Compose, turn on `keepScreenOn` for the view while a composable is shown:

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

Track in your `ViewModel` whether a measurement is running:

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

Then keep the screen on only while it runs:

```kotlin
if (viewModel.isMeasuring) {
    KeepScreenOn()
}
```

In an Activity that uses Views, add `WindowManager.LayoutParams.FLAG_KEEP_SCREEN_ON` to the window when the
measurement starts, and clear it when the measurement ends.

## Stop when the person leaves

If you collect the flow in `viewModelScope`, the measurement stops when the person closes the screen: the
`ViewModel` is cleared, its coroutines are cancelled, and the SDK stops the measurement and disconnects. No
more events arrive. Rotating the screen doesn't stop the measurement, because the `ViewModel` stays.

Don't collect a measurement in an Activity's `lifecycleScope`. By default, rotating the screen recreates the
Activity, which cancels the measurement.

To also stop when your app goes to the background, cancel the measurement when the screen stops, unless the
Activity is only being recreated for a configuration change such as rotation:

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

In an Activity that uses Views, do the same in `onStop()`: cancel only when `isChangingConfigurations` is
`false`.
