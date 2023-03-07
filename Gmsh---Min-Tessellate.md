# Gmsh - Min Tessellate

This uses a facility in Gmsh to Tessellate Objects to an STL Mesh type Mesh which it then performs a Recombine operation
to reduce the complexity of a Mesh. The Gmsh options are the same as for a straight Gmsh operation.

The following images show as examples a recombination of a Cube, Cylinder and more complex Object.

A cube results in six quads rather than twelve triangular Facets

![Image 05-12-2022 at 17 09](https://user-images.githubusercontent.com/2291247/205699437-64355907-ac40-4980-9973-9b44dbce2898.jpg)

Example of a Cylinder

![Image 24-11-2022 at 17 30](https://user-images.githubusercontent.com/2291247/205699593-1ab216a2-670b-4363-abcb-11de5c706282.jpg)

A Couple of more complex objects

[TestShield2.FCStd.zip](https://github.com/KeithSloan/GDML/files/10910457/TestShield2.FCStd.zip)

Note: File zipped for Wiki ( FreeCAD files are already zipped)

FreeCAD Image
![Image 24-11-2022 at 18 03](https://user-images.githubusercontent.com/2291247/205700015-c89a517f-cbc0-4082-b2ef-c4d3a746d73f.jpg)

Geant4 Image
![Image 07-03-2023 at 14 28](https://user-images.githubusercontent.com/2291247/223453507-cac4d1da-030d-4a79-b08c-05d23a70a0c5.jpg)

The end result is simpler than an all triangular facets Tessellation.

[TestShield3.FCStd.zip](https://github.com/KeithSloan/GDML/files/10910482/TestShield3.FCStd.zip)
Note: File zipped for Wiki ( FreeCAD files are already zipped)

FreeCAD Image
![Image 07-03-2023 at 14 32](https://user-images.githubusercontent.com/2291247/223454163-2a6ed053-799d-409a-a9f0-63a34ec32cfe.jpg)

Geant4 Image
![Image 07-03-2023 at 14 27](https://user-images.githubusercontent.com/2291247/223454260-460b3420-5bba-425f-bcde-1f6e1f9d78fc.jpg)




