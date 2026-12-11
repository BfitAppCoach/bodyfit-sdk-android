# Storing and Recalculating Results

[한국어](ko/StoringAndRecalculatingResults.md)

Keep each measurement as a sealed record, and calculate its body composition again when the person's
profile changes.

## Overview

Every finished measurement comes with a `SealedRecord`: the encrypted original of that measurement.
Only the SDK can read the impedance inside it. You can calculate body composition from a record again at
any time — for example, after the person corrects their age — but nobody can calculate a result from
made-up values.

## Store the record

Store `SealedRecord.bytes` exactly as they are, together with the time of the measurement. The record
doesn't contain the time, so record it yourself when the measurement finishes.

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

Store the record of a rejected measurement too. It still has the weight, and the heart rate if it
was measured.

## Read the weight without calculating

`SealedRecord.weightKg` and `SealedRecord.heartRateBeatsPerMinute` don't need a profile, so you can show
them in a history list without calculating body composition for every row.

```kotlin
val record = SealedRecord(storedBytes)
val weightLabel = "%.${Metric.WEIGHT.decimalPlaces}f kg".format(record.weightKg)
```

The `SealedRecord` constructor throws a `BodyfitException` with `BodyfitError.INVALID_RECORD` if the bytes
are damaged or were changed, and with `BodyfitError.UNSUPPORTED_RECORD_VERSION` if a newer version of the
SDK made them.

## Calculate again

Pass the record and the person's current profile to `Bodyfit.calculate()`. It returns
`CalculationOutcome.Success` with a new `BodyResult`, or `CalculationOutcome.Rejected` with the reason body
composition couldn't be calculated. The same record and profile always give the same result.

```kotlin
// The person corrected their age from 35 to 36.
val profile = Profile(heightCm = 172, age = 36, sex = Sex.MALE)

history = history.map { stored ->
    val record = SealedRecord(stored.recordBytes)
    when (val outcome = bodyfit.calculate(record, profile)) {
        is CalculationOutcome.Success -> stored.copy(result = outcome.result, rejectionReason = null)
        is CalculationOutcome.Rejected -> stored.copy(result = null, rejectionReason = outcome.error)
    }
}
```

`calculate()` runs on the calling thread and doesn't use Bluetooth, so you can call it without a scale
nearby.
