Scikit learn 
Source: https://www.youtube.com/watch?v=0B5eIE_1vpU
Scikit learn (Saikit learn) is a machine learning library with amazing ecosystem of plugins. 
Let's first discuss what we will discuss in this tutorial.
First we will discuss some high level topic about scikit learn:

<img width="1420" height="944" alt="image" src="https://github.com/user-attachments/assets/fb04e5fe-25c7-49cc-bc1d-f72d83b7d979" />

This is mainly to make you appreciate the machine learning pipeline.

We will also try to explain you why machine learning is still hard in practice.

<img width="1264" height="812" alt="image" src="https://github.com/user-attachments/assets/4cb7a2a1-8fad-4cfd-898c-cb7c7d96edb2" />

After that we will talk about the preprocessing tool. You can use scikit learn to model but the performance of the model mainly depends on how the data is pre-processed. 

Next if you want to judge a model you also need to quantify its quality.

<img width="1442" height="968" alt="image" src="https://github.com/user-attachments/assets/5e3be9c9-08e1-4ea1-9969-85882a5c2142" />

So in this stage we will discuss the metrics scikit learn offers for quality assessment and also how to make custom-made metrics for particular purposes. 

After that we will talk about Meta estimator:
<img width="1396" height="1026" alt="image" src="https://github.com/user-attachments/assets/4257a29e-5d10-4a6a-902b-a569cd6e3f05" />

The idea is you sometime wants to preprocess your data. 

<img width="1170" height="892" alt="image" src="https://github.com/user-attachments/assets/57ba403a-582f-4d61-82f9-e0bf4eb1ec12" />

In order to explain this we need to discuss meta estimator. 

Then we will discuss the libraries integrate with scikit learn to make the machine learning a little more human. 

<img width="1226" height="880" alt="image" src="https://github.com/user-attachments/assets/4fcafe1b-f3e8-45c8-a8fd-193fe79d0981" />

Human-learn is created by the tutor of this video:

<img width="1198" height="836" alt="image" src="https://github.com/user-attachments/assets/d433689c-a43d-4a58-ace1-5e307e599937" />

<img width="1712" height="954" alt="image" src="https://github.com/user-attachments/assets/8e3ee874-83d3-4c90-89a5-1206c9fb099c" />

Scikit learn is possibly the most used machine learning tool in the world.

<img width="1712" height="954" alt="image" src="https://github.com/user-attachments/assets/c316b569-82fe-45b8-a76d-b5f53d4a4d39" />

<img width="1760" height="964" alt="image" src="https://github.com/user-attachments/assets/b29f9156-4801-446d-9874-88c974c6f7da" />

In this tutorial I will explain how to use scikit learn for prediction. 

In this tutorial, we will use 0.23 version of the Scikit learn. 
If you are in jupyter notebook, you can use the following command to install this particular version of scikit-learn:

<img width="1238" height="626" alt="image" src="https://github.com/user-attachments/assets/23f4e66b-be49-4e27-8ec7-2ede359ccd30" />

You need to see all the videos to understand scikit learn, not only the first few. Also this tutorial series will only give you an overview of Scikit-learn--it is a fast growing tool.

The general flow in scikit learn is:

<img width="1584" height="422" alt="image" src="https://github.com/user-attachments/assets/70079fda-965b-47cd-87a0-9d97b1cb4f1a" />

<img width="1690" height="844" alt="image" src="https://github.com/user-attachments/assets/8e7b0301-79c4-4eb1-bd77-7ed14e9f9e4e" />

We split the datasets into: 1)X=inputs and y=targets.
In this tutorial we will works with house price prediction

<img width="1612" height="884" alt="image" src="https://github.com/user-attachments/assets/9bf04982-6829-491a-92db-51f6426a4435" />

<img width="1618" height="1010" alt="image" src="https://github.com/user-attachments/assets/e78b727a-7660-4445-a1c8-373ffd51c39a" />

Now we will go back to our notebook

<img width="1294" height="744" alt="image" src="https://github.com/user-attachments/assets/3163a884-a275-4a08-8980-c624af78b957" />

I can now see whole lot of datasets in our disposal when we put the above command

<img width="1646" height="702" alt="image" src="https://github.com/user-attachments/assets/311ce20e-2747-4742-9d89-d295f3eb5874" />

We will load boston dataset. If we type load_boston, it will give me a dictionary.

However if we set return_X_Y parameter true, this will give me two arrays out:

<img width="1344" height="812" alt="image" src="https://github.com/user-attachments/assets/892b52e7-8049-4b3a-870d-995f9db988cd" />

One array (2nd array--y) is house prices and the first array contains house properties

We can type "x,y=..."

<img width="682" height="102" alt="image" src="https://github.com/user-attachments/assets/2ef29649-0501-4125-9a7b-2def53ffd8d6" />

We have our x,y --that we can use inside out scikit learn mode.

<img width="1044" height="574" alt="image" src="https://github.com/user-attachments/assets/9e06f148-665d-4f14-b65e-dd5398fda9aa" />

