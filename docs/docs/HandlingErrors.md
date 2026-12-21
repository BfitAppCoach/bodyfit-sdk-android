# Handling Errors

[한국어](ko/HandlingErrors.md)

Tell the person what went wrong and what to do next when a scan, measurement, or calculation can't finish.

## Overview

Two kinds of problems can happen. A `BodyfitError` means the scan or measurement stopped, so there's
no result. A `CalculationError` means the measurement finished but body composition couldn't be
calculated, so you still have the weight.

Cancelling isn't an error. When you cancel the coroutine that collects a flow, or cancel a `BodyfitTask`,
the scan or measurement just stops: no `BodyfitException` is thrown, and no listener method is called.

## Respond to Bodyfit errors

Flows, `findWifiNetworks()`, and `updateFirmware()` throw a `BodyfitException` whose `error` tells what happened.
Listeners receive the same error through `ScanListener.onFailed`, `MeasureListener.onFailed`,
`WifiNetworksListener.onFailed`, and `FirmwareUpdateListener.onFailed`.

| Error | When it happens | What to tell the person |
|---|---|---|
| `BLUETOOTH_OFF` | Bluetooth is turned off. | Turn on Bluetooth. |
| `PERMISSION_DENIED` | Your app doesn't have the Bluetooth permissions. | Allow nearby devices (or location) in Settings. |
| `LOCATION_OFF` | Location is turned off, on Android 11 and earlier. | Turn on location. |
| `NOT_FOUND` | The scale wasn't found within 30 seconds. It has been off for more than about 10 minutes, its battery is low, or it's too far away. | Step on the scale briefly to turn it on, then try again. If it doesn't turn on, charge it. |
| `CONNECTION_FAILED` | The scale was found but couldn't be connected to within 10 seconds. | Try again. |
| `DISCONNECTED` | The connection was lost during the measurement, or while finding Wi-Fi networks or starting a firmware update. | Stay close to the scale and try again. |
| `SCALE_POWERED_OFF` | The scale turned off before the measurement finished. Nobody stepped on within about 10 seconds, or the person stepped off before the weight settled. | Step on the scale as soon as it turns on, and stay on until the result appears. |
| `OVERLOADED` | The weight went over 182.5 kg during the measurement, and the scale turned off. | The weight is over the scale's limit. |
| `TIMEOUT` | The measurement didn't finish within 90 seconds, or the scale didn't answer in time while finding Wi-Fi networks or starting a firmware update. | Try again. |
| `BUSY` | Another measurement, Wi-Fi network search, or firmware update start is in progress, or the scale is setting up Wi-Fi or updating. | Wait a moment and try again. |
| `WIFI_JOIN_FAILED` | The scale couldn't join the Wi-Fi network. The password is wrong, the router is too far away, or the name or password is too long (up to 32 bytes for the name and 63 bytes for the password). | Check the Wi-Fi password and try again near the router. |
| `SERVER_UNREACHABLE` | The scale joined the Wi-Fi network but couldn't reach the Bodyfit server. | Check that the Wi-Fi network is connected to the internet. |
| `LOW_BATTERY` | The scale's battery is 5% or lower. | Charge the scale and try again. |
| `INVALID_RECORD` | Only when you restore a `SealedRecord`: the stored bytes are damaged or were changed. | This record can't be read. |
| `UNSUPPORTED_RECORD_VERSION` | Only when you restore a `SealedRecord`: a newer version of the SDK made it. | Update the app to read this record. |
| `INTERNAL_ERROR` | An unexpected error occurred inside the SDK. | Try again. |

Later versions of the SDK may add entries to `BodyfitError` and `CalculationError`. A `when` that lists
every entry without an `else` branch then stops compiling until you handle the new ones, so you don't miss
them.

When you get `BLUETOOTH_OFF`, you can ask the person to turn Bluetooth on:

```kotlin
@Composable
fun TurnOnBluetoothButton() {
    val context = LocalContext.current
    val enableBluetooth = rememberLauncherForActivityResult(
        ActivityResultContracts.StartActivityForResult()
    ) { }

    Button(onClick = {
        if (hasBluetoothPermissions(context)) {
            enableBluetooth.launch(Intent(BluetoothAdapter.ACTION_REQUEST_ENABLE))
        }
    }) {
        Text("Turn on Bluetooth")
    }
}
```

On Android 12 and later, this request needs the `BLUETOOTH_CONNECT` permission, or it fails. The SDK reports
`BLUETOOTH_OFF` only when your app has the Bluetooth permissions, so after that error you can ask right away.
If you ask at another time, check the permissions first, as above. `hasBluetoothPermissions` is in
[Request Bluetooth permissions](GettingStarted.md#request-bluetooth-permissions).

For `PERMISSION_DENIED`, request the permissions again. If the person has turned a permission down for good,
Android doesn't show the request again. You can tell this from `shouldShowRequestPermissionRationale`: right
after a denial, it returns `false` for a permission that Android won't ask for again. See
[Request Bluetooth permissions](GettingStarted.md#request-bluetooth-permissions). Then open your app's page
in Settings:

```kotlin
fun openAppSettings(context: Context) {
    context.startActivity(
        Intent(Settings.ACTION_APPLICATION_DETAILS_SETTINGS, Uri.fromParts("package", context.packageName, null))
    )
}
```

For `LOCATION_OFF`, open the location settings:

```kotlin
fun openLocationSettings(context: Context) {
    context.startActivity(Intent(Settings.ACTION_LOCATION_SOURCE_SETTINGS))
}
```

Pass an Activity context, such as `LocalContext.current` in a composable.

`INVALID_RECORD` and `UNSUPPORTED_RECORD_VERSION` come only from the `SealedRecord` constructor, never from
scanning or measuring. See [Storing and Recalculating Results](StoringAndRecalculatingResults.md).

## Respond to calculation errors

When body composition can't be calculated, the measurement ends with `MeasureEvent.Rejected` instead of an
error, and `Bodyfit.calculate()` returns `CalculationOutcome.Rejected`. Show the weight from the record, and
explain why the rest is missing.

| Reason | What to tell the person |
|---|---|
| `LEFT_ARM_ELECTRODE`, `RIGHT_ARM_ELECTRODE` | Hold the handle firmly with both hands and measure again. |
| `LEFT_LEG_ELECTRODE`, `RIGHT_LEG_ELECTRODE`, `TRUNK_ELECTRODE` | Stand barefoot on the scale, hold the handle, and measure again. |
| `BODY_COMPOSITION_NOT_MEASURED` | Body composition wasn't measured. Hold the handle until the result appears. |
| `AGE_OUT_OF_RANGE` | Body composition is available for ages 6 to 99. |
| `HEIGHT_OUT_OF_RANGE` | Body composition is available for heights from 90 to 220 cm. |
| `WEIGHT_OUT_OF_RANGE` | Body composition is available for weights from 10 to 182.5 kg. |

For age and height, check the profile first: a wrong value in your app's input is a more likely cause
than the person's real age or height.

A weight over 182.5 kg doesn't lead to `WEIGHT_OUT_OF_RANGE` during a measurement. The scale turns off
instead, and the measurement fails with `BodyfitError.OVERLOADED`.
