Source: https://www.youtube.com/watch?v=KvshNSVBuaI

<img width="1150" height="178" alt="image" src="https://github.com/user-attachments/assets/83195d51-7b4b-4fa8-af0b-5b755a22f511" />
To save our model we will use pytorch's save function and then pass model into it --will write model.state_dict()--so model's state_dict() function--even I did not explicitly create this function, it will be automatically defined by python/pytorch. It will store weights and biases of our models.

Then we will also put the model's unique name:

<img width="1276" height="272" alt="image" src="https://github.com/user-attachments/assets/bb11cf2b-006c-4c4e-a7c7-a9be877198c4" />


```python
torch.save(model.state_dict(), 'iris_model.pt')
```
we will save model as pt file and it will be stored in Google Colab unit.

To load the model we first have to call the Model class function that we defined at the top of our code
<img width="1730" height="1368" alt="image" src="https://github.com/user-attachments/assets/827e471b-fcd1-4ee6-97d9-b81b801130f9" />

So this model class we have to call first:
new_model=Model()
[new_model is my given name--you can give anything]
new_model.load_state_dict()
load_state_dict function is python's built-in function and inside the function we will pass our model's unique name:

<img width="1324" height="252" alt="image" src="https://github.com/user-attachments/assets/8a5c89bf-538a-4d96-b5cb-24984c9127bb" />

```python
new_model=Model()
new_model.load_state_dict(torch.load('iris_model.pt'))
```

<img width="1148" height="228" alt="image" src="https://github.com/user-attachments/assets/7f02b0fa-14c7-4bfa-83c7-d3a919a34da5" />

To make sure the model is loaded properly:

<img width="1254" height="408" alt="image" src="https://github.com/user-attachments/assets/24959a12-ae0e-4be2-8d93-cd10ee51ea0f" />

call eval function inherited from model class:

```python
new_model.eval()
```
<img width="968" height="276" alt="image" src="https://github.com/user-attachments/assets/b893a93a-d7a2-47c2-8e52-c24ed4a62fe9" />


# Full Code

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

import pandas as pd
import matplotlib.pyplot as plt
%matplotlib inline

url='https://gist.githubusercontent.com/netj/8836201/raw/6f9306ad21398ea43cba4f7d537619d0e07d5ae3/iris.csv'
my_df=pd.read_csv(url)
my_df['variety']= my_df['variety'].replace('Setosa', 0)
my_df['variety']= my_df['variety'].replace('Versicolor', 1)
my_df['variety']= my_df['variety'].replace('Virginica', 2)

x=my_df.drop('variety', axis=1)
y=my_df['variety']

# convert dataframe to numpy arrays
x=x.values
y=y.values

from sklearn.model_selection import train_test_split
x_train, x_test, y_train, y_test = train_test_split(x, y, test_size=0.2, random_state=41)


x_train = torch.FloatTensor(x_train)
x_test = torch.FloatTensor(x_test)
y_train = torch.LongTensor(y_train)
y_test = torch.LongTensor(y_test)

criterion = nn.CrossEntropyLoss()
optimizer = torch.optim.Adam(model.parameters(), lr=0.01)


model.parameters()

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

plt.plot(range(epochs), losses)
plt.ylabel('Loss')
plt.xlabel('Epoch')

with torch.no_grad():
  y_eval=model.forward(x_test)
  loss=criterion(y_eval,y_test)
print(f'Loss: {loss}')

correct=0
with torch.no_grad():
  for i,data in enumerate(x_test):
    y_val=model.forward(data)
    print(f'{i+1:2}. {str(y_val):38} {y_test[i]}')

new_iris=torch.tensor([4.3,3.1,1.2,1.8])

with torch.no_grad():
  print(model.forward(new_iris))

torch.save(model.state_dict(), 'iris_model.pt')

new_model=Model()
new_model.load_state_dict(torch.load('iris_model.pt'))

new_model.eval()
```