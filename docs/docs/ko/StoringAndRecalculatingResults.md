# 기록 저장과 다시 계산하기

[English](../StoringAndRecalculatingResults.md)

측정마다 봉인된 기록으로 보관하고, 사용자의 프로필이 바뀌면 체성분을 다시 계산합니다.

## 개요

끝난 측정에는 언제나 `SealedRecord` 가 함께 옵니다. 그 측정의 원본을 암호화한 것입니다.
안에 든 임피던스는 SDK 만 읽을 수 있습니다. 기록이 있으면 언제든 체성분을 다시 계산할 수 있습니다.
예를 들어 사용자가 나이를 고친 뒤에 다시 계산할 수 있습니다. 반면 지어낸 값으로 결과를 계산할 수는
없습니다.

## 기록 저장하기

`SealedRecord.bytes` 를 손대지 않고 그대로, 측정한 시각과 함께 저장하세요. 기록에는 시각이 들어 있지
않으므로, 측정이 끝났을 때 앱이 직접 시각을 적어 둡니다.

```kotlin
val record = when (event) {
    is MeasureEvent.Done -> event.record
    is MeasureEvent.Rejected -> event.record
    else -> return
}
val measurement = StoredMeasurement(
    record = Base64.encodeToString(record.bytes, Base64.NO_WRAP),
    measuredAt = System.currentTimeMillis(),
)
server.upload(measurement)
```

거절된 측정의 기록도 저장하세요. 체중이 들어 있고, 심박수를 측정했다면 심박수도 들어 있습니다.

## 계산하지 않고 체중 읽기

`SealedRecord.weightKg` 와 `SealedRecord.heartRateBeatsPerMinute` 는 프로필이 필요 없습니다. 그래서 기록
목록을 보여 줄 때 줄마다 체성분을 계산하지 않고도 이 값을 보여 줄 수 있습니다.

```kotlin
val record = SealedRecord(storedBytes)
val weightLabel = "%.${Metric.WEIGHT.decimalPlaces}f kg".format(record.weightKg)
```

`SealedRecord` 생성자는 바이트가 손상되었거나 바뀌었으면 `BodyfitError.INVALID_RECORD` 가 담긴
`BodyfitException` 을, 더 새 버전의 SDK 가 만든 기록이면 `BodyfitError.UNSUPPORTED_RECORD_VERSION` 이 담긴
`BodyfitException` 을 던집니다.

## 다시 계산하기

기록과 사용자의 현재 프로필을 `Bodyfit.calculate()` 에 넘깁니다. 새 `BodyResult` 가 담긴
`CalculationOutcome.Success`, 또는 체성분을 계산하지 못한 이유가 담긴 `CalculationOutcome.Rejected` 를
돌려줍니다. 같은 기록과 같은 프로필은 언제나 같은 결과를 냅니다.

```kotlin
// 사용자가 나이를 35세에서 36세로 고쳤습니다.
val profile = Profile(heightCm = 172, age = 36, sex = Sex.MALE)

history = history.map { stored ->
    val record = SealedRecord(stored.recordBytes)
    when (val outcome = bodyfit.calculate(record, profile)) {
        is CalculationOutcome.Success -> stored.copy(result = outcome.result, rejectionReason = null)
        is CalculationOutcome.Rejected -> stored.copy(result = null, rejectionReason = outcome.error)
    }
}
```

`calculate()` 는 호출한 스레드에서 실행되고 블루투스를 쓰지 않으므로, 가까이에 바디핏이 없어도 호출할 수
있습니다.
