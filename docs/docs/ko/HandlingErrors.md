# 오류 다루기

[English](../HandlingErrors.md)

찾기 · 측정 · 계산이 끝까지 가지 못했을 때, 무엇이 잘못되었고 다음에 무엇을 하면 되는지 사용자에게
알려 줍니다.

## 개요

문제는 두 종류입니다. `BodyfitError` 는 찾기나 측정이 멈췄다는 뜻이고, 결과가 없습니다.
`CalculationError` 는 측정은 끝났지만 체성분을 계산하지 못했다는 뜻이고, 체중은 받을 수 있습니다.

취소는 오류가 아닙니다. 플로우를 수집하는 코루틴을 취소하거나 `BodyfitTask` 를 취소하면 찾기나 측정이
그냥 멈춥니다. `BodyfitException` 을 던지지 않고, 리스너 메서드도 호출되지 않습니다.

<a id="respond-to-bodyfit-errors"></a>

## Bodyfit 오류에 대응하기

플로우와 `findWifiNetworks()` · `updateFirmware()` 는 `BodyfitException` 을 던지고, 그 `error` 가 무슨 일이
있었는지 알려 줍니다. 리스너는 같은 오류를 `ScanListener.onFailed`, `MeasureListener.onFailed`,
`WifiNetworksListener.onFailed`, `FirmwareUpdateListener.onFailed` 로 받습니다.

| 오류 | 언제 생기나 | 사용자에게 알릴 말 |
|---|---|---|
| `BLUETOOTH_OFF` | 블루투스가 꺼져 있습니다. | 블루투스를 켜 주세요. |
| `PERMISSION_DENIED` | 앱에 블루투스 권한이 없습니다. | 설정에서 근처 기기(또는 위치)를 허용해 주세요. |
| `LOCATION_OFF` | Android 11 이하에서 위치가 꺼져 있습니다. | 위치를 켜 주세요. |
| `NOT_FOUND` | 30초 안에 바디핏을 찾지 못했습니다. 꺼진 지 약 10분이 넘었거나, 배터리가 부족하거나, 너무 멀리 있습니다. | 바디핏에 잠깐 올라서서 켠 뒤 다시 시도해 주세요. 켜지지 않으면 충전해 주세요. |
| `CONNECTION_FAILED` | 바디핏을 찾았지만 10초 안에 연결하지 못했습니다. | 다시 시도해 주세요. |
| `DISCONNECTED` | 측정, Wi-Fi 찾기, 펌웨어 업데이트 시작 도중에 연결이 끊겼습니다. | 바디핏 가까이에서 다시 시도해 주세요. |
| `SCALE_POWERED_OFF` | 측정이 끝나기 전에 바디핏이 꺼졌습니다. 약 10초 안에 아무도 올라서지 않았거나, 체중이 안정되기 전에 내려왔습니다. | 바디핏이 켜지면 바로 올라서고, 결과가 나올 때까지 내려오지 마세요. |
| `OVERLOADED` | 측정 중에 체중이 182.5 kg 을 넘어 바디핏이 꺼졌습니다. | 바디핏이 측정할 수 있는 체중을 넘었습니다. |
| `TIMEOUT` | 측정이 90초 안에 끝나지 않았거나, Wi-Fi 찾기나 펌웨어 업데이트 시작 중에 바디핏이 제때 답하지 않았습니다. | 다시 시도해 주세요. |
| `BUSY` | 다른 측정, Wi-Fi 찾기, 펌웨어 업데이트 시작이 진행 중이거나, 바디핏이 Wi-Fi 를 설정하거나 업데이트하고 있습니다. | 잠시 뒤에 다시 시도해 주세요. |
| `WIFI_JOIN_FAILED` | 바디핏이 Wi-Fi 에 연결하지 못했습니다. 비밀번호가 틀렸거나, 공유기가 멀거나, 이름 · 비밀번호가 너무 깁니다(이름 32바이트, 비밀번호 63바이트까지). | Wi-Fi 비밀번호를 확인하고 공유기 가까이에서 다시 시도해 주세요. |
| `SERVER_UNREACHABLE` | Wi-Fi 에는 연결했지만 바디핏 서버에 닿지 못했습니다. | 인터넷에 연결된 Wi-Fi 인지 확인해 주세요. |
| `LOW_BATTERY` | 바디핏 배터리가 5% 이하입니다. | 바디핏을 충전한 뒤 다시 시도해 주세요. |
| `INVALID_RECORD` | `SealedRecord` 를 되살릴 때만 생깁니다. 저장한 바이트가 손상되었거나 바뀌었습니다. | 이 기록은 읽을 수 없습니다. |
| `UNSUPPORTED_RECORD_VERSION` | `SealedRecord` 를 되살릴 때만 생깁니다. 더 새 버전의 SDK 가 만든 기록입니다. | 이 기록을 읽으려면 앱을 업데이트해 주세요. |
| `INTERNAL_ERROR` | SDK 안에서 예상하지 못한 오류가 났습니다. | 다시 시도해 주세요. |

