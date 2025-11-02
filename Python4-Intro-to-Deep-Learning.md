Source: https://www.youtube.com/watch?v=JHWqWIoac2I&list=PLCC34OHNcOtpcgR9LEYSdi9r7XIbpkpK1&index=5
Here we will use neural network to classify Iris data. 
# First we need to import torch
import torch
# We need to import nn from torch to use neural network
import torch.nn as nn
# then we need to import functional from nn to move the data forward through the network
import torch.nn.functional as F

I mainly prefer using functions in my codding, but in this series, we will use class.
Let's create a class called Model that inherits nn.module