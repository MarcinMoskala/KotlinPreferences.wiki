Library was not designed to be used from Java, but in fact everything in Kotlin is prepared for that. [Here](https://github.com/MarcinMoskala/KotlinPreferences/wiki/How-it-works%3F) is description how this library works, and it is also answer why it's usage in Java looks this way. Supposting that all properties definitions are located in Preferences.kt file that looks this way:

```kotlin
var SharedPreferences.pieBaked: Int by bindToPreferenceField(0)
var SharedPreferences.allPieInTheWorld: Long by bindToPreferenceField(0)
```

Then it can be used in Java file this way:

```java
PreferencesKt.getPieBaked(sharedPreferences)
PreferencesKt.setPieBaked(sharedPreference, 10);
PreferencesKt.getAllPieInTheWorld(sharedPreferences)
PreferencesKt.setAllPieInTheWorld(sharedPreference, 10L);
```

Full explanation is located [here](https://github.com/MarcinMoskala/KotlinPreferences/wiki/How-it-works%3F).