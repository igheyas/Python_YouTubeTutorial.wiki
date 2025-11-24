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

code so far:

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
```python
# Grab 1 MNIST record/image
for i, (X_train, y_train) in enumerate(train_data):
    break

```

<img width="1634" height="892" alt="image" src="https://github.com/user-attachments/assets/64253385-2e64-4da0-bd89-8643e6c3baf9" />
<img width="1546" height="912" alt="image" src="https://github.com/user-attachments/assets/9aecec91-62eb-4fad-bc19-20d9a137fc83" />
<img width="1622" height="980" alt="image" src="https://github.com/user-attachments/assets/06a79646-4da8-4df5-bbce-8bbca30bc964" />
<img width="1622" height="886" alt="image" src="https://github.com/user-attachments/assets/3b4993fb-3215-413d-94e1-7d710b05d0fd" />
<img width="1232" height="714" alt="image" src="https://github.com/user-attachments/assets/d27bf657-a9cd-4fe3-b4e0-6b7db5e9aa57" />
<img width="1506" height="1132" alt="image" src="https://github.com/user-attachments/assets/fa13c273-8a9a-4827-924d-63363e09a504" />
<img width="1382" height="730" alt="image" src="https://github.com/user-attachments/assets/02a56366-f0f4-4641-992f-1b850ad8f836" />

<img width="1348" height="990" alt="image" src="https://github.com/user-attachments/assets/06ba4e50-2e6c-40da-bea3-a7e1c7ce28fb" />

<img width="1282" height="932" alt="image" src="https://github.com/user-attachments/assets/0db400a7-4e18-42e3-9888-540d49c968a5" />

You can see the shape of X_Train:

<img width="484" height="174" alt="image" src="https://github.com/user-attachments/assets/c797f22c-326f-43db-9c3f-1785de5564de" />

So this means it is one image of size 28-by-28. So this is a 2D image--we want to convert it to 4D batch.

```python
x=X_train.view(1,1,28,28)

```
This is one batch, one image of size 28-by-28.
Now let's perform our first convolution:
<img width="1578" height="900" alt="image" src="https://github.com/user-attachments/assets/57d469fb-931a-4019-b86e-e8433a2f2f86" />

See below:
<img width="742" height="202" alt="image" src="https://github.com/user-attachments/assets/840432e2-abef-47f8-8d43-df0bfd088121" />

We have torch size of 1 single image, 6 feature maps and 26-by-26 image---it is important to undersand what is going on. The image size was initially 28-by-28. We did not define padding--so unimportant background is removed which reduced the image size. In real world dataset analysis you should set padding since you do not want to loose important information.
Remember in CNN, there might be convolutional layer followed by pooling layer, then another convolutional layer followed by another pooling layer. Or it might be multiple consecutive convolutional layer followed by a pooling layer. 


<img width="1174" height="128" alt="image" src="https://github.com/user-attachments/assets/3a16c0b9-f9f0-46c8-9660-ea96277d62cc" />

Here first 2 indicates kernel size 2-by-2 and the the second 2 indicates stride length (pass size).

Now let's see what we get:
<img width="906" height="188" alt="image" src="https://github.com/user-attachments/assets/e74a9ba4-0188-4837-bb2e-2024ac0f5558" />

1 for one image, 6 is for the number of kernels, the image size is 13-by-13 since we sent the kernel size 2.

<img width="752" height="198" alt="image" src="https://github.com/user-attachments/assets/c92bce9d-e728-4cca-a1e5-5990e91650ff" />

<img width="732" height="170" alt="image" src="https://github.com/user-attachments/assets/181eafcf-b50f-474e-89bb-396a436b0b34" />

we are using the same x since conv and pulling layers are sequential.
<img width="726" height="194" alt="image" src="https://github.com/user-attachments/assets/465c180e-e5d9-4e40-8d87-2922f0249b23" />

Since we did not use any padding 13-by-13 image size becomes 11-by-11--since it removes unimportant backgrounds.

<img width="1552" height="242" alt="image" src="https://github.com/user-attachments/assets/c0ed418f-a1e1-4974-80f2-672fb04216c8" />

<img width="894" height="266" alt="image" src="https://github.com/user-attachments/assets/e52c4367-9c47-40c7-ac3f-95dac9fc4b9a" />

<img width="1660" height="266" alt="image" src="https://github.com/user-attachments/assets/570ec5fb-b6ca-41fd-8115-32e0cf6a5bde" />

Now we have done everything--we just need to do one thing now. Here we have done convolution and pooling for one image. Now we have to extend it for all images.
Time: 17:00
