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

So we have our convolution layer and fully connected layer defined. 

The fully connected layers 5 by 5 by 16 is defined previously --I am showing it again:
<img width="1168" height="144" alt="image" src="https://github.com/user-attachments/assets/6189aa4b-6f11-41d4-a8a4-c9347693da39" />
<img width="508" height="104" alt="image" src="https://github.com/user-attachments/assets/e25ff59f-6525-4354-abf7-0acbfa5a7275" />
The above 120 neurons are just sort of arbitrary, we are going to 120 here. 
In second fc2, we took first layer 120 outputs as inputs and put output something like 84. we are just moving down outputs to decrease it. 

Then in fc3 we start with 84 inputs and move down outputs to 10. outputs of three fully connected layers are arbitrary 120,84 and 10--just play around a bit to get something you like.We have made the output of fc3 layer is 10 because we have 10 classes in our dataset here.
Now we have convolution layers and fully connected layer defined.
Now we need a forward function. when you are in neural networks you need a forward function to pushing things data forward.
So we will line up two def. 
So we will have a forward function and we are passing self and X:
<img width="700" height="384" alt="image" src="https://github.com/user-attachments/assets/f58032de-e865-46ca-805f-ea0899dcc7dc" />
 In last video we called X:
<img width="1256" height="722" alt="image" src="https://github.com/user-attachments/assets/06bb3366-f894-4121-a5d8-300aaa86059f" />

Remember the following in guy in last video:
<img width="1024" height="104" alt="image" src="https://github.com/user-attachments/assets/c3166f09-8f0e-402c-82b1-820a99bde0f8" />
so our following will be:
<img width="538" height="138" alt="image" src="https://github.com/user-attachments/assets/164bf4e1-2fc5-403a-a74b-26181c38423a" />
so our above will be:
<img width="534" height="122" alt="image" src="https://github.com/user-attachments/assets/a0249643-5777-4cfb-9270-0c859d1e8969" />

Then we add pooling layer
<img width="412" height="346" alt="image" src="https://github.com/user-attachments/assets/579b43da-4430-4794-9bbf-6753d487999a" />

To see where we get the following remember the last video
<img width="460" height="76" alt="image" src="https://github.com/user-attachments/assets/86a4bb1f-937b-4d47-a6ec-33530ca5782b" />

Rememer in last video--we did the samething right here

<img width="828" height="146" alt="image" src="https://github.com/user-attachments/assets/608e2b1a-e4d6-4a0f-9d27-11781f5e5a4d" />

<img width="854" height="518" alt="image" src="https://github.com/user-attachments/assets/79435463-bfb9-412e-bfdc-9ff015b2970c" />
So the above was first pass. Then we have second pass. Remember we have two pooling layers here
<img width="742" height="272" alt="image" src="https://github.com/user-attachments/assets/1217c578-cdc7-4470-b785-97e248193f87" />

One we do all this things, we need flatten things

<img width="714" height="458" alt="image" src="https://github.com/user-attachments/assets/aeac7d0e-039d-40e0-98c8-d1c544cb0cab" />

<img width="1062" height="516" alt="image" src="https://github.com/user-attachments/assets/52a93449-3887-42c1-b62d-80ae958ac450" />

See above to see where we get 16x5x5: we see above, maybe in another video --we saw in places:
The first place:
<img width="476" height="84" alt="image" src="https://github.com/user-attachments/assets/b60ed246-75a5-4399-b5c8-07a7a6b0ce33" />

Second place
<img width="1156" height="188" alt="image" src="https://github.com/user-attachments/assets/6df7dec1-6e92-4083-b552-085b53c96234" />
 So we have first pairs of convolution & pooling layers, then we have second pair of convolution & pooling layer and now we need to put the first three layers of fully connected layers:
So we will define:
<img width="348" height="118" alt="image" src="https://github.com/user-attachments/assets/d0808880-ca74-45c1-8f71-31b30570f8e5" />

which we defined right here (you will find it previously):
<img width="548" height="82" alt="image" src="https://github.com/user-attachments/assets/dfd36004-04a5-40e7-a8b7-d8b46fa99902" />
Now that's first fully connected here. Adding second fully connected layer:
<img width="446" height="156" alt="image" src="https://github.com/user-attachments/assets/72768421-8e19-401e-910d-b31ee4f0b484" />
Adding third fully connected layer:
<img width="456" height="164" alt="image" src="https://github.com/user-attachments/assets/e228fb41-572a-43aa-9f2f-d5ba946526b9" />

