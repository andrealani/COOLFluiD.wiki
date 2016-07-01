COOLFluiD allows for starting a simulation from TECPLOT files. To this end, two TECPLOT files, both in **unstructured point-based format**, are normally required:
* **.plt** file having the mesh and solution for the full domain (for the moment, only one ZONE is supported)
* **.surf.plt** file having the mesh and solution corresponding to the boundary nodes, divided in multiple zones.

Here is an example of possible settings:

`Simulator.SubSystem.CFmeshFileReader.convertFrom = Tecplot2CFmesh`
`Simulator.SubSystem.CFmeshFileReader.Tecplot2CFmesh.Discontinuous = true`
`Simulator.SubSystem.CFmeshFileReader.Tecplot2CFmesh.SolutionOrder = P0`
Simulator.SubSystem.CFmeshFileReader.Tecplot2CFmesh.HasBlockFormat = false
Simulator.SubSystem.CFmeshFileReader.Tecplot2CFmesh.SurfaceTRS = SlipWall SuperInlet SuperOutlet
Simulator.SubSystem.CFmeshFileReader.Tecplot2CFmesh.ReadVariables = "rho" "u" "v" "w" "Bx" "By" "Bz" "p" "phi"
Simulator.SubSystem.CFmeshFileReader.Tecplot2CFmesh.NbElementTypes = 1
Simulator.SubSystem.CFmeshFileReader.Tecplot2CFmesh.SkipSolution = false
Simulator.SubSystem.CFmeshFileReader.Tecplot2CFmesh.Precision = 9
Simulator.SubSystem.CFmeshFileReader.Tecplot2CFmesh.HasAllSurfFile = true

Simulator.SubSystem.CellCenterFVM.Restart = true