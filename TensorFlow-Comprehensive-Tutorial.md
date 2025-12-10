Source: https://www.youtube.com/watch?v=tPYj3fFJGjk

Here we will first discuss different types of machine learning.

Then we will will give you a brief introduction on Tensorflow.

Then we will work with core learning algorithms.

Then we will discuss Neural Networks.

Then we will talk about convolutional neural networks for image recognition and detection.

Then we will go to recurrent neural networks, going to do things like natural language processing, chatbots, text processing

Finally ended of with reinforcement learning.

We will use google Collaboratory--essentially it is a collaborative coding environment--where you can do machine learning for free. You do not need to install any packages. 

<img width="1988" height="1176" alt="image" src="https://github.com/user-attachments/assets/4103f41a-3c07-4d0b-8e12-71c97303278b" />
<img width="2050" height="786" alt="image" src="https://github.com/user-attachments/assets/deaaa893-a559-42d2-9d18-fb81c3ba5387" />

<img width="2088" height="628" alt="image" src="https://github.com/user-attachments/assets/a13766a7-a830-439e-af8a-3fbf68192d87" />

NN is a  layered machine learning algorithm.

<img width="2064" height="1038" alt="image" src="https://github.com/user-attachments/assets/dc3fb7da-df4a-4f40-a481-1e163cde290d" />
 
Explained what is datasets, features etc are

<img width="1726" height="736" alt="image" src="https://github.com/user-attachments/assets/dcf7e9b1-ff85-44b1-9f13-8c1d147afe68" />

<img width="1510" height="1174" alt="image" src="https://github.com/user-attachments/assets/a67912cd-f660-4b3a-8c96-a0b9f7087c8e" />

<img width="1544" height="1052" alt="image" src="https://github.com/user-attachments/assets/93e1ad37-b67a-4f07-bb26-425f4eaab650" />

<img width="1844" height="936" alt="image" src="https://github.com/user-attachments/assets/8b1dcbe9-bc18-4e5b-aa92-22c7cd9d9caf" />

Now we have got some overview of what machine learning is. Now we will talk about what tensorflow is.

<img width="1614" height="986" alt="image" src="https://github.com/user-attachments/assets/5af1b130-646a-4f07-a68f-83c61d09fb4e" />

Tensoflow is a opensource machine learning library--it is maintained and supported by Google. With Tensorflow we can create machine learning models, neural networks without having complex mathematical background. 
We will use Google Collaboratory. 

So what can we do with Tensorflow. Well here is a few thing we can do with this:

<img width="1606" height="370" alt="image" src="https://github.com/user-attachments/assets/70c417d6-018d-4e26-958d-0a202c3a78af" />

So with TensorFlow you can no pretty much anything you can imagine with machine learning. Tensoflow has a library tools for very complicated mathematical operations. 

Now let's talk about how Tensorflow actually works:

<img width="1442" height="490" alt="image" src="https://github.com/user-attachments/assets/b02ba13c-e793-4204-a99e-6e5c4c75bf3d" />

So Tensorflow has two main components we need to understand to figure out how maths and operations are actually performed. Now we have something called graphs and sessions. Now how tensoflow works is creating  a graph of partial computation. So what we do when we write a code in Tensorflow we essentially create a graph. We create some variables. Variables are added to the graph. Maybe that variable is the sum or summation of two other variables. What the graph will define now is we have variable1  which is equal to the variable 2 and variable 3. But what we need to understand is that it actually does not evaluate that. It simply states that that is the computation that we've defined. So it's almost like writting down an equation without actually performing any math. We know the value but we haven't evaluate it. The reason it is call graph because different computation maybe related to each other. 

Now what is a session? Session is actually a way to execute part or the entire graph. so when we start a session, what we do is we start executing different aspects of the graph. 
So we start with the lowest level of the graph where nothing is dependent on others. We make our way through the graph and start doing all of the different  partial computation that we've defined--That way the graph and sessions work.
Google Collboratory essentially a free jupyter notebook on cloud. So why it says Google Collaboratory notebook because here you can not only code but also write notes. 
So you can actually markdown inside this. In google collaboratory user need not to install anything. They can just import any module by using say "import numpy":

<img width="962" height="396" alt="image" src="https://github.com/user-attachments/assets/8d4c4d58-fd48-48e8-8fde-f77b30df3980" />

Google Collaboratory has different versions of Tensorflow. So to import tensorflow we need to mention the version of the tensorflow. Sow we have to add the following statement first which is %tensorflow (percent tensorflow) 2.x (x=1,2..). You need to write this statement only when you use Google collaboratory:

<img width="1380" height="280" alt="image" src="https://github.com/user-attachments/assets/ac20d758-55d3-499e-bf58-67fbf093de3e" />

Now when we do that we typically imprt tensorflow as an alias name of tf:

<img width="842" height="102" alt="image" src="https://github.com/user-attachments/assets/dbacfc86-27c8-40d9-9c98-edb631c9e93c" />


Time: 41:58