## Model Mapping

MSFS2024 uses, compared to MSFS2020, FSX and P3D a model title and an optional model livery string to identify a SimObject. For swift, both together build the unique model string in the form of either "<Title> <Livery>" or just "<Title>" if the livery name is empty.

The mapping to and from SimConnect Title + Livery and swift model string is done within the swift simulator plugin.


The PassiveAircraft models of MSFS2024 are excluded by default because they are not suitable for full AI model simulation.