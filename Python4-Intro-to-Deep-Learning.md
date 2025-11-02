Source: https://www.youtube.com/watch?v=JHWqWIoac2I&list=PLCC34OHNcOtpcgR9LEYSdi9r7XIbpkpK1&index=5
Here we will use neural network to classify Iris data. 
First we need to import torch
import torch
We need to import nn from torch to use neural network
import torch.nn as nn
Then we need to import functional from nn to move the data forward through the network
import torch.nn.functional as F

I mainly prefer using functions in my codding, but in this series, we will use class.
Let's create a class called Model that inherits nn.module
class Model(nn.module):
This will have a input layer with four features.
You can get Iris data in the following site:
https://archive.ics.uci.edu/dataset/53/iris
see the screenshot below, there are four features:
<img width="1898" height="1262" alt="image" src="https://github.com/user-attachments/assets/fc915a6a-2675-4c74-b7e8-4921cde2513c" />



We will also have hidden layer (we will call Hidden Layer H1). Then we will have hidden layer h2. finally we will have output layer that will tell us our three classes of output.

<img width="1898" height="1362" alt="image" src="https://github.com/user-attachments/assets/cabe7549-8db8-42e2-8812-790a24f74cdc" />
