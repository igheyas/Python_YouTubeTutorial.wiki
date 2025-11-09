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

I got the attached and then click to 'Raw':
<img width="2830" height="1548" alt="image" src="https://github.com/user-attachments/assets/96babddf-e114-42ca-9d9f-d453254cb20f" />

After clicking to 'Raw', I got the following:
<img width="2052" height="1686" alt="image" src="https://github.com/user-attachments/assets/e9be8cd5-26ed-400d-87ee-a242a8bff3f3" />

Copy the url and pass it:
url='
<img width="2052" height="1686" alt="image" src="https://github.com/user-attachments/assets/b75b6bb9-2dbf-44b1-922a-7278fe62e6b6" />
'

```python
url='https://gist.githubusercontent.com/netj/8836201/raw/6f9306ad21398ea43cba4f7d537619d0e07d5ae3/iris.csv'
my_df=pd.read_csv(url)
```


<img width="1772" height="954" alt="image" src="https://github.com/user-attachments/assets/1e253a22-b05a-4419-bcfc-5fe1af1febb3" />

We can type mydf.head() to see the first 5 data points

<img width="1336" height="504" alt="image" src="https://github.com/user-attachments/assets/f6d15496-a5bf-4f90-8150-e4f7028bec9f" />

or we can type my_df.tail() to view the last 5 data points:

<img width="1262" height="466" alt="image" src="https://github.com/user-attachments/assets/71bac258-4751-440a-bfa2-ab904b294c9e" />

Now in last column 'class variable'--column name: 'variety'--we want to change class names from text to number.
 ```python
my_df['variety']= my_df['variety'].replace('Setosa', 0.0)
my_df['variety']= my_df['variety'].replace('Versicolor', 1.0)
my_df['variety']= my_df['variety'].replace('Virginica', 2.0)
```
We could give 0, 1, 2 as well.

<img width="2542" height="1066" alt="image" src="https://github.com/user-attachments/assets/f219c198-849a-47b6-a116-d1d4ba04c323" />

Now we want to train the NN. To do that we have to define (x) features and y (output).
to define x we need to remove the output column:
```python
x=my_df.drop('variety', axis=1)
y=my_df['variety']
```
Why we used axis for that take panda tutorials.
Now x and y are dataframes--we need to convert it to numpy arrays:

tutorial:
<img width="1156" height="860" alt="image" src="https://github.com/user-attachments/assets/fe7a22f7-c7ee-46ce-8f87-c739aacc6765" />

Verified
<img width="650" height="974" alt="image" src="https://github.com/user-attachments/assets/7847a427-7a15-46f9-98eb-12391f0cbf6f" />

```python
# convert dataframe to numpy arrays
x=x.values
y=y.values
x

```
Now to train NN we need SKlearn and import the following:
<img width="1286" height="120" alt="image" src="https://github.com/user-attachments/assets/913e9371-a252-4a09-874a-9da414571203" />
Now to train and test, we have to do the following:
<img width="1530" height="192" alt="image" src="https://github.com/user-attachments/assets/9f56e35b-4cd4-4f5a-ab48-d5e8b537e9fd" />

we have to give x_train, x_test, y_train, y_test--in the left side. In the right side we have to pass features(x), y (output) and test sample size needs to be mentioned. In the right side we will use used train_test_split.

```python
from sklearn.model_selection import train_test_split
x_train, x_test, y_train, y_test = train_test_split(x, y, test_size=0.2, random_state=41)
```
So here test size will be 20% and training size will be 80%. raindom_state is set 41 so that we always start with the same random set for replicability purpose--it is an optional part. 
Now let's convert numpy arrays to pytorch tensors;

```python
x_train = torch.FloatTensor(x_train)
x_test = torch.FloatTensor(x_test)
y_train = torch.LongTensor(y_train)
y_test = torch.LongTensor(y_test)

```
The reason we converted  the features x to float tensors since feature values are in decimals. We converted the y in long tensors since it is a vector of integers [note: it should be just 0,1,2. 0.0 means 0 1.0 means 1. So we should just set it 0,1,2]

