#  Outrigger antenna positions, delays, FE hardware

The outriggers form a 145 degree arc from the SW to the NE around the core, not less than 167m from the nearest core antenna.  The greatest spacing enabled by the outriggers is 373m.  The stands are numbered sequentially, from 256 (SW) to 252 (NE).  

The origin of the delays and dispersions below have not been confirmed as of 17Feb16 (LJG).  Use main sheet listing core and outrigger data together.
***
|Stand  | X |  Y |  Z |  FE |    A  |   A    | B     |   B    | Design length|
|:---|:----:|:----:|:----:|:---:|:------:|:--------------:|:------:|:--------------:|:-------:|
|    |      |    |    |     | delay | disp. | delay | disp. |    |
| -  | (m) | (m) | (m) | -  | (ns)  | (ns/root-MHz) | (ns) | (ns/root-MHz) |  (m)   |
|252 |     87.273  |   250.309  |   0.077 |  C |  1735.96 |   37.96 |   1744.63  |   44.32| 427.739 |
|253 |    -76.487  |   253.822  |  -0.119 |  H | 1801.53  |   39.43 |   1810.55  |   45.98| 443.899 |
|254 |   -211.130  |   160.383  |   0.266 |  I | 1600.85  |   35.03 |   1608.86  |   40.85| 394.450 |
|255 |  -265.094   |    5.710   |  1.157  |  K | 1196.90  |   26.22 |   1202.90  |   30.52| 294.918 |
|256 |   -217.826  |  -151.198  |   0.442 |  G |  1079.74 |   23.63 |   1085.14  |   27.54| 266.047 |


The topside (bottomside) of each FE receiver board services the E-W (N-S) dipole.  This arrives on the A (B) cable.
The 3-state "outrigger report" labels cable A and signal path B.  As of 16Dec22, it has not been determined whether this affects all the script or the correlator signal path.





