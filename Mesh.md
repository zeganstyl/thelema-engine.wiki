Mesh is a minimal object, that can be rendered. It implements [IMesh](https://github.com/zeganstyl/thelema-engine/blob/master/thelema-core/src/main/kotlin/org/ksdfv/thelema/mesh/IMesh.kt) interface.

With vertex buffer, mesh can be rendered through shader.

Index buffer, instance buffer and material are optional objects.
But, for optimal memory usage by vertex buffer, index buffer must be set.

material is not used directly by the mesh, but it is useful to link material to the mesh for external objects,
so they can know how to render this mesh. Materials also provides shaders.

See [mesh cube test](https://github.com/zeganstyl/thelema-engine/blob/master/thelema-core-tests/src/main/kotlin/org/ksdfv/thelema/test/mesh/MeshCubeTest.kt) to learn how to create meshes.

See [instancing test](https://github.com/zeganstyl/thelema-engine/blob/master/thelema-core-tests/src/main/kotlin/org/ksdfv/thelema/test/mesh/InstancingTest.kt) to learn how to create instanced meshes.