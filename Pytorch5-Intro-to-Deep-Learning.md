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

Remember we have following three classes.
<img width="1676" height="220" alt="image" src="https://github.com/user-attachments/assets/eae49893-5af6-4f68-82a1-af92eb974fd7" />

Now let's start building the class with init method (which has two underscores betfore and after). It's first argument will be self, then it will have a number of features--we will call in_features and we will assign its value 4 since we have four features. we have hidden layer 1 'h1' with inputs say 8 and hidden layer h2 with neurons say 9 and  output layer--we will call out_features with three classes. 

<img width="1532" height="274" alt="image" src="https://github.com/user-attachments/assets/59b5209b-cadb-4b50-b03f-8c4078daee1c" />
Now let's start building layers:
we will write self.fc1--here fc1 means fully connected layers then after '=' sign we will write nn.linear (since linear model and then in the parenthesis we need to write input layer and output layer--we have to do this for each layer.
<img width="916" height="484" alt="image" src="https://github.com/user-attachments/assets/46e1ff98-5e59-4ac6-a1ab-24e16cb2a793" />

In my case
<img width="2008" height="790" alt="image" src="https://github.com/user-attachments/assets/b40fc403-b987-4ac3-85e7-e0beb3cd3920" />

Now that we have created NN structure, we need to create a function to move the data forward through the network. Now we will create a forward function for moving the data forward through the network.
we will write def forward(self,x): here self will be always there, x is the input. now x will be modified in each layer:
x=F.relu(self.fc1(x)) ---we created self.fc1 class where we gave x input. Then the output will be go through relu which is the part of F. Now we have to do the same for each layer. 
x=F.relu(self.fc2(x)) --for first hidden layer
Then we will say return the value x.

<img width="1288" height="616" alt="image" src="https://github.com/user-attachments/assets/d9d993ee-db72-491b-a820-5c35d9fa7eeb" />

Now neural network does all sorts of randomisation. So we need create  manually picking up randomisation seed for replicability:
torch.manual.seed(41)

Now we will create an instance of class Model--see above we have created model class. We will give the instance name also model:
<img width="738" height="300" alt="image" src="https://github.com/user-attachments/assets/a99a9107-ff95-4107-9525-ad65df198bb3" />
now the tutorial made a mistake: it should be torch.manual_seed(41) not torch.manual.seed(41)
Also init function, first line should be: super().__init__  to instantiate the module:
<img width="890" height="610" alt="image" src="https://github.com/user-attachments/assets/4f511979-290c-4528-973d-3ee61ef75e62" />
The tutorial did another mistake, it misspelled linear.
So my final coding looks like the following:
<img width="1466" height="706" alt="image" src="https://github.com/user-attachments/assets/6a1ac07d-9446-4c4a-9995-df3bbe8c027a" />

Final code:
```Python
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
