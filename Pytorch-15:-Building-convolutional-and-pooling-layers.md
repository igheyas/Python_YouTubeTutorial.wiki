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

<img width="1486" height="262" alt="image" src="https://github.com/user-attachments/assets/2fce8366-5e3b-4edf-b344-a5ba29663e2c" />

```python
conv1=nn.Conv2d(1,6,3,1)
conv2=nn.Conv2d(6,16,3,1)
```
In conv1--input image is 1 (just for this example), Number of feature maps (i.e.,outputs) 6, kernel size is 3-by-3, stride length is 1. In convolutional layer2 (i.e. conv2) --the number of inputs in conv2=the number of outputs in conv1. The remaining parameter values need to be determined via  trial and error process.
Time: 3:17

