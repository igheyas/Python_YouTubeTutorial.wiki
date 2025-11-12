Source: https://www.youtube.com/watch?v=KvshNSVBuaI

<img width="1150" height="178" alt="image" src="https://github.com/user-attachments/assets/83195d51-7b4b-4fa8-af0b-5b755a22f511" />
To save our model we will use pytorch's save function and then pass model into it --will write model.state_dict()--so model's state_dict() function--even I did not explicitly create this function, it will be automatically defined by python/pytorch. It will store weights and biases of our models.

Then we will also put the model's unique name:

```python
torch.save(model.state_dict(), 'iris_model.pt')
```