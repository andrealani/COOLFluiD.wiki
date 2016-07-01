COOLFluiD allows for starting a simulation from TECPLOT files. To this end, two TECPLOT files, both in **unstructured point-based format**, are normally required:
* **.plt** file having the mesh and solution for the full domain (for the moment, only one ZONE is supported)
* **.surf.plt** file having the mesh and solution corresponding to the boundary nodes, divided in multiple zones.

The following example illustrates the related user-defined settings:

`# the given mesh/solution will be converted and then read as CFmesh file`

`Simulator.SubSystem.MeshCreator = CFmeshFileReader`

`# a file named "input.CFmesh" will be read`

`Simulator.SubSystem.CFmeshFileReader.Data.FileName = input.CFmesh`

`# a given "input.plt" will be converted to "input.CFmesh"`

`Simulator.SubSystem.CFmeshFileReader.convertFrom = Tecplot2CFmesh`

`# the following two options define the conversion to a Finite Volume CFmesh format`
`Simulator.SubSystem.CFmeshFileReader.Tecplot2CFmesh.Discontinuous = true`
`Simulator.SubSystem.CFmeshFileReader.Tecplot2CFmesh.SolutionOrder = P0`

`Simulator.SubSystem.CFmeshFileReader.Tecplot2CFmesh.HasBlockFormat = false`
`Simulator.SubSystem.CFmeshFileReader.Tecplot2CFmesh.SurfaceTRS = Wall Inlet Outlet`
`Simulator.SubSystem.CFmeshFileReader.Tecplot2CFmesh.ReadVariables = "p" "u" "v" "T"`
`Simulator.SubSystem.CFmeshFileReader.Tecplot2CFmesh.NbElementTypes = 1`
`Simulator.SubSystem.CFmeshFileReader.Tecplot2CFmesh.SkipSolution = false`
`Simulator.SubSystem.CFmeshFileReader.Tecplot2CFmesh.Precision = 9`
`Simulator.SubSystem.CFmeshFileReader.Tecplot2CFmesh.HasAllSurfFile = true`

`Simulator.SubSystem.CellCenterFVM.Restart = true`