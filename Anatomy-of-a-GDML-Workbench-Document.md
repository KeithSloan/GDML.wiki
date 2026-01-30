# Anatomy of a FreeCAD GDML Document

<span style="color:#000000">When the GDML Workbench is selected and File→New is executed\, a  document is created with a set of default Materials\, and with an empty root Part \(worldVol\) which has a box </span>  <span style="color:#000000">\(GDMLBox\_WorldBox\) as the containment solid\.</span>

<img width="1223" height="882" alt="Anatomy_of_a_GDML_WB_document_0" src="https://github.com/user-attachments/assets/b477bdb4-e50f-4be6-a4a3-47d01d506e20" />


<span style="color:#000000">The user can then add other Parts to worldVOL; these will usually contain other solids and/or other Parts\.</span>

<span style="color:#000000">In the adjacent figure two Parts are contained in the worldVOL solid\, shieldAssembly and LV\_Box\. </span>

# GDML Containers: “Logical Volumes”


<img width="1213" height="870" alt="Anatomy_of_a_GDML_WB_document_1" src="https://github.com/user-attachments/assets/082e2474-ae68-4e5c-9e2d-aef3d4281875" />
![](https://github.com/KeithSloan/GDML/blob/Main/wiki_images/Anatomy_of_a_GDML_WB_document_1.png)

<span style="color:#000000">There are two types of containment Parts: one that has a containing solid\, as shown in the figure\. The container Part LV\_Box has a containing solid GDMLBox\_Box\. Inside that are two Parts\, each with its own solid\.</span>

<span style="color:#000000">In Geant4 parlance\, this type of container is \(and exported to gdml as\) a Logical Volume\. A logical volume has a solid and a material \(among other properties\)\. More on assigning materials in later slides\.</span>

<span style="color:#000000">GDML Containers: “Assemblies”</span>

![](img/Anatomy_of_a_GDML_WB_document_2.png)

<span style="color:#000000">The other type of Part container is an assembly: an assembly does NOT have a solid that contains other solids\. Rather it has </span>  <span style="color:#000000"> _two or more_ </span>  <span style="color:#000000"> solids\, or Parts\, under it\. Note that this construct is </span>  <span style="color:#000000"> _not _ </span>  <span style="color:#000000">a FreeCAD property of Part\, but simply a matter of how objects are included under the Part</span>

<span style="color:#000000">In Geant4 parlance\, this type of container is an Assembly \(and exported as such to gdml\)\. The material property is associated with each solid individually\. Note that on export the GDML exporter creates a logical Volume for each of the solids included in the assembly\.</span>

<span style="color:#000000">Objects outside the root container</span>

![](img/Anatomy_of_a_GDML_WB_document_3.png)

<span style="color:#000000">One can have objects that are </span>  <span style="color:#000000"> _not _ </span>  <span style="color:#000000">contained in the root container \(worldVOL\) Part\. These will </span>  <span style="color:#000000"> _not _ </span>  <span style="color:#000000">be exported to gdml \(or to the OpenMC xml files\)\. Note the exporters require the root item to be selected before Export As\.\. is executed\.</span>

<span style="color:#000000">The document can contain many such items: spreadsheets\, Tech Drawings\, etc\.\.\.</span>

<span style="color:#000000">Object placement</span>

![](img/Anatomy_of_a_GDML_WB_document_4.png)

<span style="color:#000000">The tree structure of a GDML/FreeCAD document allows all objects inside a containing Part to be placed \(moved/rotated\) together by editing the Placement attribute of the containing Part\.</span>

<span style="color:#000000">In the figure on the right the LV\_Box Part container is placed at x=\-1\.5 mm\, z=\-24\.1 mm </span>  <span style="color:#000000"> _relative_ </span>  <span style="color:#000000"> to its containing Part \(the worldVOL\, in this case\)\. Every item inside the LV\_Box is translated with it\.</span>

<span style="color:#000000">Note that even though we loosely used the phrase “containing solid” \(for the GDMLBox\_Box solid\)\, moving/rotating that solid </span>  <span style="color:#000000"> _does not _ </span>  <span style="color:#000000">move/translate items inside it\. The placement of the contained parts are affected by that of the LV\_Box Part\, not the GDMLBox\_Box solid\.</span>

<span style="color:#000000">Object placement</span>

<span style="color:#000000">Solids contained under a Part can be individually placed by editing their Placement attribute\. This placement is relative to the containing Part’s placement\. So in the figure on the right\, Cube is displaced by 5 mm in the z\-direction relative to the placement of the shieldAssembly Part\. The latter’s placement is relative to the worldVOL Part\.</span>

![](img/Anatomy_of_a_GDML_WB_document_5.png)

<span style="color:#000000">Material Property</span>

<span style="color:#000000">Solids created from GDML solids icons get a default material assigned to them\. The material is shown in the Data properties panel\. You can change the material using the drop down list when you click on the material property\. But the more convenient way to use the Set Material button as shown on the next page\.</span>

![](img/Anatomy_of_a_GDML_WB_document_6.png)

<span style="color:#000000">Set Material Button</span>

![](img/Anatomy_of_a_GDML_WB_document_7.png)

<span style="color:#000000">Clicking on the Set Material Button pops out a form from which the material can be selected\. The materials are arranged in groups; the group can be selected from a drop down menu\. The material name can also be searched for in the edit line panel\. If one starts typing the name\, a list of names that start with the letters so far typed will appear\. For the time being\, the form only looks for names with the same starting letters typed\. Be aware that Geant4 materials start with G4\_\.</span>

<span style="color:#000000">None Geant4 Solids</span>

![](img/Anatomy_of_a_GDML_WB_document_8.png)

<span style="color:#000000">One can also add Solids that are not standard Geant4 Solids\. Most of these will be exported to their Geant4 equivalent\, or tessellated into a Geant4 Tessellation\. The figure on the right shows a cone that was created in the Part Workbench\. In order for the solid to be exported it has to be dragged under some other Part that is under the WorldVOL tree\. Such solids will not have a material property to begin with\. For those one must use the Set Materials button to assign a material property\.</span>

<span style="color:#000000">Other pages on the Wiki pages describe the variety of ways in which solids can be added\. These include extrusions\, revolves\, arrays of various types\, Sweeps\, Lofts\, and many other solids that can be created under the different Workbenches \(Gears\, Fasteners\, Polyhedra\.\.\.\)</span>

<span style="color:#000000">Creating New Materials</span>

<span style="color:#000000">Create Material Button</span>

![](img/Anatomy_of_a_GDML_WB_document_9.png)

<span style="color:#000000">Once can create new materials by clicking the Create Material Button\. The Material can be a chemical formula \(H2O\)\, a mixture of already created materials \(0\.5 G4\_DNA\_A \+ 0\.5 G4\_DNA\_B\)\, an element as a mixture of Isotopes \(0\.20 235U \+ 0\.80 238U\)\, to\, say\, created enriched Uranium \(note that the mass number comes first\)\.</span>



