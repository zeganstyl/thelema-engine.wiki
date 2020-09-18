Thelema have singleton object [JSON](https://github.com/zeganstyl/thelema-engine/blob/master/thelema-core/src/main/kotlin/org/ksdfv/thelema/json/JSON.kt), that may be used to parse strings and stringify objects to json.

You can create json object by `JSON.printObject` and use DSL. For example let's write object to string:
```kotlin
val jsonString = JSON.printObject {
	set("someNumber", 123)
	set("someNestedObject") {
		setArray("someArray") {
			add("someString")
		}
	}
}
```
Read object with DSL:
```kotlin
JSON.parseObject(jsonString) {
	val someNumber = int("someNumber")
	obj("someNestedObject") {
		array("someArray") {
			strings {
				println(it)
			}
		}
	}
}
```

To make some of your class serializable/deserializable you can implement [IJsonObjectIO](https://github.com/zeganstyl/thelema-engine/blob/master/thelema-core/src/main/kotlin/org/ksdfv/thelema/json/IJsonObjectIO.kt) or [IJsonArrayIO](https://github.com/zeganstyl/thelema-engine/blob/master/thelema-core/src/main/kotlin/org/ksdfv/thelema/json/IJsonArrayIO.kt).
If class implements one of those interfaces, you can set instances of this class: `set("someObject", objInstance)`

For example IJsonObjectIO requires to implement read() and write() methods:
```kotlin
override fun read(json: IJsonObjectIO) {
	someProperty = json.int("someValue")
}

override fun write(json: IJsonObjectIO) {
	json["someValue"] = someProperty
}
```

If you want to create your own JSON backend, then, you have to implement interface [IJSON](https://github.com/zeganstyl/thelema-engine/blob/master/thelema-core/src/main/kotlin/org/ksdfv/thelema/json/IJSON.kt). See [jvm.json package](https://github.com/zeganstyl/thelema-engine/tree/master/thelema-jvm/src/main/kotlin/org/ksdfv/thelema/jvm/json) as example of implementation.

[See test](https://github.com/zeganstyl/thelema-engine/blob/master/thelema-core-tests/src/main/kotlin/org/ksdfv/thelema/test/json/JsonTest.kt)