## Scan Facility : Dealing with large GDML files

For very large GDML files (such as CERN's Alice.gdml), loading the full geometry at once would take many minutes. The **Scan facility** provides a faster alternative: it loads only the top-level volume names, and individual volumes can then be expanded on demand. This allows you to inspect and work with the parts of the geometry you need without waiting for the entire file to load.

The following is an attempt to illustrate the **modus operandi** of using the Scan Facility.

With the GDML workbench installed opening a GDML file will cause the following the following
<br> dialog prompt
<br>
<p align="left">
  <img src="https://github.com/KeithSloan/GDML/wiki/wiki_images/Import_Dialog.png" width="650" height="500">
</p>

Opening a large file such as **Alice.gdml**  which is supplied in the **SampleFiles / CERN** directory
<br> and then clicking on **Scan Vol** will cause a scan of the high level GDML Volumes in the file. 

<br>

<p align="left">
  <img src="https://github.com/KeithSloan/GDML/wiki/wiki_images/Scan_1.png" width="650" height="500">
</p>

Expanding the **ALIC** Part

<p align="left">
  <img src="https://github.com/KeithSloan/GDML/wiki/wiki_images/Scan_2.png" width="650" height="500">
</p>

Selecting an unexpanded volume as indicated by the name starting with **NOT_Expanded**
<br> and using the **Expand Volume** function, **'Capital E'** icon will expand the selected Volume.

The Following two screen captures show the result of performing expansion of the
<br> Volume L3MO_ in the Alice.gdml file 
<p align="left">
  <img src="https://github.com/KeithSloan/GDML/wiki/wiki_images/L3MO_.png" width="650" height="500">
</p>
<p align="left">
  <img src="https://github.com/KeithSloan/GDML/wiki/wiki_images/L3MO_2.png" width="650" height="500">
</p>