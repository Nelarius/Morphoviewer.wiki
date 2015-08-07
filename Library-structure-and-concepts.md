## Library structure

Everything is defined within a module name. Most of the public interface is defined in `morphoviewer.js`. Everything defined in the other files is available for use in `morphoviewer.js` within the `module` namespace.

`morphoviewer.js`:
***
The file contains logic for changing shaders, camera orientation, and sending data to the GPU. It stores a bunch of variables within the `morphoviewer` namespace (not visible outside of the namespace). Some of the most important ones are 
* `meshCache` This variable stores an object containing all the wrapped and unwrapped (see below) vertex, normal, index and surface data. The data is sent to the GPU when a 3d model is loaded, but most of the surface calculation functions are carried out on the CPU. Hence it is necessary to store all of the data in a variable.

`mesh_tools.js`
*** 
Contains all the code for manipulating mesh data, and calculating surface properties.

Functions sometimes take *wrapped* vertex arrays, or *unwrapped* vertex arrays. Wrapped vertices are always unique, and they're are contained in an array of triplets of `Number`s. This is what is contained in most 3d file formats, include PLY, OBJ, and point clouds.

Unwrapped vertex arrays are simply a flat array of `Number`s. They're obtained by pushing each vertex component in order, based on the order of keys in the index array.

The index array is an array of triplets (triangles), where each triplet element contains an integral key into the unwrapped vertex array. This is how triangle data is stored in most 3d file formats.

`file_io.js`
***
3d file format import logic is contained here.

`graphics.js`
***
Wrapper classes and data for WebGL are contained here. This file defines the following classes: `Program`, `Mesh`, `Camera`. Also contained are a bunch of functions for handling shader program uniform variables, and the shaders themselves.

`trackball.js`

***

Defines functions for generating the trackball geometry, and sending it to the GPU.