We're not doing relu because this is the last layer:
<img width="378" height="142" alt="image" src="https://github.com/user-attachments/assets/9fb27293-6a32-469e-b4b2-1676c385e141" />

Now we want to return here as:
<img width="1030" height="286" alt="image" src="https://github.com/user-attachments/assets/7f6268dc-9bed-487b-ad9f-a99f998d2303" />
# Now we want create an instance of our model and we want to set as
<img width="630" height="158" alt="image" src="https://github.com/user-attachments/assets/b7bdeed0-a771-4526-a78f-7e65222c7fc7" />

First line is only to produce the same result everytime we run it. You can use 41 or any other number
See what is our class:
<img width="522" height="80" alt="image" src="https://github.com/user-attachments/assets/551af2b9-cdc9-42fc-94f8-6888eaea50ea" />

Now we just need to run this:
<img width="1292" height="772" alt="image" src="https://github.com/user-attachments/assets/a1d63091-95ff-4905-aa2f-83f5897088ab" />

If there is no error, you should get something like the following:
<img width="1182" height="248" alt="image" src="https://github.com/user-attachments/assets/68edd701-fe5a-4ac7-81fd-971fc686d94d" />
 Now finally to move to the training of the guy here

<img width="984" height="176" alt="image" src="https://github.com/user-attachments/assets/eee4081f-a490-44c7-a5b4-d1d4ca4ac28b" />

Here we have defined loss function as cross entropy function, we also specified optimiser Adam, model parameters and learning rate

<img width="1204" height="138" alt="image" src="https://github.com/user-attachments/assets/a1c6f0f0-f06f-4b74-8426-d71815adeb6b" />

It says smaller learning rate, longer it will take to train.
Now run the code.
In next video we will see how to train the networks:

# Pytorch 17
Source:https://www.youtube.com/watch?v=dGLPvNhjs4U&list=PLCC34OHNcOtpcgR9LEYSdi9r7XIbpkpK1&index=17

<img width="1378" height="1236" alt="image" src="https://github.com/user-attachments/assets/f88b5c7c-7007-4135-8948-b6e5dea21100" />

In this video, we will learn how to train and test a CNN model in pytorch.

In last video we have defined our CNN model:
<img width="1024" height="712" alt="image" src="https://github.com/user-attachments/assets/6e981db2-b368-4203-b1dc-680f4739eadd" />
In this video, we will train and test this guy.
Let's import time to track how much training time is required
<img width="1090" height="342" alt="image" src="https://github.com/user-attachments/assets/a0ac0cb9-f281-4a39-ad0b-9a02e34d9f4b" />

Time is just a basic Python Library:
<img width="1140" height="308" alt="image" src="https://github.com/user-attachments/assets/ac62985a-e72c-4179-821e-42fb9f15a31e" />
<img width="908" height="358" alt="image" src="https://github.com/user-attachments/assets/a1bf7607-7d96-4883-873a-c8ee41fade4b" />
<img width="1140" height="552" alt="image" src="https://github.com/user-attachments/assets/6490eb8a-36d6-4e95-b461-f1d9e3cf6fa2" />
<img width="892" height="560" alt="image" src="https://github.com/user-attachments/assets/a820b7d9-009c-4bd4-84d5-ef823aea0cbe" />
<img width="758" height="666" alt="image" src="https://github.com/user-attachments/assets/87093290-8034-4328-a5f5-de91efc2a191" />
trn_corr=0
Here we will see how many correct prediction in training set.

QQQQQQQQQQQQQQQQQQQQQQQQQQQQ
<img width="1112" height="662" alt="image" src="https://github.com/user-attachments/assets/c8644d2f-12de-4758-b713-ef52fad101e4" />
<img width="528" height="494" alt="image" src="https://github.com/user-attachments/assets/027358d5-d52d-4813-a094-cd02ee948490" />
<img width="954" height="568" alt="image" src="https://github.com/user-attachments/assets/b684c403-b9fd-4679-8ea0-ff9bcba6f14b" />
Here b=batch
<img width="808" height="164" alt="image" src="https://github.com/user-attachments/assets/575a700b-85bd-4884-b2f1-25338c808ee4" />
Remember we created our training loader
<img width="1176" height="204" alt="image" src="https://github.com/user-attachments/assets/01b035c2-085e-4aaa-bf0e-b2c22f9cb51c" />

