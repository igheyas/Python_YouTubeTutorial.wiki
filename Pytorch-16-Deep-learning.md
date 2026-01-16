Source: https://www.youtube.com/watch?v=r6yRAxDpamQ&list=PLCC34OHNcOtpcgR9LEYSdi9r7XIbpkpK1&index=16

Now we will build convolutional models with python and pytorch.

First we will define our model convolutionalNetwork class it will inherit nn.module

Here we defined our convolutional Network class:

<img width="742" height="192" alt="image" src="https://github.com/user-attachments/assets/81bb1d57-287c-4f27-8d1c-ab6522fba9c5" />

Now add convolutional layer definition:
<img width="618" height="186" alt="image" src="https://github.com/user-attachments/assets/5b71aff7-1136-43af-a604-2330acbc4427" />

Now we will define two convolutional layers:

<img width="898" height="222" alt="image" src="https://github.com/user-attachments/assets/842c8019-b68f-448d-9eed-e814f83ab4fb" />
First element is input, second element is output, third element is kernel and 4th element is stride length in conv1. In cov2 6 outputs become 6 inputs.

We also need a fully connected layer or more

We've seen the following for many timesL
<img width="1096" height="622" alt="image" src="https://github.com/user-attachments/assets/d5bf325c-e386-4a8c-af62-a4fa2ab8de88" />

We flatten the inputs and then we have fully connected layer(s) --just like regular neural networks.. 

<img width="706" height="140" alt="image" src="https://github.com/user-attachments/assets/45e79cc2-5266-4e97-b8a4-32f6995f6a0c" />

<img width="1186" height="412" alt="image" src="https://github.com/user-attachments/assets/c21f04cd-b78a-4099-91a0-eeea76721620" />


Time: 4:08
