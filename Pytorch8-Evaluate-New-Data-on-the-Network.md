Source: https://www.youtube.com/watch?v=cQFdpbDzptI&list=PLCC34OHNcOtpcgR9LEYSdi9r7XIbpkpK1&index=8
Now we have trained and evaluated NN but we want to know how to predict the class of a new flower with the trained model. 
let's now first create the new input data pattern:

```python
new_iris=torch.tensor([4.3,3.1,1.2,1.8])
```

Now we have to pass new_iris to the model:
```python
with torch.no_grad():
  print(model.forward(new_iris))
```

<img width="822" height="236" alt="image" src="https://github.com/user-attachments/assets/be871629-a780-499f-b266-a434b80b839f" />

So the biggest value class is the predicted class. 