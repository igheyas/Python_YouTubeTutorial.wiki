Source: https://www.youtube.com/watch?v=rgBu8CbH9XY&list=PLCC34OHNcOtpcgR9LEYSdi9r7XIbpkpK1&index=7

Now what the following will do is turning off the backpropagation which we do not need for test data

```python
with torch.no_grad():

```
<img width="1352" height="210" alt="image" src="https://github.com/user-attachments/assets/6d8bef28-bdee-4608-8777-94356855f927" />

then we will write inside this:
y_eval: the predicted y vlues
y.eval=model.forward(x_test)
we want only test data is forwarded through the network

```python
with torch.no_grad():
  y_eval=model.forward(x_test)
```
See above, we have defined this forward function above.

<img width="1756" height="276" alt="image" src="https://github.com/user-attachments/assets/a01c547e-1f8c-4b6b-80df-9fe494bde500" />

Now we will calculate loss with criterion function where we passed actual and predicted values of y for the test set. 

<img width="1834" height="702" alt="image" src="https://github.com/user-attachments/assets/4310d5b9-8dda-468c-9107-5da730daf992" />

<img width="878" height="308" alt="image" src="https://github.com/user-attachments/assets/edc61457-2029-42c3-a589-c0e032ac5c5c" />

let's see how our test data did vs our training data. 

```python
correct=0
with torch.no_grad():
  for i,data in enumerate(x_test):
    y_val=model.forward(data)
    print(f'{i+1:2}. {str(y_val):38} {y_test[i]}')
```

<img width="1014" height="1146" alt="image" src="https://github.com/user-attachments/assets/9cf7f87b-abbd-458c-ba74-9fe92c2a9b71" />

<img width="1380" height="376" alt="image" src="https://github.com/user-attachments/assets/8330efe3-c303-4c42-b20a-9a42264e8f9c" />

<img width="1038" height="480" alt="image" src="https://github.com/user-attachments/assets/9955b902-d478-4514-b50e-40db4c153272" />

There are three calss--each column represents one class. In a row, the highest value column is the predicted class. 
since we have classes 0,1, and 2. We can make certain change to show the class in 0,1,2 in the fourth column:
<img width="1238" height="646" alt="image" src="https://github.com/user-attachments/assets/27a3d682-8ec3-4a8d-bb8f-55e2e72a8707" />

<img width="1142" height="590" alt="image" src="https://github.com/user-attachments/assets/66cff69f-8ad3-4731-a343-a5445bb0c8b3" />

Now we can compare actual and predicted values side by side:
<img width="1192" height="796" alt="image" src="https://github.com/user-attachments/assets/6425e3d9-637d-4c3d-8cc1-3515360e8b75" />

If it is difficult to understand which class is predicted from number, we can do the following:
<img width="668" height="458" alt="image" src="https://github.com/user-attachments/assets/2992389c-3031-40cd-ad69-67716a5e9487" />
 Then we can replace y_test with x:
<img width="1486" height="1044" alt="image" src="https://github.com/user-attachments/assets/e5e83ba2-688c-4d21-9bc6-fe4a6df5dc29" />
If you use different seed you can get different result.

Time: 8:16