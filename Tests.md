You can find many tests [this package](https://github.com/zeganstyl/thelema-engine/tree/master/thelema-core-tests/src/main/kotlin/org/ksdfv/thelema/test). You can use them as examples to see how some feature working.

Each test implements [Test interface](https://github.com/zeganstyl/thelema-engine/blob/master/thelema-core-tests/src/main/kotlin/org/ksdfv/thelema/test/Test.kt). It has method testMain() that exectues test.

All tests must be run immediately after creating the application and before starting the main loop. On platform it looks like:
```kotlin
val app = Lwjgl3App()

MeshTest().testMain()

app.startLoop()
```

[Tests class](https://github.com/zeganstyl/thelema-engine/blob/master/thelema-core-tests/src/main/kotlin/org/ksdfv/thelema/test/Tests.kt) contains tests, that must be included in redistributable testing application.