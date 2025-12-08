Source: https://www.youtube.com/watch?v=00GKzGyWFEs&list=PLo2EIpI_JMQvWfQndUesu0nPBAtZ9gP1o
This course is designed to teach you all Hugging face ecosystem.

Here is the table of Content:
<img width="1768" height="854" alt="image" src="https://github.com/user-attachments/assets/0bf993a8-e0ce-4449-a122-d8f6d7830e3b" />
<img width="1768" height="1014" alt="image" src="https://github.com/user-attachments/assets/66471ea0-2666-461b-95ca-f80950f1e3d2" />

https://www.youtube.com/watch?v=tiZFewofSLM&list=PLo2EIpI_JMQvWfQndUesu0nPBAtZ9gP1o&index=2
<img width="1458" height="806" alt="image" src="https://github.com/user-attachments/assets/2162dc53-8ea3-4f15-89ef-73670d0bce38" />

<img width="1926" height="938" alt="image" src="https://github.com/user-attachments/assets/0fd92aec-59e8-4653-86b5-0cf9f6c68fda" />

Pipeline function is the core function in hugging face containing all necessary function from pre-processing to prediction. 

<img width="1694" height="938" alt="image" src="https://github.com/user-attachments/assets/9da0c35e-0513-4576-b813-5093c2ba0b69" />

<img width="1512" height="1108" alt="image" src="https://github.com/user-attachments/assets/f617bb6a-861e-492e-8ab1-f09e4fb9f432" />
<img width="1592" height="816" alt="image" src="https://github.com/user-attachments/assets/405b2241-0d23-4884-8833-5d96dc2dba29" />

<img width="1206" height="602" alt="image" src="https://github.com/user-attachments/assets/c55731e1-15f3-49f6-968f-993eeb3180d9" />

<img width="1332" height="848" alt="image" src="https://github.com/user-attachments/assets/45be5636-31f6-402e-aeab-851c4bf1c675" />

<img width="1256" height="788" alt="image" src="https://github.com/user-attachments/assets/9d2cb76d-de1c-4c5c-8213-9bf3d2584815" />

<img width="1414" height="1194" alt="image" src="https://github.com/user-attachments/assets/ded22e53-4eaa-41f9-9ca1-f72748ec3349" />

<img width="1420" height="890" alt="image" src="https://github.com/user-attachments/assets/3939061d-f052-4efa-825e-7fb1ca555a37" />

<img width="1636" height="774" alt="image" src="https://github.com/user-attachments/assets/1cd839f0-756d-471c-9584-e47cf534ce8e" />

Let's see first example:

<img width="1536" height="650" alt="image" src="https://github.com/user-attachments/assets/705126a9-fb73-4969-9955-193031d8125b" />

You can pass multiple text in the same pipeline as a batch and the output will be individual results:

<img width="1368" height="766" alt="image" src="https://github.com/user-attachments/assets/d851835f-6890-40eb-a0d3-a906f156d28f" />

Moving onto text generation pipeline:

<img width="1662" height="870" alt="image" src="https://github.com/user-attachments/assets/3321813b-e086-41f1-a765-9192581751e0" />



The output is generated with a bit of randomness every time. You can choose any pre-trained model you want and/or fin-tune for the task:

<img width="1664" height="832" alt="image" src="https://github.com/user-attachments/assets/3de3cd18-2d38-4597-96c8-db0fdb3f779b" />

let's go to the text generation back then:

<img width="1686" height="860" alt="image" src="https://github.com/user-attachments/assets/e48d6562-0bee-408b-b605-58b14c43a465" />

distilgp2 is the lighter version of the gpt2. We can specify several arguments. Maximum length of the generated text and the number of sentences we want to generate.

The fill-mask pipeline is the pretraining objective of  BERT which is the guess the value of masked word. In this case we ask two most possible values of the masked word based on computational models

<img width="1498" height="788" alt="image" src="https://github.com/user-attachments/assets/71f743cb-df51-4125-a870-25fac3bd80fe" />



Another task the transformer performs is classifying each word of a sentence instead of the system as a whole. One example of this us the Named entity recognition (NER) which is the task of identifying entities such as persons, organisations or locations in a sentence. Here a model correctly identifies a person 'Sylvan', an organisation (Hugging Face) and a location (Brooklyn).

<img width="1646" height="808" alt="image" src="https://github.com/user-attachments/assets/b463fbce-ad84-4219-b511-86cde42a892e" />

Another task of transformer is questions and answering. 

<img width="1554" height="844" alt="image" src="https://github.com/user-attachments/assets/0ff906f1-03a7-4559-a852-f9c9c26d5e00" />
Proving the context and question, the model with identify the span of the text in the context containing answer. 

Finally the last task is translation:

<img width="1554" height="808" alt="image" src="https://github.com/user-attachments/assets/2c1cd9ee-2e5c-4295-9225-4a1742b724c4" />

Where we use a French-English model found on the model hub to get English  version of our input text. 

<img width="1328" height="896" alt="image" src="https://github.com/user-attachments/assets/89e92a23-e15b-4e6a-920c-f68274468a70" />

Here is a brief summary of all the task:

<img width="800" height="632" alt="image" src="https://github.com/user-attachments/assets/948b6a7d-15f8-43d1-bcbf-18a4676b44c1" />


Source: https://www.youtube.com/watch?v=ftWlj4FBHTg&list=PLo2EIpI_JMQvWfQndUesu0nPBAtZ9gP1o&index=3

<img width="1418" height="504" alt="image" src="https://github.com/user-attachments/assets/7abc5d94-f788-43f2-8de0-7be1b5c862d3" />

<img width="1930" height="1170" alt="image" src="https://github.com/user-attachments/assets/a980c492-6d45-4aab-8cf5-21bc65db8819" />

So is it true or when it is true:

<img width="1784" height="1030" alt="image" src="https://github.com/user-attachments/assets/f85f8444-f92c-4a69-8ccd-0dee8662f65b" />

<img width="1584" height="1024" alt="image" src="https://github.com/user-attachments/assets/79e5a313-e3a7-41a5-840e-94ab4bd61366" />

<img width="1792" height="1056" alt="image" src="https://github.com/user-attachments/assets/70568717-40bf-4884-b619-5b7de5045b2b" />

Time: 2:18