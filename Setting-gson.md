Example of setting different gson as an object deserializer:

```kotlin
preferencesGson = GsonBuilder()
        .registerTypeAdapter(DateTime::class.java, DateTimeConverter(formatApiDateTimePattern))
        .registerTypeAdapter(LocalDate::class.java, LocalDateConverter(oldFormatDayPattern))
        .create()
```