# Target Platform Options

* **-fileformat [ xatg | sdkmesh ]** Specifies the output file format. XATG is used by Xbox 360 samples, and SDKMESH is used by Windows samples.  
* **-endian [ ppc | intel ]** Specifies data endianness for vertex buffer and index buffer data. PPC (big-endian) is used by Xbox 360, and Intel (little-endian) is used by Windows PCs & Xbox One.

# Scene Options
* **-exporthiddenobjects[+|-]** Exports all objects in the scene that are marked as hidden (defaults true).

* **-exportframes[+|-]** Exports all frames in the transform frame hierarchy (defaults true).

* **-exportlights[+|-]** Exports all lights found in the scene, including point, spot, and directional lights (defaults true).

* **-lightrangescale [ 0.0 - 1000.0 ]** Multiply computed light ranges by this amount (defaults to 1.0).

* **-exportcameras[+|-]** Exports all cameras found in the scene (defaults true).

* **-exportbindpose[+|-]** Sets the transform frames to the bind pose before exporting, if a bind pose is found ( defaults true).

