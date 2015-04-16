# Target Platform Options

* **-fileformat [ xatg | sdkmesh ]** Specifies the output file format (defaults to XATG). XATG is used by Xbox 360 samples, and SDKMESH is used by Windows samples.

* **-endian [ ppc | intel ]** Specifies data endianness for vertex buffer and index buffer data (defaults to little-endian). PPC (big-endian) is used by Xbox 360, and Intel (little-endian) is used by Windows PCs & Xbox One.

# Scene Options
* **-exporthiddenobjects[+|-]** Exports all objects in the scene that are marked as hidden (defaults true).

* **-exportframes[+|-]** Exports all frames in the transform frame hierarchy (defaults true).

* **-exportlights[+|-]** Exports all lights found in the scene, including point, spot, and directional lights (defaults true).

* **-lightrangescale [ 0.0 - 1000.0 ]** Multiply computed light ranges by this amount (defaults to 1.0).

* **-exportcameras[+|-]** Exports all cameras found in the scene (defaults true).

* **-exportbindpose[+|-]** Sets the transform frames to the bind pose before exporting, if a bind pose is found (defaults true).

# Meshes Options
* **-exportmeshes[+|-]** Exports all meshes found in the scene (defaults true).

* **-compressvertexdata[+|-]** Compresses vertex component data, including normals, binormals, tangents, and texture coordinates (defaults true). Positions, colors, bone weights, and bone indices are never compressed.

* **-computevertextangents[+|-]** Compute and export tangent and binormal vectors for each mesh vertex. Vertex tangent spaces are computed using the D3DXComputeTangentFrameEx API (defaults true).

* **-exportbinormals[+|-]** Exports binormal vectors for each mesh vertex (defaults true). If computevertextangents or exportnormals are FALSE, this option has no effect.  

* **-compressednormaltype [ float3 | dec3n | ubyte4n | short4n | float16_4 ]** Specifies the compressed vertex element type used for mesh vertex normals, binormals, and tangents (defaults to float16_4).  

* **-exportnormals[+|-]** Exports normal vectors for each mesh vertex (defaults true).

* **-force32bitindices[+|-]** Forces index buffers to always use 32-bit indices, even if the vertex 
count is less than 65,535 (defaults false). 

* **-maxuvsetcount [ 0 - 8 ]** Specifies the maximum number of UV sets to be exported with each mesh (defaults to 8). Specifying 0 for this parameter omits all texture coordinates from mesh vertex data.  

* **-exportboneweights[+|-]** Exports bone weights and bone indices for each mesh vertex, given that the input mesh contained skinning data (defaults true).  

* **-forceboneweights[+|-]** Always exports bone weights and bone indices for each mesh vertex (defaults false). If an input mesh does not contain skinning data, a default weighting of 100% bone 0 will be generated for each vertex.  

* **-fliptriangles[+|-]** Flips the triangle winding from that specified by the input mesh topology (defaults true). Useful for exporting a model created in LH/RH but is being rendered RH/LH.

* **-invertvtexcoord[+|-]** Inverts the V texture coordinates ( computes 1 - V ) in all texture coordinate data (defaults true). Useful for exporting a model created in LH/RH but is being rendered RH/LH.

* **-meshnamedecoration [name]** Appends the given string as a prefix to the name of each mesh.  

# UV Atlas Generation Options
* **-generateuvatlas [ -1 - 7 ]** Generates a UV atlas for each mesh, and stores the atlas in the specified texture coordinate index. If the specified texture coordinate set is not present in the input mesh, a new set is created. If this value is -1, this feature is disabled (defaults to disabled). The exporter uses the D3DXUVAtlasCreate API to generate the atlas data.  

* **-uvatlasstretch [ 0.0 - 1.0 ]** Specifies the maximum stretch factor when generating the UV atlas (defaults to 0.75).
  
* **-uvatlasgutter [ 0.0 - 10.0 ]** Specifies the gutter size in texels when generating the UV atlas (defaults  2.5).

* **-uvatlastexturesize [ 64 - 4096 ]** Specifies the square texture size when generating the UV atlas (defaults to 1024). This parameter is used with the gutter size to control atlas creation.  