나중 버전의 SDK 에서 `BodyfitError` 와 `CalculationError` 에 항목이 더해질 수 있습니다. 그러면 `else` 없이
모든 항목을 나열한 `when` 은 새 항목을 처리할 때까지 컴파일되지 않으므로, 새 항목을 놓치지 않습니다.

`BLUETOOTH_OFF` 를 받으면 사용자에게 블루투스를 켜 달라고 요청할 수 있습니다.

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
        Text("블루투스 켜기")
    }
}
```

Android 12 이상에서는 이 요청에 `BLUETOOTH_CONNECT` 권한이 필요하며, 권한이 없으면 요청이 실패합니다.
SDK 는 앱에 블루투스 권한이 있을 때만 `BLUETOOTH_OFF` 를 알리므로, 이 오류를 받은 뒤에는 바로 요청해도
됩니다. 다른 때에 요청한다면 위 예제처럼 권한부터 확인하세요. `hasBluetoothPermissions` 는
[블루투스 권한 요청하기](GettingStarted.md#request-bluetooth-permissions)에 있습니다.

`PERMISSION_DENIED` 일 때는 권한을 다시 요청하세요. 사용자가 권한을 아예 거절해 두었다면 Android 가 요청
창을 다시 띄우지 않습니다. 이는 `shouldShowRequestPermissionRationale` 로 알 수 있습니다. 거절한 직후에
Android 가 다시 묻지 않을 권한이면 `false` 를 돌려줍니다.
[블루투스 권한 요청하기](GettingStarted.md#request-bluetooth-permissions)를 참고하세요. 그때는 설정에서
앱의 화면을 열어 줍니다.

```kotlin
fun openAppSettings(context: Context) {
    context.startActivity(
        Intent(Settings.ACTION_APPLICATION_DETAILS_SETTINGS, Uri.fromParts("package", context.packageName, null))
    )
}
```

`LOCATION_OFF` 일 때는 위치 설정을 열어 줍니다.

```kotlin
fun openLocationSettings(context: Context) {
    context.startActivity(Intent(Settings.ACTION_LOCATION_SOURCE_SETTINGS))
}
```

컴포저블에서는 `LocalContext.current` 처럼 Activity 의 context 를 넘기세요.

`INVALID_RECORD` 와 `UNSUPPORTED_RECORD_VERSION` 은 `SealedRecord` 생성자에서만 생기고, 찾기나 측정에서는
생기지 않습니다. [기록 저장과 다시 계산하기](StoringAndRecalculatingResults.md)를 참고하세요.

<a id="respond-to-calculation-errors"></a>

## 계산 오류에 대응하기

체성분을 계산하지 못하면 측정은 오류 대신 `MeasureEvent.Rejected` 로 끝나고, `Bodyfit.calculate()` 는
`CalculationOutcome.Rejected` 를 돌려줍니다. 기록에 든 체중을 보여 주고, 나머지가 왜 없는지 설명하세요.

| 이유 | 사용자에게 알릴 말 |
|---|---|
| `LEFT_ARM_ELECTRODE`, `RIGHT_ARM_ELECTRODE` | 손잡이를 양손으로 꼭 잡고 다시 측정해 주세요. |
| `LEFT_LEG_ELECTRODE`, `RIGHT_LEG_ELECTRODE`, `TRUNK_ELECTRODE` | 맨발로 바디핏에 올라서서 손잡이를 잡고 다시 측정해 주세요. |
| `BODY_COMPOSITION_NOT_MEASURED` | 체성분이 측정되지 않았습니다. 결과가 나올 때까지 손잡이를 잡고 계세요. |
| `AGE_OUT_OF_RANGE` | 체성분은 6세부터 99세까지 계산할 수 있습니다. |
| `HEIGHT_OUT_OF_RANGE` | 체성분은 키 90 cm 부터 220 cm 까지 계산할 수 있습니다. |
| `WEIGHT_OUT_OF_RANGE` | 체성분은 체중 10 kg 부터 182.5 kg 까지 계산할 수 있습니다. |

나이와 키는 프로필부터 확인하세요. 사용자의 실제 나이나 키가 범위를 벗어난 경우보다, 앱에 값이 잘못
입력된 경우가 더 흔합니다.

측정 중에 체중이 182.5 kg 을 넘으면 `WEIGHT_OUT_OF_RANGE` 가 되지 않습니다. 대신 바디핏이 꺼지고, 측정이
`BodyfitError.OVERLOADED` 로 실패합니다.
