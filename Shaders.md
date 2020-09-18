Any object that implements [IShader](https://github.com/zeganstyl/thelema-engine/blob/master/thelema-core/src/main/kotlin/org/ksdfv/thelema/shader/IShader.kt) can be used as shader.

Simple creating:

Vertex code:
```glsl
attribute vec3 POSITION;
attribute vec2 UV;

varying vec2 uv;

uniform mat4 viewProj;

void main() {
	uv = UV;
	gl_Position = viewProj * vec4(POSITION, 1.0);
}
```

Fragment code:
```glsl
varying vec2 uv;

void main() {
	gl_FragColor = vec4(uv, 0.0, 1.0);
}
```

```kotlin
val vertexCode = """
put here vertex code...
"""

val fragmentCode = """
put here fragment code...
"""

val shader = Shader(vertexCode, fragmentCode)
```

Here we using attributes with names `POSITION` and `UV`.
If you want to know which attribute names may be used, you must check vertex inputs of your mesh.
```kotlin
mesh.vertices?.vertexInputs.forEach { println(it.name) }
```

Thelema uses by default shader version 110. If you want, you can specify version: `shader.version = 330`.

Note, if you will using version 330, better to replace `attribute` with `in` and replace `varying` with `in` or `out`.

Setting uniforms:
```kotlin
shader["viewProj"] = ActiveCamera.viewProjectionMatrix
```

In [post package](https://github.com/zeganstyl/thelema-engine/tree/master/thelema-core/src/main/kotlin/org/ksdfv/thelema/shader/post) you can find postprocessing shaders.