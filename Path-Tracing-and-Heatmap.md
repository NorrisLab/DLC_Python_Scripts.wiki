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

Change the `fps` to reflect what videos were recorded in. Change the `DLCscorer` to reflect what is in the generated file.

<br>

##### Formatting graph function:


    
    Parameters
    ----------
    graph_title : STRING
        Ideally this should be a string with the animal name. This function will format the graph to Arial 12 font with thin
        lines that is consistent with our general figure formatting

    Returns
    -------
    None.
        This function will save the generated plot in a 600dpi image. By default the images are saved as jpgs but this can be
        changed to a variety of different formats.

Note: You can change the ".jpg" to whatever image quality you would desire. You can change the `dpi` value to increase clarity of image.
```
def format_graph(graph_title):
 
    font = {'family': 'Arial',
             'size': 12}
    plt.rc('font', **font)
    plt.rc('lines', linewidth = 1)
    plt.gca().spines['right'].set_color('none')
    plt.gca().spines['top'].set_color('none')
    plt.title(graph_title, fontsize=12)
    plt.savefig(graph_title+".jpg", dpi=600)
    plt.show()   
```


