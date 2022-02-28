### Installing GmSAFIR  

***
GmSAFIR is an open-source software, developed in Python, running on a single core in a single thread, and consisting of only one script: gmsafir.py.  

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

***
### Using GmSAFIR  

***
