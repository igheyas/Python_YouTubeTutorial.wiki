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
<img width="798" height="310" alt="image" src="https://github.com/user-attachments/assets/680a8098-585b-4ad4-b483-0a9dcb384499" />
 Now we mentioned View--this same thing can be done with view:
<img width="892" height="402" alt="image" src="https://github.com/user-attachments/assets/7cc33919-8bfe-4c09-9e2a-70598e774f51" />

You can find what is the difference between reshape and view in Pytorch?
<img width="968" height="378" alt="image" src="https://github.com/user-attachments/assets/79a758e5-3280-45a3-9177-fc4a553bf147" />
Now let's change the value of the second element of torch5--now what will happen to torch6:
<img width="1226" height="466" alt="image" src="https://github.com/user-attachments/assets/516116b5-5637-4b74-9dfe-cf2fa3f886e2" />

Well let's take a look:
<img width="918" height="320" alt="image" src="https://github.com/user-attachments/assets/400548ef-5bd0-4acb-9f04-6050bfe506d0" />
so when you make a change in the rensor using reshape and view that's reflected on the tensor.

Now let's talk about slices real quick:
<img width="1004" height="384" alt="image" src="https://github.com/user-attachments/assets/0177d3cb-754e-440b-85d9-15337b93e7bc" />
<img width="596" height="346" alt="image" src="https://github.com/user-attachments/assets/aed2c6b3-299a-4510-b81e-d8eeccd26f8f" />

Below we get a column but in row format:
<img width="664" height="492" alt="image" src="https://github.com/user-attachments/assets/493555ed-b57f-4809-a152-4fd33680851e" />

To get a column in column format, we need to do the following:
<img width="566" height="306" alt="image" src="https://github.com/user-attachments/assets/a6632990-8de4-4f15-abc6-da0720100d53" />

Now the above preserves the structure of it:

