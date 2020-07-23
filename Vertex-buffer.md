The most common buffer for vertices is Vertex Buffer Object (VBO). Thelema has [class](https://github.com/zeganstyl/thelema-engine/blob/master/thelema-core/src/main/kotlin/org/ksdfv/thelema/mesh/VertexBufferObject.kt) for VBO

VBO implements interface [IVertexBuffer](https://github.com/zeganstyl/thelema-engine/blob/master/thelema-core/src/main/kotlin/org/ksdfv/thelema/mesh/IVertexBuffer.kt). All objects must access vertex buffer through this interface.

Creation of this object requires byte buffer through IByteData and vertex attributes through IVertexInputs.

Initialization of this buffer may be delayed if `initGpuObjects` is false, so OpenGL calls will not be executed.
If buffer constucted with initGpuObjects = false, user must execute medthod `initGpuObjects()` before this buffer can be rendered.

If user changes buffer bytes, `loadBufferToGpu()` must be executed to apply this changes. Also user can set `isBufferNeedReload = true`, and buffer will be reloaded on next bind.

If user wants unbind buffer, then `GL.arrayBuffer = 0` must be executed.

In most cases, vertex buffer used only in mesh.

#### Instancing

This buffer may be used as instancing buffer.
You can read about instancing on [learnopengl.com](https://learnopengl.com/Advanced-OpenGL/Instancing).
Every vertex of this buffer will contain instance data, and vertex attributes will describe data of each instance.
User must set `instancesToRender`, to define how many instances must be rendered with this buffer.