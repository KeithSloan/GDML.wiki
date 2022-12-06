# Gmsh - Min Tessellate

This uses a facility in Gmsh to Tessellate Objects to an STL Mesh type Mesh which it then performs a Recombine operation
to reduce the complexity of a Mesh. The Gmsh options are the same as for a straight Gmsh operation.

The following images show as examples a recombination of a Cube, Cylinder and more complex Object.

A cube results in six quads rather than twelve triangular Facets

![Image 05-12-2022 at 17 09](https://user-images.githubusercontent.com/2291247/205699437-64355907-ac40-4980-9973-9b44dbce2898.jpg)

Example of a Cylinder

![Image 24-11-2022 at 17 30](https://user-images.githubusercontent.com/2291247/205699593-1ab216a2-670b-4363-abcb-11de5c706282.jpg)

A more complex object

![Image 24-11-2022 at 18 03](https://user-images.githubusercontent.com/2291247/205700015-c89a517f-cbc0-4082-b2ef-c4d3a746d73f.jpg)

The end result is simpler than an all triangular facets Tessellation.

