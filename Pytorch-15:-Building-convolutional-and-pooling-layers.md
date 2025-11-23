Source: https://www.youtube.com/watch?v=FD-3FU2VbQc&list=PLCC34OHNcOtpcgR9LEYSdi9r7XIbpkpK1&index=15

We have done sofar:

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

tranform=transforms.ToTensor()

train_data=datasets.MNIST(root='/cnn_data',train=True,download=True,transform=tranform)
test_data=datasets.MNIST(root='/cnn_data',train=False,download=True,transform=tranform)

```

In this tutorial we will construct convolutional and pooling layer. First we have to determine the batch size ---which id usually set using trial and error process. Here we will set it to 10.
We need a data loader--see in import statement, we imported DataLoader--we will use it

```python
train_loader=DataLoader(train_data,batch_size=10,shuffle=True)
test_loader=DataLoader(test_data,batch_size=10,shuffle=False)
```


<img width="1302" height="218" alt="image" src="https://github.com/user-attachments/assets/8f98a2f1-8c37-4d10-a1df-2a8fa70d427c" />

We do not want to shuffle test data--so we set it to FALSE.

Now let's define our convolutional model. In this tutorial we will mainly describe our convolutional and pooling layer and see what is going on.

Time: 3:17

