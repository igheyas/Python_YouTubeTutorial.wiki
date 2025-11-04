Source: https://www.youtube.com/watch?v=Xp0LtPBcos0&list=PLCC34OHNcOtpcgR9LEYSdi9r7XIbpkpK1&index=6
In this tutorial, we will load our data and train our neural networks. In the previous tutorial we built out NN.
Final code through last tutorial:
```python
import torch
import torch.nn as nn
import torch.nn.functional as F
class Model(nn.Module):
    def __init__(self,in_features=4, h1=8, h2=9,out_features=3):
        super().__init__()
        self.fc1 = nn.Linear(in_features,h1)
        self.fc2 = nn.Linear(h1,h2)
        self.out = nn.Linear(h2,out_features)
    def forward(self,x):
        x = F.relu(self.fc1(x))
        x = F.relu(self.fc2(x))
        x = self.out(x)
        return x
  # prick a manual seed for randomisation
  torch.manual_seed(41)
  model = Model()
```
Now let's import matplotlib since we do lot's of plotting
 and then type:
import pandas as pd
import matplotlib.pyplot as plt
%matplotlib inline
So we can do plotting in Jupyter notebook
Then run the following:
```python
import pandas as pd
import matplotlib.pyplot as plt
%matplotlib inline

```
