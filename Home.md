The **Samples Content Exporter** was shipped as a sample in the legacy DirectX SDK. It makes use of the [Autodesk FBX SDK](http://autodesk.com/fbx) to import an FBX file and then export the data as an SDKMESH. The SDKMESH format is a runtime geometry format supported by the [DirectX Tool Kit](http://go.microsoft.com/fwlink/?LinkId=248929) and [DXUT](http://go.microsoft.com/fwlink/?LinkId=320437), and is used in the Windows 8 Store app sample [Marble Maze](https://code.msdn.microsoft.com/windowsapps/DirectX-Marble-Maze-Game-e4806345/).

See [this blog post](http://blogs.msdn.com/b/chuckw/archive/2012/04/25/samples-content-exporter-update.aspx) and [DirectXMesh](http://go.microsoft.com/fwlink/?LinkID=324981).

**Disclaimer:** .SDKMESH has a long-time samples runtime geometry format for Microsoft since the retiring of the legacy .X file format. It has a number of limitations, and we don't recommend using it as a your production solution for meshes. It is, however, very useful for samples and itself serves as an example of such file containers. The documentation on the format can be found [here](https://directxmesh.codeplex.com/wikipage?title=SDKMesh).

# Overview

The exporter implements a broad set of features designed for game-related content export tasks, including the following:
* Parses FBX and other file formats supported by the Autodesk FBX SDK.
* Parses and exports full scene data, including transform frames (nodes), lights, and cameras.
* Exports rigid and skinned meshes, complete with subset information, several vertex compression options, multiple UV channels, and texture tangent space creation using D3DX9.
* Parses common material information (diffuse, normal map, and specular textures) extracted from all types of materials, regardless of their construction.
* Provides a sampling-based, adjustable precision animation track converter that stores linear keyframes with quaternions for orientation.
* Provides a texture map conversion and compression, including optional texture bundling for Xbox 360.
* Offers advanced content conversion and generation options, including UV atlas generation, poly mesh to Catmull-Clark subdivision surface translation, and more.

The exporter was originally designed as an internal support tool for samples development, but the decision was made to release the source code in hopes that title developers would find it useful.

# Options

* **-help, -?** Shows the exporter usage help and command line options.  

* **-outputpath path** Sets the output path for the exporter. If this option is not specified, the output path is the path of each input file. XATG files will appear in scenes\ and textures\ subdirectories of the output path.

* **-verbose** Shows more detailed output during export. Equivalent to -loglevel 4.

* **-xatg** Uses the XATG file format, equivalent to -fileformat xatg.  
* **-sdkmesh** Uses the SDKMESH file format, equivalent to -fileformat sdkmesh.  

* **-xbox360** Sets a group of options for an Xbox 360 target. This macro option is equivalent to the following options:
> -endian ppc
> -packmeshdata+
> -bundletextures+
> -useexistingbundle+
> -compressvertexdata+
> -compressednormaltype dec3n
> -fileformat xatg

* **-windowsd3d9** Sets a group of options for a Windows Direct3D 9 target. This macro option is equivalent to the following options:
> -endian intel
> -bundletextures-
> -useexistingbundle-
> -compressvertexdata-
> -compressednormaltype dec3n
> -fileformat sdkmesh

* **-windowsd3d10** Sets a group of options for a Windows Direct3D 10 target. This macro option is equivalent to the following options:
> -endian intel
> -bundletextures-
> -useexistingbundle-
> -compressvertexdata-
> -compressednormaltype float164
> -fileformat sdkmesh
 
* **-windowsd3d11** Sets a group of options for a Windows Direct3D 11 target. This macro option is equivalent to the following options:
> -endian intel
> -bundletextures-
> -useexistingbundle-
> -compressvertexdata-
> -compressednormaltype float164
> -fileformat sdkmesh

* **-collisionmesh** Sets a group of content filtering options to export collision meshes. Collision meshes consist of a 32-bit index buffer and vertex positions only. This macro option is equivalent to the following options:
> -exportanimations-
> -exportcameras-
> -exportlights-
> -exportmaterials-
> -compressvertexdata-
> -computevertextangents-
> -exportnormals-
> -exportbinormals-
> -exportboneweights-
> -force32bitindices+
> -maxuvsetcount 0
> -bundletextures-
> -useexistingbundle-
> -meshnamedecoration CollisionMesh

* **-animation** Sets a group of content filtering options to export animations. Only animation tracks are exported, and no meshes, frames, lights, cameras, or materials are exported. This macro option is equivalent to the following options:
> -exportanimations+
> -exportmeshes-
> -exportframes-
> -exportcameras-
> -exportlights-
> -exportmaterials-
> -compressvertexdata-
> -computevertextangents-
> -exportnormals-
> -exportbinormals-
> -exportboneweights-
> -force32bitindices-
> -maxuvsetcount 0
> -bundletextures-
> -useexistingbundle-
> -packmeshdata-
> -renameanimations+

* **-character** Sets a group of content filtering options to export characters. Only frames, meshes, and materials are exported, and no animations, cameras, or lights are exported. This macro option is equivalent to the following options:
> -exportanimations-
> -exportcameras-
> -exportlights-
> -exportmeshes+
> -exportframes+
> -exportmaterials+

* **-subd11** Sets a group of content filtering options to export content for the SubD11 sample. This macro option is equivalent to the following options:
> -windowsd3d11
> -compressvertexdata-
> -convertmeshtosubd+
> -exportbinormals-
> -forceboneweights+
> -maxuvsetcount 1
 
* **-subdxbox** Sets a group of content filtering options to export content for the Xbox 360 SubD sample. This macro option is equivalent to the following options:
> -xbox360
> -compressvertexdata+
> -convertmeshtosubd+
> -exportbinormals-
> -forceboneweights+
> -maxuvsetcount 1

* **-savesettings filename** Saves the current settings to the specified file. In order to capture all settings, ensure that this option is used last on the command line.  

* **-loadsettings filename** Loads settings from the specified file. Subsequent settings commands override those loaded from the file.  

* **-filelist filename** Loads a list of input content file names from the specified file.  

* **-loglevel [1-10]** Shows progress messages during the export operation. Higher numbers show more messages (defaults to 1).

