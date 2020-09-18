Some platforms may not work correctly with println() (for example TeaVM), so Thelema provides [LOG object](https://github.com/zeganstyl/thelema-engine/blob/master/thelema-core/src/main/kotlin/org/ksdfv/thelema/utils/LOG.kt) for printing to console.

```kotlin
LOG.info("message to stdout")
LOG.error("message to stderr")
```

You can create your own implementation and replace `LOG.proxy`. You can make your log implementation printing not to console, but to file.