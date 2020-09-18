With actions you can create sequencies that will be running on updating. Sometimes it is convenient to create sequences within sequences and change them at application runtime. Some actions gives you abilty to animate variables, such as floats. Also actions is convenient to use with DSL.

Actions are executing on `update()` call, so if you have sequence of two actions and you updating sequence once per main loop iteration, next action will be called only on next iteration of main loop, when previous action was completed.

```kotlin
var interpFloat = 0f

val act = ActionSequence {
	runDelay(2f) {
		println("hello")
	}
	run {
		println("world")
	}
	sequence {
		run {
			println("interpolation start")
		}
		lerpFloat(speed = 1f, target = 1f, { interpFloat }) { interpFloat = it }
		run {
			println("interpolation end")
		}
	}
}

// in main loop
act.update(APP.deltaTime)
println(interpFloat)
```

You can see available actions in [action package](https://github.com/zeganstyl/thelema-engine/tree/master/thelema-core/src/main/kotlin/org/ksdfv/thelema/action).