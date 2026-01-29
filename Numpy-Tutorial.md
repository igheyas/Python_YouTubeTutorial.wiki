Source: https://www.youtube.com/watch?v=gnKbAAVUzro&list=PLCC34OHNcOtpalASMlX2HHdsLNipyyhbK
Numpy is a special type of array. 
Let's create a list:
<img width="666" height="554" alt="image" src="https://github.com/user-attachments/assets/1641b548-df6d-4e7a-9161-df5ccff3ed59" />

To print the first item of the list:
<img width="610" height="302" alt="image" src="https://github.com/user-attachments/assets/3ad6ea63-167a-4f6b-9a4d-432c302da0fc" />
When we run this, we can see the attached:
<img width="878" height="620" alt="image" src="https://github.com/user-attachments/assets/c602887b-be5b-42b5-9f06-72c61598a01b" />
List can have problems with large datasets. This is because list can have various data types. its elements can  be another list, character, number, boolean data.
<img width="858" height="372" alt="image" src="https://github.com/user-attachments/assets/87cae0ec-c561-4324-974c-ca4003db5309" />

<img width="822" height="332" alt="image" src="https://github.com/user-attachments/assets/ac5a4cd6-ee7e-47cf-b6da-ed376f389f08" />

If we print list2, we can have the following:
<img width="1398" height="1148" alt="image" src="https://github.com/user-attachments/assets/c371b942-1cb3-4250-b254-659ab53e06ad" />

List is computationally expensive since it can have various types of data. 
Hence in machine learning we use something called Numpy array which is basically a special type of List. But it is more powerful. 

So let's import numpy. The convention is to import numpy as np
<img width="448" height="120" alt="image" src="https://github.com/user-attachments/assets/5cd184b0-3b9e-4c2e-9b25-da437f3e4880" />
Couple things needs to be in mind. All elements in numpy array must be same data type. 

Now let's create an Numpy array. Here np because we have imported numpy as np
<img width="728" height="294" alt="image" src="https://github.com/user-attachments/assets/5ddceeae-f372-425e-9d42-a8c03eb45a01" />
You can create it lot's of different way. You can create as follows:
<img width="846" height="140" alt="image" src="https://github.com/user-attachments/assets/c570a5ab-e703-4791-b8c4-2497749d7e51" />
 
when we run it:
<img width="882" height="448" alt="image" src="https://github.com/user-attachments/assets/408f0ebf-27b8-4964-b8c2-c7f5b424c5a3" />
 Numpy array is just a list which is more powerful with lots of mathematical functionality. In the remaining part of video, we will just familiarise ourselves with that.

First of all we can see the shape of our array: It will basically tell us the number of elements in our array.
<img width="1070" height="792" alt="image" src="https://github.com/user-attachments/assets/3f3c6780-0a0f-4367-8db0-d1cae5516b98" />

If we type:

```python
print(np1.shape)
```
<img width="682" height="574" alt="image" src="https://github.com/user-attachments/assets/3b349702-a68b-40fa-a6b0-496a0281ba7a" />
<img width="844" height="430" alt="image" src="https://github.com/user-attachments/assets/f2784e08-fd22-44be-a99e-6114641c36ba" />
<img width="510" height="148" alt="image" src="https://github.com/user-attachments/assets/e675879a-6eeb-4a23-8875-fca488eb7e6a" />
<img width="502" height="176" alt="image" src="https://github.com/user-attachments/assets/fd46d36c-c6ff-4b21-ad34-8da35464b9c8" />
<img width="682" height="616" alt="image" src="https://github.com/user-attachments/assets/f26471e4-d540-4442-850e-7cdd94e7ad69" />

We get the same numpy array with 10 items in it.
Time: 7:06