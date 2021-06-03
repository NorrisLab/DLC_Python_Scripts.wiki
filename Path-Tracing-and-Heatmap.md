# How to create a Path Tracing and Heatmap from a DLC h5 file
### Code in reference: [link to code](edit this)


<img src="https://github.com/NorrisLab/DLC_Python_Scripts/blob/main/TopDown%20Test%20Animal%20Path%20Tracing.jpg" width="500"> <img src="https://github.com/NorrisLab/DLC_Python_Scripts/blob/main/TopDown%20Test%20Animal%20Heatmap%5Bsimple%20scale%5D.jpg" width="500">

<br>

You will need to understand the naming conventions of these generated files. For example:
> **Vglut-cre C135 M3+_2**_DLC_resnet50_EnclosedBehaviorMay27shuffle1_307000_filtered.h5


|------**Video Name**-----|-------------_DLCscorer_--------------------------|

<br>

##### Basic Imports:
```
import pandas as pd
from pathlib import Path
import os
import matplotlib.pyplot as plt
import matplotlib.ticker as ticker
```

   

