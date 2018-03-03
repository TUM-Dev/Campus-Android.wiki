## Introduction

Robolectric framework replaces Android SDK so that tests that use Android internals can run on JVM. This allows to run tests quickly and without exhausting lots of resources (Friendlier for Continuous Integration server).

In essence Android internals are replaced by Robolectric shadows which are the core of the framework.

[Robolectric documentation](http://robolectric.org) itself is quite short but sufficient for initial view.

## Writing tests

Each Robolectric class starts with runner annotation:
```java
@RunWith(RobolectricTestRunner.class)
```


Robolectric wraps up activities in [its lifecycle](http://robolectric.org/activity-lifecycle) so that they can be test.
```java
    MyActivity activity = Robolectric.setupActivity(MyActivity.class);
```

## Powermock?

No. Closest approach would be: 
1. [Create a shadow class](http://robolectric.org/extending)
```java
@Implements(Bitmap.class)
public class MyShadowBitmap {
  public static String SOME_STATIC_VARIABLE = "default value";
  ...
  public void someMethod(...) {
    return SOME_STATIC_VARIABLE;
  }
}
```
> For Android classes, please view related Shadow class that needs to be extended.

2. Include in used shadows in test class
```java
@Config(constants = BuildConfig.class, shadows = {MyShadowBitmap.class})
```
3. Change static values in a test case.
```java
MyShadowBitmap.SOME_STATIC_VARIABLE = "abc123";
```

## My tests fail because of *something* *something* database cursor.. *?*

Database objects cannot persist in-between tests, the database needs to be closed, else the above *cryptic* error shows up.
