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

Time: 3.01