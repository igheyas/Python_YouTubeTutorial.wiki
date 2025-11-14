In this session we will import our data for CNN.
Remember we will import MNIST data. So go to Google and type MNIST data

<img width="1368" height="1454" alt="image" src="https://github.com/user-attachments/assets/c8030f97-3d3f-4f57-ae50-0820a8ae6b6e" />

Select the tensorflow one:
<img width="1704" height="1238" alt="image" src="https://github.com/user-attachments/assets/fbd6c1b2-75f9-4e28-8a37-6ecab2acd843" />

<img width="1912" height="1680" alt="image" src="https://github.com/user-attachments/assets/a3640d5c-747d-43df-b2d1-926315a3d5d1" />

To import the MNIST dataset, we have to import a bunch of things. Obviously we have to import torch:

```python
import torch
import torch.nn as nn
import torch.nn.functional as F
from torch.utils.data import DataLoader
from torchvision import datasets, transforms
from torchvision.utils import make_grid
import numpy as np
import pandas as pd
from sklearn.metrics import confusion_matrix
import matplotlib.pyplot as plt
% matplotlib inline
```
we will also import torch.nn since we are using neural networks
we will imprt functional from torch.nn
We also need import data loader from torch.utils.data (here utils=utilities)
In addition we want to import dataset and transform from torchvision

make_grid--is required for neural networks
For machine learning thing, we will also import numpy, pandas, confusion matrix from sklearn

we need pyplot for making plots. To use all these in Google colab we have to include "% matplotlib inline"
<img width="906" height="434" alt="image" src="https://github.com/user-attachments/assets/1e75cf21-8f1c-4c83-a795-ca03fb15a6b1" />


Time: 4:09
