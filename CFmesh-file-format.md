COOLFluiD has its own file format, named "CFmesh", for parallel I/O of mesh and solution. It is available in two versions: ASCII and binary. Here is a description of the ASCII format. 

The file works with keywords, all starting with a "!": 

`!COOLFLUID_VERSION 2013.9` (COOLFluiD version)

`!COOLFLUID_SVNVERSION 15166M` (SVN revision number)

`!CFMESH_FORMAT_VERSION 1.3` (CFmesh format version)

`!NB_DIM 2` (spatial dimension of the problem: can be 1,2 or 3)

`!NB_EQ 4` (number of equations, i.e. number of independent variables)

`!NB_NODES 1670 0` (number of mesh vertices and a "0" kept for backward compatibility)

`!NB_STATES 3178 0` (number of state vectors and a "0" kept for backward compatibility)

Note: in a mesh with isoparametric elements (e.g. P1-P1 FEM), `!NB_NODES` = `!NB_STATES`, otherwise (e.g. in cell-centered FVM), `!NB_NODES` is different from `!NB_STATES`.

`!NB_ELEM 3178` (number of elements, i.e. cells)

Note: in a mesh for cell-centered FVM `!NB_STATES` = `!NB_ELEM 3178`.

`!NB_ELEM_TYPES 1` (number of element types:  it is >1 for hybrid 2D and 3D meshes)

`!GEOM_POLYORDER 1` (order of the polynomials for the geometric representation)

`!SOL_POLYORDER 0` (order of the polynomials for the solution representation: =0 for cell-centered FVM)

`!ELEM_TYPES Triag` (list of the element type names: "Line", "Triag", "Quad", "Tetra", "Pyram", "Prism", "Hexa").  

`!NB_ELEM_PER_TYPE 3178` (list of numbers of elements per element type)

`!NB_NODES_PER_TYPE 3` (list of numbers of nodes per element type)

`!NB_STATES_PER_TYPE 1` (list of numbers of state vectors per element type)

`!LIST_ELEM` (list of element-node and element-state connectivities)                                       
`38 39 40 0`  (node IDs followed by state IDs in each line, 3 + 1 in this FVM example)                      
`0 158 159 1` (node IDs followed by state IDs in each line, 3 + 1 in this FVM example)  

`...`