<img width="830" height="334" alt="image" src="https://github.com/user-attachments/assets/bb21340d-0035-4e93-9547-04eb3d1ab194" />

Now we need to set the criteria for our model to measure the error (i.e., how far off our prediction from actual value)

<img width="1552" height="250" alt="image" src="https://github.com/user-attachments/assets/30c00fa7-afac-47f5-8c6f-946214310189" />

So we will use cross entropy to measure error. We will also use adam optimizer and will specify learning rate (lr):

```python
criterion = nn.CrossEntropyLoss()
optimizer = torch.optim.Adam(model.parameters(), lr=0.01)
```
We pass our model, parameters and learning rate to the optimizer. Model parameters are fc1 (layer1), fc2(layer2) and outputs. In every epoch we will pass the parameters to the next epoch for optimisation. 

According to tutorial to view model parameters:
<img width="1332" height="372" alt="image" src="https://github.com/user-attachments/assets/1a2e9121-4f14-4a9d-9180-898b6e3f8d00" />
Not verified: I see the following:
<img width="1222" height="470" alt="image" src="https://github.com/user-attachments/assets/e5d04e05-fab7-4b6f-8f54-08b50f6f66b1" />

<img width="1378" height="246" alt="image" src="https://github.com/user-attachments/assets/53adc359-7195-4b5c-9d2e-f740bfe2f66c" />

First we have to define number of epochs:
epochs=100
then we want to keep a track of the model's loss history
So we will create a loss vector which will accumulate loss data over time:
losses=[]
"for in range(epochs):"---this means in all epochs within the rage of specified number of epochs

<img width="1302" height="252" alt="image" src="https://github.com/user-attachments/assets/0e914bde-dc77-42c3-8efb-6591f4e7e6c8" />

<img width="772" height="142" alt="image" src="https://github.com/user-attachments/assets/68502543-b645-4f1e-a712-9933bbe57d88" />

<img width="992" height="322" alt="image" src="https://github.com/user-attachments/assets/20ce9d95-e834-4c22-87a4-5a052fac57a5" />

<img width="1218" height="814" alt="image" src="https://github.com/user-attachments/assets/c581210f-918a-4d72-ba02-66829ef2b09a" />


```python
epochs = 100
losses = []
for i in range(epochs):
#predict class
    y_pred = model.forward(x_train)
    loss = criterion(y_pred, y_train)
# calculate error
    losses.append(loss.detach().numpy())
    if i%10 == 0:
        print(f'Epoch: {i} Loss: {loss}')


```

Output:
<img width="594" height="404" alt="image" src="https://github.com/user-attachments/assets/1d9dab0c-f3da-49ed-b422-b1df13bcbd36" />

so i%10 means when i's value is that it is divisible by 10, those time print (that is every 10 epochs, print)

Now we will do some backpropagation to optimise the model

```python
epochs = 100
losses = []
for i in range(epochs):
    y_pred = model.forward(x_train)
    loss = criterion(y_pred, y_train)
    losses.append(loss.detach().numpy())
    if i%10 == 0:
        print(f'Epoch: {i} Loss: {loss}')
    optimizer.zero_grad()
    loss.backward()
    optimizer.step()

```

<img width="992" height="866" alt="image" src="https://github.com/user-attachments/assets/b2ffa808-2a50-45ae-9495-0b7181577edc" />

Now let's make graph of the error history.
<img width="964" height="230" alt="image" src="https://github.com/user-attachments/assets/9286c933-f558-4a53-976d-34760a58b590" />
<img width="1266" height="1024" alt="image" src="https://github.com/user-attachments/assets/6d0b52a4-7a7c-4319-8ea3-73640fe71093" />

```python
plt.plot(range(epochs), losses)
plt.ylabel('Loss')
plt.xlabel('Epoch')
```
Time:19:30