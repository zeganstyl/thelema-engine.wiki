There are several classes of vectors: [Vec2](https://github.com/zeganstyl/thelema-engine/blob/master/thelema-core/src/main/kotlin/org/ksdfv/thelema/math/Vec2.kt), [Vec3](https://github.com/zeganstyl/thelema-engine/blob/master/thelema-core/src/main/kotlin/org/ksdfv/thelema/math/Vec3.kt), [Vec4](https://github.com/zeganstyl/thelema-engine/blob/master/thelema-core/src/main/kotlin/org/ksdfv/thelema/math/Vec4.kt) and [VecN](https://github.com/zeganstyl/thelema-engine/blob/master/thelema-core/src/main/kotlin/org/ksdfv/thelema/math/VecN.kt) with corresponding interfaces.

Vectors are working only with float numbers

Vec4 can be as quaternion and as color.

VecN - vector with a given dimension number.

All vectors implements common interface [IVec](https://github.com/zeganstyl/thelema-engine/blob/master/thelema-core/src/main/kotlin/org/ksdfv/thelema/math/IVec.kt)

Most of vector functions can be chained.

```kotlin
val vec = Vec3()
vec.add(1f, 0f, 0f).scl(5f).nor()
println(vec)
```