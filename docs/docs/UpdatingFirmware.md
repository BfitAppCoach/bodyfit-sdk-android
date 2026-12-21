# Updating Firmware

[한국어](ko/UpdatingFirmware.md)

Have the scale update its own firmware over Wi-Fi.

## Overview

The scale downloads new firmware from the Bodyfit server by itself, over Wi-Fi. Your app only tells it which
Wi-Fi network to use and starts the update. First call `Bodyfit.findWifiNetworks()` to let the person pick a
network, then call `Bodyfit.updateFirmware()`.

If you use listeners, `Bodyfit.startFindWifiNetworks()` and `Bodyfit.startUpdateFirmware()` do the same.

## Pick a Wi-Fi network

`Bodyfit.findWifiNetworks()` connects to the scale, has it look for Wi-Fi networks, and returns the networks
it found as `WifiNetwork`s, strongest signal first. It takes up to 20 seconds.

The scale sees only 2.4 GHz networks, so 5 GHz networks aren't in the list. If the list is empty, ask the
person to move closer to the router and try again.

## Start the update

Pass the `WifiNetwork.ssid` the person picked and the network's password to `Bodyfit.updateFirmware()`. For
an open network, pass an empty string as the password. The method returns as soon as the scale starts
updating.

```kotlin
class FirmwareUpdateViewModel(application: Application) : AndroidViewModel(application) {
    private val bodyfit = getApplication<MyApplication>().bodyfit

    var networks by mutableStateOf<List<WifiNetwork>>(emptyList())
        private set
    var status by mutableStateOf("")
        private set
    var error by mutableStateOf<BodyfitError?>(null)
        private set

    fun findNetworks(scaleId: String) {
        error = null
        viewModelScope.launch {
            try {
                networks = bodyfit.findWifiNetworks(scaleId)
                if (networks.isEmpty()) {
                    status = "No Wi-Fi network found. Move closer to the router and try again."
                }
            } catch (exception: BodyfitException) {
                error = exception.error
            }
        }
    }

    // When the person picks a network and enters its password:
    fun update(scaleId: String, network: WifiNetwork, password: String) {
        error = null
        viewModelScope.launch {
            try {
                bodyfit.updateFirmware(scaleId, network.ssid, password)
                status = "The scale is updating. It restarts when it's done."
            } catch (exception: BodyfitException) {
                error = exception.error
            }
        }
    }
}
```

Show a message for `error` on your screen; see [Handling Errors](HandlingErrors.md#respond-to-bodyfit-errors).

## While the scale updates

- The scale shows its progress on its display. The update takes up to about 4 minutes, and the scale
  restarts when it's done.
- The scale can't measure until then. A measurement started meanwhile fails with `BodyfitError.BUSY`.
- If the scale already has the newest firmware, it does nothing.
- The SDK doesn't report the result of the update.
- The scale remembers the network name and password for later updates.

## Handle errors

Besides the errors that can stop any connection to the scale, updating the firmware can fail with
`WIFI_JOIN_FAILED`, `SERVER_UNREACHABLE`, `LOW_BATTERY`, and `BUSY`. See
[Handling Errors](HandlingErrors.md#respond-to-bodyfit-errors) for what each means and what to tell the
person.
