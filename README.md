ComputeMarchingCubes
====================

![marching_cube](https://github.com/user-attachments/assets/8c1fc067-5d47-4556-96af-b132f58d6397)

**ComputeMarchingCubes** is a Unity sample project that reconstructs
isosurfaces of scalar volume data using a compute shader and the [new mesh API]
graphics buffer direct access) with lot.

[new mesh API]:
  https://docs.google.com/document/d/1_YrJafo9_ZsFm4-8K2QlD0k3RgwZ_49tSA84paobfcY/edit#heading=h.cvw3aojqmyd2

It uses the classic [marching cubes] algorithm for isosurface reconstruction.
The implementation is based on Paul Bourke's article but partially modified for
GPU optimization.

[marching cubes]: https://en.wikipedia.org/wiki/Marching_cubes
[Paul Bourke's article]: http://paulbourke.net/geometry/polygonise/

System requirements
-------------------

- Unity 6
- Compute shader capable system

What's inside
-------------

This project contains two sample scenes:

- **VolumeData**: Visualizes a CT scan dataset from the
  [Stanford volume data archive].

[Stanford volume data archive]: https://graphics.stanford.edu/data/voldata/

Note that the configuration of the volume data is hardcoded in the sample
script/shader. You have to implement a data parser to support a specific volume
data format.
