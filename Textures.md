All texture implements [ITexture](https://github.com/zeganstyl/thelema-engine/blob/master/thelema-core/src/main/kotlin/org/ksdfv/thelema/img/ITexture.kt) interface. With this interface you can easily access texture parameters, such as minFilter, magFilter, sWrap and etc.

Some parameters like minFilter, sWrap, anisotropicFilter require texture binding beforehand. So you have call bind() before set these parameters.
```kotlin
texture.bind()
texture.minFilter = GL_LINEAR
```

If you want to provide texture to a shader, you must set shader sampler uniform to some unit number and bind that texture to the same unit.
```kotlin
shader["tex"] = 1
texture.bind(1)
```

There is some classes and interfaces that allows you to load texture pixels from files or buffers to GPU.
For example Texture2D:
```kotlin
val texture = Texture2D()
texture.load(FS.internal("some/image/in/jar.png"))

val texture2 = Texture2D()
texture2.load(width = 16, height = 16, pixels = MEM.bytes(16*16*4))
```
