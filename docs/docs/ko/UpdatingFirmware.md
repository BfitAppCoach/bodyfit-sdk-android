# 펌웨어 업데이트하기

[English](../UpdatingFirmware.md)

바디핏이 Wi-Fi 로 펌웨어를 직접 업데이트하게 합니다.

## 개요

바디핏은 Wi-Fi 로 바디핏 서버에서 새 펌웨어를 직접 받습니다. 앱은 어느 Wi-Fi 를 쓸지 알려 주고 업데이트를
시작하기만 합니다. 먼저 `Bodyfit.findWifiNetworks()` 로 사용자가 Wi-Fi 를 고르게 한 뒤,
`Bodyfit.updateFirmware()` 를 호출하세요.

리스너를 쓴다면 `Bodyfit.startFindWifiNetworks()` 와 `Bodyfit.startUpdateFirmware()` 가 같은 일을 합니다.

## Wi-Fi 고르기

`Bodyfit.findWifiNetworks()` 는 바디핏에 연결해 Wi-Fi 를 찾게 하고, 찾은 Wi-Fi 를 신호가 센 순서대로
`WifiNetwork` 목록으로 돌려줍니다. 최대 20초가 걸립니다.

바디핏은 2.4 GHz Wi-Fi 만 볼 수 있어서, 5 GHz Wi-Fi 는 목록에 나오지 않습니다. 목록이 비어 있으면
사용자에게 공유기 가까이에서 다시 시도해 달라고 안내하세요.

## 업데이트 시작하기

사용자가 고른 `WifiNetwork.ssid` 와 그 Wi-Fi 의 비밀번호를 `Bodyfit.updateFirmware()` 에 넘깁니다.
비밀번호가 없는 Wi-Fi 는 비밀번호로 빈 문자열을 넘기세요. 이 메서드는 바디핏이 업데이트를 시작하면 바로
돌아옵니다.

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
                    status = "Wi-Fi 를 찾지 못했습니다. 공유기 가까이에서 다시 시도해 주세요."
                }
            } catch (exception: BodyfitException) {
                error = exception.error
            }
        }
    }

    // 사용자가 Wi-Fi 를 고르고 비밀번호를 입력하면:
    fun update(scaleId: String, network: WifiNetwork, password: String) {
        error = null
        viewModelScope.launch {
            try {
                bodyfit.updateFirmware(scaleId, network.ssid, password)
                status = "바디핏이 업데이트하고 있습니다. 끝나면 다시 켜집니다."
            } catch (exception: BodyfitException) {
                error = exception.error
            }
        }
    }
}
```

화면에서는 `error` 에 맞는 안내를 보여 주세요. [오류 다루기](HandlingErrors.md#respond-to-bodyfit-errors)를
참고하세요.

## 업데이트하는 동안

- 바디핏 화면에 진행 상황이 나옵니다. 업데이트는 최대 약 4분 걸리고, 끝나면 바디핏이 다시 켜집니다.
- 그때까지 바디핏은 측정할 수 없습니다. 그 사이에 시작한 측정은 `BodyfitError.BUSY` 로 실패합니다.
- 바디핏에 이미 최신 펌웨어가 있으면 아무것도 하지 않습니다.
- SDK 는 업데이트 결과를 알려 주지 않습니다.
- 바디핏은 다음 업데이트를 위해 Wi-Fi 이름과 비밀번호를 기억합니다.

## 오류에 대응하기

바디핏 연결에서 생길 수 있는 오류 말고도, 펌웨어 업데이트는 `WIFI_JOIN_FAILED`, `SERVER_UNREACHABLE`,
`LOW_BATTERY`, `BUSY` 로 실패할 수 있습니다. 각 오류의 뜻과 사용자에게 알릴 말은
[오류 다루기](HandlingErrors.md#respond-to-bodyfit-errors)를 참고하세요.
