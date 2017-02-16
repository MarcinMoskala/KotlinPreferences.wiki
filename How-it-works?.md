Look at this example:

```kotlin
var SharedPreferences.canEatPie: Boolean by bindToPreferenceField(true)
```

This is extension property delegated to object returned from bindToPreferenceField extension function. Sound complicated? Let's look how it is compiled. Delegate after compilation looks close to that:

```kotlin
val canEatPie$delegate = bindToPreferenceField(true)
var SharedPreferences.canEatPie: Boolean
    get() = canEatPie$delegate.getValue(this, SharedPreferences::canEatPie)
    set(value) {
        canEatPie$delegate.setValue(this, SharedPreferences::canEatPie, value)
    }
```

Node that property defined by setter and getter function does not have any field. It is actually the same as:

```kotlin
val canEatPie$delegate = bindToPreferenceField(true)

fun SharedPreferences.getCanEatPie(): Boolean {
    return canEatPie$delegate.getValue(this, SharedPreferences::canEatPie)
}

fun SharedPreferences.getCanEatPie(value: Boolean) {
    canEatPie$delegate.setValue(this, SharedPreferences::canEatPie, value)
}
```

Also node that this are extension functions. Extension functions are compiled to function with receiver on first parameter:

```kotlin
val canEatPie$delegate = bindToPreferenceField(true)

fun getCanEatPie(receiver: SharedPreferences): Boolean {
    return canEatPie$delegate.getValue(receiver, SharedPreferences::canEatPie)
}

fun getCanEatPie(receiver: SharedPreferences, value: Boolean) {
    canEatPie$delegate.setValue(receiver, SharedPreferences::canEatPie, value)
}
```

Also look at the bindToPreferenceField function:

```kotlin
inline fun <reified T : Any> bindToPreferenceField(default: T?, key: String? = null) = PreferenceFieldBinder(T::class, default, key)
```

Node that it is inline function. It means that during compilation time each bindToPreferenceField function call will be replaced with function body. So the result of property delegation will be following:

```kotlin
val canEatPie$delegate = PreferenceFieldBinder(Boolean::class, true, null)

fun getCanEatPie(receiver: SharedPreferences): Boolean {
    return canEatPie$delegate.getValue(receiver, SharedPreferences::canEatPie)
}

fun getCanEatPie(receiver: SharedPreferences, value: Boolean) {
    canEatPie$delegate.setValue(receiver, SharedPreferences::canEatPie, value)
}
```

Also node that while in JVM everything needs to be located in classes, all top level functions and properties are packed into class. By default it's name is this file name + Kt. This example is located in Test.kt file, so it would be located in TestKt class (it can be changed by [@file:JvmName annotation](https://kotlinlang.org/docs/reference/java-to-kotlin-interop.html#package-level-functions)). 

Enough with theory, let's look at real code that is an output from compilation. This is Java code made form decompilation of JVM bytecode created as a result of Kotlin code compilation:

```java
public final class TestKt {
   // $FF: synthetic field
   private static final KProperty[] $$delegatedProperties = new KProperty[]{(KProperty)Reflection.mutableProperty1(new MutablePropertyReference1Impl(Reflection.getOrCreateKotlinPackage(TestKt.class, "kotlinpreferences-lib_debug"), "canEatPie", "getCanEatPie(Landroid/content/SharedPreferences;)Z"))};
   @NotNull
   private static final PreferenceFieldBinder canEatPie$delegate;

   static {
      Boolean default$iv = Boolean.valueOf(true);
      String key$iv = null;
      byte $i$f$bindToPreferenceField = 2;
      Object var3 = null;
      if(var3 != null) {
         throw new UnsupportedOperationException("Super calls with default arguments not supported in this target, function: bindToPreferenceField");
      } else {
         if(($i$f$bindToPreferenceField & 2) != 0) {
            key$iv = (String)null;
         }

         canEatPie$delegate = new PreferenceFieldBinder(Reflection.getOrCreateKotlinClass(Boolean.class), default$iv, key$iv);
      }
   }

   public static final boolean getCanEatPie(@NotNull SharedPreferences $receiver) {
      Intrinsics.checkParameterIsNotNull($receiver, "$receiver");
      return ((Boolean)canEatPie$delegate.getValue($receiver, $$delegatedProperties[0])).booleanValue();
   }

   public static final void setCanEatPie(@NotNull SharedPreferences $receiver, boolean <set-?>) {
      Intrinsics.checkParameterIsNotNull($receiver, "$receiver");
      canEatPie$delegate.setValue($receiver, $$delegatedProperties[0], Boolean.valueOf(<set-?>));
   }
}
```

After small clean-up it looks following:

```java
public final class TestKt {
   @NotNull
   private static final PreferenceFieldBinder canEatPie$delegate;

   static {
       canEatPie$delegate = new PreferenceFieldBinder(Reflection.getOrCreateKotlinClass(Boolean.class), default$iv, key$iv);
   }

   public static final boolean getCanEatPie(@NotNull SharedPreferences $receiver) {
       return canEatPie$delegate.getValue($receiver, canEatPie$delegate);
   }

   public static final void setCanEatPie(@NotNull SharedPreferences $receiver, boolean <set-?>) {
       canEatPie$delegate.setValue($receiver, canEatPie$delegate, Boolean.valueOf(<set-?>));
   }
}
```

So the practice supports the theory :D Node that this can be used from Java files. More info [here](https://github.com/MarcinMoskala/KotlinPreferences/wiki/Usage-from-Java).