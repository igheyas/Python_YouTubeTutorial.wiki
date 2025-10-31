https://www.youtube.com/watch?v=Q5gK3qDA5Tc&list=PLCC34OHNcOtpcgR9LEYSdi9r7XIbpkpK1&index=3
Let's create a tensor:
<img width="1206" height="660" alt="image" src="https://github.com/user-attachments/assets/1b11fe36-b904-40c9-9b4b-594aceda4ea9" />

Now what we need to do if we want to reshape it:
We can use 'reshape' or 'view'. We'll stick to reshape but 90% time view work similarly.
Here is how we reshape my_torch
<img width="800" height="202" alt="image" src="https://github.com/user-attachments/assets/8e705cf3-eda0-48cc-9647-1b5fcf01dfc7" />

If we tried to reshape it by 2 by 6---we would get error here--because my_tensor cannot be reshaped like that.
We can also reshape a tensor when we do not know its shape--then we have to use -1
<img width="1138" height="416" alt="image" src="https://github.com/user-attachments/assets/3c82ce15-e21e-40a9-ae34-07ab1d840219" />
We can also do the same thing in the negative direction
<img width="1166" height="636" alt="image" src="https://github.com/user-attachments/assets/8a6cd6d5-4f3f-413e-870d-57cd9d2b7b7a" />
