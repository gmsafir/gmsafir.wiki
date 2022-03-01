# Installing GmSAFIR  


GmSAFIR is an open-source software, developed in Python, running on a single core in a single thread, and consisting of only one script: gmsafir.py. It is based on the [development API](https://gmsh.info/doc/texinfo/gmsh.html#Gmsh-API) of the [GMSH software](https://gmsh.info/). It allows creation of input files for the [SAFIR software](https://www.uee.uliege.be/cms/c_6331644/en/safir).

Apart from classical packages already found in any Python configuration, it requires additional packages:
* numpy
* fortranformat
* gmsh-dev, found in [this repository](https://gmsh.info/python-packages) (important: GmSAFIR does not require the executable gmsh, only the library gmsh-dev)

The recommended way to install these packages is via pip, in one of these 2 modes:
* `pip install [package]`
* `python -m pip install [package]`  

Note: for package gmsh-dev, additional options are needed:
`pip install -i https://gmsh.info/python-packages --force-reinstall --no-cache-dir gmsh-dev`

If an error occur in these 2 modes, it is most probably due to a problem of setting up environment variables, or different conflicting versions of Python on the machine. In this case, installing first [Anaconda](https://www.anaconda.com/products/individual) helps to get rid off this kind of problems.

[ Here a link to the detailed Install Guide ]

# Using GmSAFIR  


GmSAFIR manipulates GMSH and its GUI through the GMSH-API, so that a user can:
* build or import its geometry via GMSH GUI;
* attribute thermo-mechanical properties for SAFIR use (via clickable geometry elements in the GUI);
* mesh the geometry into Finite Elements (F.E.) ;
* create the SAFIR input file.

[ Here a link to the detailed User Manual ]  
[Some tutorials](https://www.youtube.com/channel/UC0E-fNxuxk0pQORHy89Lw6g/videos) can be visualized to illustrate the details below.

## Geometry  
The geometry is stored in a file that is either in a [native format](https://gmsh.info/doc/texinfo/gmsh.html#t1) (**.geo** file = text-formatted file written in GMSH-language) or in a format that can be read through the [Open-CASCADE geomery kernel](https://gmsh.info/doc/texinfo/gmsh.html#t16).  
When the user builds its geometry in the GUI, all instructions are simultaneously written down in the **.geo** file in native format, so that one can later reopen this geometry.  
The user can at any moment change the content of the **.geo** file in a file editor, and then click in the GUI on "Modules/Geometry/Reload Script" to refresh the GUI with the changes from the file.  
For GMSH-language, please refer to the [GMSH reference documentation](https://gmsh.info/doc/texinfo/gmsh.html)  
## Thermo-mechanical properties for SAFIR
The set of thermo-mechanical properties is stored in a file in GmSAFIR format (**.g4s** file = text-formatted file written in GmSAFIR-language).  
When the user attributes properties to the geomtry in the GUI, all instructions are simultaneously written down in the **.g4s** file, so that one can later reopen these properties.  
The user can at any moment change the content of the **.g4s** file in a file editor, and then click in the GUI on "Modules/Solver/SAFIR/VIEW/Reload Properties" to refresh the GUI with the changes from the file.  
Important: The user, when making changes in a file editor, needs to care about the coherence between his geometry in the **.geo** file and his thermo-mechanical properties in the **.g4s** file.  
For GmSAFIR-language, please have a [look here].

## Meshing
The meshing is performed according to [GMSH functions](https://gmsh.info/doc/texinfo/gmsh.html#Mesh-module)  

## Create SAFIR input file
Clicking the button "Create .IN file" will format all F.E.s and their thermo-mechanical properties into a SAFIR understandable **.IN** format.
