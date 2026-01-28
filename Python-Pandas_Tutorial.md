# Source: https://www.youtube.com/watch?v=2uvysYbKdjM
#Source: https://www.youtube.com/watch?v=2uvysYbKdjM
<img width="1706" height="892" alt="image" src="https://github.com/user-attachments/assets/cd213bd1-ebb7-4bbe-847f-1d547ca26b71" />

import pandas as pd--this will complete the first step.
Now start learning about dataframe which is the main data structure of the python pandas library. 
You can think of dataframe as Table with all sorts of extra functionalities sprinkled on. 
So what is dataframe look like. we can create our own data frame very easily. Here we will create a 2D array with name 'df':
<img width="1086" height="316" alt="image" src="https://github.com/user-attachments/assets/16c750fa-e993-48a0-a26d-c48f9f0fe835" />
To see the first five row--we have type: df.head(). In our example you will see three rows since we have only three rows:
<img width="1204" height="604" alt="image" src="https://github.com/user-attachments/assets/4a40800f-f620-4ba2-a637-f60510511f70" />

I also want to add column name: 
<img width="1400" height="140" alt="image" src="https://github.com/user-attachments/assets/2f5af005-b816-4277-b9b5-5bd007c4555b" />

<img width="1554" height="1024" alt="image" src="https://github.com/user-attachments/assets/92fb3814-91f1-49e2-9e66-163ee9ac87a0" />

Now already we have a few things we can look at. First of all we have header here.

We can just look at first row:
<img width="600" height="344" alt="image" src="https://github.com/user-attachments/assets/5311444c-0a6c-41b5-b195-1b8744e8527c" />

We can look first two rows:
<img width="884" height="448" alt="image" src="https://github.com/user-attachments/assets/65fde264-db7c-48a0-b116-51357e1fedc6" />

I can look at bottom two rows:
<img width="642" height="386" alt="image" src="https://github.com/user-attachments/assets/6efa8f84-16f7-4a03-967f-a44cc9995fd2" />

If I just want to see header, we can write:
<img width="846" height="292" alt="image" src="https://github.com/user-attachments/assets/315e27a0-9ca2-433e-b3f4-13c9db52e73d" />

<img width="442" height="502" alt="image" src="https://github.com/user-attachments/assets/c66d633f-0f73-4f1b-a8eb-b166a95eeb6c" />

first column values are called index. We can access those index values also as follows:
<img width="716" height="256" alt="image" src="https://github.com/user-attachments/assets/312cbb35-df25-44f5-882a-066669e19da6" />

You can also give tolist command to see the index values:
<img width="760" height="286" alt="image" src="https://github.com/user-attachments/assets/41967b8f-34e1-4ffa-a668-9f7356b8cb61" />

We can also give non-numeric index:
<img width="1690" height="210" alt="image" src="https://github.com/user-attachments/assets/9023ce9a-7748-4620-8be6-b90f5328e778" />

<img width="2110" height="826" alt="image" src="https://github.com/user-attachments/assets/d8944f4c-fb5e-43e9-a8af-46c273230fa4" />
We can see index as follows:
<img width="1158" height="318" alt="image" src="https://github.com/user-attachments/assets/795fa01b-7d2b-4a14-b84f-ca864fdae2fa" />
We can type df.info to see the information about our dataframe:
<img width="1656" height="668" alt="image" src="https://github.com/user-attachments/assets/7f4a55a0-c69a-4e65-b014-7b14c32508de" />

<img width="1896" height="728" alt="image" src="https://github.com/user-attachments/assets/529d1af2-640e-4838-954c-2fd94c392e1e" />

We can type df.describe() to see the information about your data
<img width="790" height="756" alt="image" src="https://github.com/user-attachments/assets/47c516da-7f68-4c8b-8373-fe2307a0943e" />

Time: 7:17