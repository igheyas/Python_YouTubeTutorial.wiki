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

'count' will tell us number of items in each column. It might be useful to see data side by side to describe information:
<img width="842" height="986" alt="image" src="https://github.com/user-attachments/assets/ea24dc5b-c3c1-4f6d-92a6-f870dd913c86" />
You can also use 'unique' function to fine unique values.
<img width="786" height="448" alt="image" src="https://github.com/user-attachments/assets/dfb52060-a22c-484b-980f-756a42475b95" />
It will show the number of unique values in each column.
Sometimes it is also useful to specify certain column and find the unique values of that column. 
<img width="624" height="180" alt="image" src="https://github.com/user-attachments/assets/12db23dd-370b-4403-b233-1dc3fd0efad9" />
<img width="602" height="276" alt="image" src="https://github.com/user-attachments/assets/117d47e8-f407-4d9a-85a0-8e1f1c7942d0" />

We can also use '.shape':
<img width="534" height="174" alt="image" src="https://github.com/user-attachments/assets/9ffc201f-d952-4d23-a3b6-8aae4f4006f5" />
which gives the shape of our dataframe:
<img width="1898" height="496" alt="image" src="https://github.com/user-attachments/assets/c53cc2da-e69b-4484-be7d-4799928a55d5" />
If we change the dataframe, a bit:
<img width="2142" height="566" alt="image" src="https://github.com/user-attachments/assets/e94c53d6-a6b6-491a-81a2-a27af642e6a6" />
 It has 4 rows and 3 columns.
info() shows the memory impact:
<img width="1066" height="686" alt="image" src="https://github.com/user-attachments/assets/3b9369d5-c219-4467-8997-57405f23eb96" />

'size' shows total number of items:
<img width="884" height="710" alt="image" src="https://github.com/user-attachments/assets/3d13276c-e6a9-47c1-8aae-e512ec1cc7d0" />
 Defining dataframe manually like this is one way to do things:
<img width="1806" height="262" alt="image" src="https://github.com/user-attachments/assets/1aa700c3-ac5e-4740-9211-e3920d2897ed" />

But in real world, we are going to loading dataframe from files

In this video, we will analyse 'Olympic dataset' using pandas.
We have two folders: data and warm-up data:
<img width="1516" height="1184" alt="image" src="https://github.com/user-attachments/assets/c7b9e5cf-325f-405b-a7b8-475e380e1063" />
coffee.csv file contains the following information:
<img width="1196" height="948" alt="image" src="https://github.com/user-attachments/assets/c344d1b9-21bf-44dc-85ed-d55f36f030dc" />
We can load coffee.csv file inside the folder: 'warmup-data' as follows:
<img width="1444" height="516" alt="image" src="https://github.com/user-attachments/assets/79ce9700-a57a-4544-9feb-c15334136913" />

If we type. coffee.head(), we see the following:
<img width="1170" height="606" alt="image" src="https://github.com/user-attachments/assets/00623cc2-35e9-4dd0-9bef-4b144f66cdab" />

One thing you can do if you do not download the file locally, you can go to the repository and click to warmup data:
<img width="1640" height="1040" alt="image" src="https://github.com/user-attachments/assets/10c3a15b-9a19-465e-8ab5-cc2c09313578" />

<img width="1512" height="1058" alt="image" src="https://github.com/user-attachments/assets/93ccb156-dab6-4b60-8838-5f112e012a0b" />

You can click to coffee.csv:
<img width="1336" height="1098" alt="image" src="https://github.com/user-attachments/assets/0f4f8813-7ade-4b2f-b52e-1e4215d08e2c" />

You can see the sample right there,
<img width="2058" height="936" alt="image" src="https://github.com/user-attachments/assets/ab884666-146b-4130-a110-19fb0d4ee95e" />

but what we can do is click on 'Raw':
<img width="2124" height="876" alt="image" src="https://github.com/user-attachments/assets/28fe8752-46ef-4f67-91f8-a15440d918a3" />
 You can copy this URL:
<img width="2036" height="766" alt="image" src="https://github.com/user-attachments/assets/fb7b34d6-c19e-4a2f-867b-97fd2820a7ff" />
 and pasted within this quote:
<img width="1462" height="970" alt="image" src="https://github.com/user-attachments/assets/8af6c9c7-3af7-47e8-95be-3aede8d5e7b0" />

<img width="2138" height="446" alt="image" src="https://github.com/user-attachments/assets/b8186900-c3b8-4f5d-8d8b-78bf775bcb91" />

Now in this tutorial we will focus on loaded file from internal download:
<img width="1326" height="892" alt="image" src="https://github.com/user-attachments/assets/729110fc-1f1a-4a2b-ba7f-6d92ffe76b99" />

csv --is the most popular file format, but it is not always the best file format depending on your use case. One thing of csv is that they are readable. 

<img width="2074" height="962" alt="image" src="https://github.com/user-attachments/assets/1aaa71bf-ba4f-4b27-8d07-8fcf9f0ef166" />

You can look at the big csv file and understand what's going on within it:
<img width="1402" height="1182" alt="image" src="https://github.com/user-attachments/assets/0aff0d18-7b08-48bb-8998-b15fb0407562" />

But csv file is quite big. There are other file types that we can use

<img width="1622" height="1010" alt="image" src="https://github.com/user-attachments/assets/1e3e5015-50bf-4203-8889-21dac342da46" />

We can feather file format which is 12.2 MB for the same exact data:
<img width="1626" height="956" alt="image" src="https://github.com/user-attachments/assets/9d93f653-d112-415a-8f05-925afbcaead2" />

paraquet format is popular which is only 4.47 MB for the same exact data:
<img width="1736" height="788" alt="image" src="https://github.com/user-attachments/assets/e11667e7-39e1-445f-bc09-643167787e2f" />


Time: 11:05