Now we will create forward function:
<img width="466" height="134" alt="image" src="https://github.com/user-attachments/assets/a10d8a63-3b25-4498-9e8d-174dc90b7db5" />

See in last video, we created X:
<img width="1186" height="248" alt="image" src="https://github.com/user-attachments/assets/8ebdafed-b483-41ae-91c7-ea60704805b3" />
 Then it was lower case x, now it is Upper case X:
<img width="1196" height="526" alt="image" src="https://github.com/user-attachments/assets/0ad0f18a-f11a-459e-a6fb-a958af0df3e9" />

Remember this guy from the last video:
<img width="1108" height="126" alt="image" src="https://github.com/user-attachments/assets/961f2ac0-6bce-4ae8-8de5-312fe9b9a703" />

#####
Now again back to the current coding:
<img width="878" height="492" alt="image" src="https://github.com/user-attachments/assets/ff1603df-fd96-4f84-a004-f65808fc5f54" />

Remember in the last video, we did the same thing:
<img width="846" height="162" alt="image" src="https://github.com/user-attachments/assets/78ccdabd-b296-4bcd-a95c-ad763643c479" />
<img width="1166" height="630" alt="image" src="https://github.com/user-attachments/assets/9eed2ca2-f3c8-4292-bceb-aec3811fe17f" />
<img width="950" height="252" alt="image" src="https://github.com/user-attachments/assets/bfa1b1d2-9cd3-4cd3-94a8-724a50557fc9" />
<img width="1292" height="622" alt="image" src="https://github.com/user-attachments/assets/117ddc8e-09cc-4b05-a6b4-f941dbc0e653" />
<img width="1230" height="464" alt="image" src="https://github.com/user-attachments/assets/f2810db1-3996-41ca-bfb9-8bbfacc01674" />
<img width="1204" height="752" alt="image" src="https://github.com/user-attachments/assets/277f4b3f-5313-4a10-b01d-a9f4c9d4c685" />

If actual==predicted=1, then sum all those 1s
<img width="1208" height="522" alt="image" src="https://github.com/user-attachments/assets/3bf53fa4-8255-48fa-820a-86ae80856161" />
<img width="1236" height="576" alt="image" src="https://github.com/user-attachments/assets/f9effcf4-43e8-4254-98bb-7cdda562b5c2" />
<img width="1224" height="698" alt="image" src="https://github.com/user-attachments/assets/6b8c2462-8791-4d16-8aa0-8b5b473370c0" />

Now let's go with when batch modulated 600 is zero

<img width="1228" height="846" alt="image" src="https://github.com/user-attachments/assets/fecc7f55-d7ac-4a98-94aa-63b36d147af4" />

print sth in the screen just sth to look at:
<img width="372" height="124" alt="image" src="https://github.com/user-attachments/assets/766bafa9-d35a-4157-8894-15f4d13aac8d" />

i have come from here:
<img width="306" height="96" alt="image" src="https://github.com/user-attachments/assets/172cb5ca-5b9f-4ebb-83e3-43c7933decca" />

Now again in the continuation of code:
We want to know in which epoch we are:
<img width="386" height="180" alt="image" src="https://github.com/user-attachments/assets/82c9e0e3-e20a-4dda-9883-39ca6d923774" />

We also want to know, which batch we are:
<img width="1112" height="340" alt="image" src="https://github.com/user-attachments/assets/08674ddc-3db7-4af1-9587-0eedad0733b1" />

Remember where we got b:
continuation of the code:
<img width="1126" height="320" alt="image" src="https://github.com/user-attachments/assets/49774909-368c-414c-927d-bf167b7b9a54" />

what else we want:

We also want to track loss--so that will be our loss.item()
<img width="1126" height="584" alt="image" src="https://github.com/user-attachments/assets/2e6094a7-fec0-478c-acc1-a4547221bb00" />

and that should do it:
<img width="1162" height="438" alt="image" src="https://github.com/user-attachments/assets/293dbcb4-6111-402f-8640-6f89f34007c9" />

Now to append our variable:
<img width="1024" height="422" alt="image" src="https://github.com/user-attachments/assets/65f0e27e-4773-4ef2-91e8-eeb3f0432407" />

We also want to append:
<img width="1186" height="566" alt="image" src="https://github.com/user-attachments/assets/42d27186-5d34-411f-90fb-50da79c98ee3" />

So that's why we started these:
<img width="426" height="176" alt="image" src="https://github.com/user-attachments/assets/27785f8b-31ee-4db6-b997-e162d0fa3ad4" />

Time: 10:51