<img width="2058" height="1076" alt="image" src="https://github.com/user-attachments/assets/39bad3b3-d340-4853-990e-5cb38146ec85" />

Our next step will be develop a model inside scikit learn framework. Conceptually it is important to explain what is model.

<img width="2010" height="1002" alt="image" src="https://github.com/user-attachments/assets/b2f73257-1d37-46b6-9603-fe855134f8da" />
Model learn from data. I Scikit learn therefore two phases: In phase 1, we create the model and 2nd phase we train the model with data. Model is an object. During learn X,Y values are sent to fit function.

<img width="1808" height="1122" alt="image" src="https://github.com/user-attachments/assets/5f06afbe-8209-4fd1-9036-549448ad17d8" />
Model needs to go through these two phases for prediction. Now let's see code.

https://jobs.surrey.ac.uk/Vacancy.aspx?ref=055625

We will use K-nearest neighbour model for this:
<img width="1148" height="158" alt="image" src="https://github.com/user-attachments/assets/740392f2-761e-410b-9c9d-40ee4f8a8668" />

This is found in neighbours sub-modile of Scikit learn. 

Now we will create a variable called 'Mod' which will have model object
<img width="614" height="134" alt="image" src="https://github.com/user-attachments/assets/b0bb6c99-1610-4692-92ff-26fb5e2d0e79" />

We haven't trained the model with data yet. Now if we tell the model to predict:
<img width="366" height="80" alt="image" src="https://github.com/user-attachments/assets/0f46971d-a9af-4ee6-b7af-a0a895ec6903" />

Then model will give error:
<img width="1314" height="396" alt="image" src="https://github.com/user-attachments/assets/3d1f564f-7301-41d3-a50d-e0bc5c850d0f" />
However, if we ask to model to fit itself with X and Y--we get the following:
<img width="648" height="244" alt="image" src="https://github.com/user-attachments/assets/7973890b-fa3a-4538-9007-726a06362b28" />

Now if I tell the model to predict, it can do so:

<img width="1480" height="786" alt="image" src="https://github.com/user-attachments/assets/e0ce31dd-2427-4412-8370-807715d14716" />

I want to say we can use another model from scikit learn for example linear model:
<img width="966" height="124" alt="image" src="https://github.com/user-attachments/assets/5537ea44-d549-4432-8ddc-a4cfd02d032e" />

Although these models work pretty differently, the beauty of scikit model is that API is almost same--we have to just change the model name:
<img width="728" height="116" alt="image" src="https://github.com/user-attachments/assets/f76b79d4-e770-40d5-8e4b-b9b5efd60a13" />

Now I can run all the cells, we will get the prediction although prediction will be different since the model is different:

<img width="1468" height="724" alt="image" src="https://github.com/user-attachments/assets/ce99e132-4862-4956-95da-68e89a141833" />

for all algorithms APIs are same--dot predict, dot fit--which makes scikit learn very nice to use.

Now let's go back to the k-nearest model:

<img width="1076" height="406" alt="image" src="https://github.com/user-attachments/assets/4671e057-5bb7-4a6a-9df6-9fcb6f6b02fd" />

We got an array of prediction and an array of original values.
So we have two values. We will now make a scatter plot: predicted value on X axis and the target value of y-axis:

<img width="1274" height="698" alt="image" src="https://github.com/user-attachments/assets/1e29ae3a-34f4-4f89-9878-d4f4b383382b" />

By seeing this we get an impression how the model is doing:

<img width="1408" height="746" alt="image" src="https://github.com/user-attachments/assets/c0f1ac16-792e-4334-a8e8-ff47706668b7" />

In the high level this is our machine learning model:

<img width="1910" height="996" alt="image" src="https://github.com/user-attachments/assets/f0e4125c-bcce-43d1-82c1-df978d1072a9" />

Still data going to the model and we get a prediction eventually.
But we need to rethink what is a model actually. Maybe before input (X) going to the model we need to do some preprocessing first. 

We can scale of normalise/scale model features:
<img width="2038" height="1144" alt="image" src="https://github.com/user-attachments/assets/e2691292-3468-4b9b-8b98-1e57003dd4c9" />

Before we said KNN is model. Maybe now we can expand that idea including data preprocessing into the model as well:
<img width="1984" height="1170" alt="image" src="https://github.com/user-attachments/assets/81575271-7dff-4d28-9992-a4906fef4d3a" />
Everything inside the box is model --if preprocessing improves the performance--we should include it inside the model.
So the model pipeline includes preprocessing, fit(x,y) and predict(x,y). This is important because this preprocessing step also need to learn from data. This gives us a nice overview. 

Now we will implement this in jupyter notebook.
To do this, we have to import preprocessing submodule from shlearn and from their we will import standard scaler:
<img width="1198" height="286" alt="image" src="https://github.com/user-attachments/assets/f8948e75-7b23-400d-b7ac-ffdef150cb75" />
I will also import pipeline object, this will update preprocessing steps after executing the previous one.
<img width="1156" height="224" alt="image" src="https://github.com/user-attachments/assets/d158e73a-9c8b-4779-8f92-6ec89b354ba6" />

Time: -16:19
