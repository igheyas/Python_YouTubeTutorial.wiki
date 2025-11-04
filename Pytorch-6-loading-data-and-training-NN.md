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
<img width="724" height="130" alt="image" src="https://github.com/user-attachments/assets/6f1b8f50-f8dc-428f-898c-979f2ec93c43" />

Then we will specify an url from which data will be extracted the data will be stored in a pandas dataframe where we will pass the url. 
So type the iris dataset in google and the first link:
<img width="1390" height="642" alt="image" src="https://github.com/user-attachments/assets/d3ef16b7-6059-423e-bc0b-114aa7150eb6" />

There are various ways to extract data--we will use iris dataset. 
Type iris dataset in google--go down and choose the following:
<img width="1866" height="326" alt="image" src="https://github.com/user-attachments/assets/d2ac83e0-f0b0-458c-bf5e-883f852ee36b" />


