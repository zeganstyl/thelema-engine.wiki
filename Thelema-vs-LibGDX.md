Main goal of Thelema creation was to fix some LibGDX's limitations and add many features.

Thelema continues to support the LibGDX's idea of creating interfaces in the core module for the modules-backends, but it is also developing it to a greater extent. So now, there is more interfaces for different classes.

What was changed?

- LibGDX can support only short-type indices for meshes. In Thelema you can choose any index type supported by OpenGL, including integer.
- Refusal to use reflections in Thelema. Reflections are not supported in some languages like C ++ and tools like TeaVM, so it’s best not to get used to them.
- Native code in core module (matrices multiplication, pixmaps) was replaced with kotlin/java implementations.
- Thelema no longer has global objects such as Gdx.graphics or Gdx.gl20. They have been replaced by other global objects: APP, GL, FS and etc.
- Creation of byte buffers and images has been moved to the interfaces for implementation on the module-backend side.
- Frame buffers and textures are now more flexible objects, their formats specified by integers rather than enums.

Changes that have been made, but not comitted to repository yet:
- GWT was replaced with [TeaVM](https://github.com/konsoletyper/teavm).
- Bullet Physics was replaced with [ODE4J](https://github.com/tzaeschke/ode4j).
- Added support for loading glTF and PBR-rendering. This feature was exists for LibGDX but only in [separate project](https://github.com/mgsx-dev/gdx-gltf)
- There is no default shader, like in LibGDX. It was replaced with GLSL nodes.