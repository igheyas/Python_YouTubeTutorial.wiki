Source: https://www.youtube.com/watch?v=33ysE1Gt1G4&list=PLCC34OHNcOtpcgR9LEYSdi9r7XIbpkpK1&index=14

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

# Once we import the data, the next step is to transform them.
The images are two dimensional but we will work with four-dimensional Tensor:1) we need to keep track in number of images, 2) the width of each image, 3) the height of each image, and 4)the colour channels
<img width="804" height="650" alt="image" src="https://github.com/user-attachments/assets/47c38761-6981-4415-8ec0-727f13fd3034" />
See above, we imported transforms and that we are going to use here.
<img width="1562" height="102" alt="image" src="https://github.com/user-attachments/assets/fbdcff26-736a-4cd8-8393-a477443c8dca" />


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
```

Now we need to set training and test data

Now we set training data:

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

train_data=datasets.MNIST()
```

from torchvision import datasets, transforms--remember here we imported all available datasets. 
train_data=datasets.MNIST()--Here we mentioned which dataset will be used as training data

Now we want to save the MNIST data as google local data. so we will write root="CNN_data" where we have given a name of folder where the data will be stored. then we will say inside the MNIST bracket: train=TRUE sin e it is a training data. We also include download=True since we want to download the MNIST data inside the cnn_data folder. When we say root='cnn_data' --we just created a folder in google colab. make sure there is a forward slash in root='/cnn_data'
finally in parenthesis, we say: transform=transform (tranform=transforms.ToTensor()--here we created transfirm object)

Then we will also create test_data where we set train=False since it is not a training data. 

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
To see everything is imported properly:
<img width="708" height="638" alt="image" src="https://github.com/user-attachments/assets/486f5377-bd7e-4fdf-8399-615bad736301" />

if we type: pwd:
<img width="536" height="168" alt="image" src="https://github.com/user-attachments/assets/1eccaf92-a159-44a7-b770-75c84337e85e" />

<img width="610" height="374" alt="image" src="https://github.com/user-attachments/assets/6a0b8d68-5b8e-4c62-bd64-2dda20634e1d" />
If you see there is no CNN_data. This is because it is most likely stored in one step before. so to go one step before we type cd../
<img width="800" height="500" alt="image" src="https://github.com/user-attachments/assets/6bdeec5f-c257-4967-94ec-13fd730323ce" />

Now we can see cnn_data:
<img width="2172" height="1106" alt="image" src="https://github.com/user-attachments/assets/7333f0fb-6c1e-47b3-8335-8b61e815f952" />

 cd../  is to change directory
<img width="1770" height="776" alt="image" src="https://github.com/user-attachments/assets/92ba9dd6-aee9-42fa-be93-7ceea12f9e12" />
<img width="1612" height="610" alt="image" src="https://github.com/user-attachments/assets/1227f4ef-5eb3-42ee-b7e0-7df17008822c" />

<img width="1104" height="730" alt="image" src="https://github.com/user-attachments/assets/b7957830-0ac1-4ce0-9c23-3e2a6711c06a" />
<img width="1762" height="566" alt="image" src="https://github.com/user-attachments/assets/2d869e22-16af-4eb7-ac00-c90b34c7f905" />

Now to go to cnn_data folder
<img width="736" height="216" alt="image" src="https://github.com/user-attachments/assets/451c0b4c-80d2-4d13-81ca-612d2495943a" />
Then to see files in the directory:
<img width="854" height="182" alt="image" src="https://github.com/user-attachments/assets/e84ef853-7ecb-4784-8503-bfed7c1715a6" />
Now we can see MNIST data file
<img width="616" height="158" alt="image" src="https://github.com/user-attachments/assets/7bfa7349-a4f5-4625-aace-81c65eb336f5" />

Let's go a directory back:
```python
cd ../
```
<img width="408" height="130" alt="image" src="https://github.com/user-attachments/assets/bb9e50cc-7a85-449d-af08-d6648d536e0a" />

Then type 'ls':
<img width="1144" height="334" alt="image" src="https://github.com/user-attachments/assets/b8f848cc-2173-4d61-ab27-798ec9d9eb4d" />

We can see a content directory in the list 'content/'. So let's see the content in the content directory:
<img width="498" height="220" alt="image" src="https://github.com/user-attachments/assets/87be4324-622c-412b-a782-f13fb169fa5a" />
<img width="564" height="166" alt="image" src="https://github.com/user-attachments/assets/5ada313b-7920-49fb-9110-cb48b68f316e" />
<img width="1106" height="308" alt="image" src="https://github.com/user-attachments/assets/9eee5f80-241c-4b8b-bb95-1b106a13815c" />
We don't need all these things--it's just interesting to know--we wanted to know where our data is saved just in case it is required.



