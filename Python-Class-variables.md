Tutorial source: https://www.youtube.com/watch?v=BJ-VvGyQxho
In the previous tutorial, we learn about simple class and how to create instances of that class. We have learned a lot about instance variables which are the data that are unique to each instance. So the instance variables are here which is self.first= first
<img width="1102" height="656" alt="image" src="https://github.com/user-attachments/assets/e2d1f569-0837-4f47-bd3f-32a3306a8d9d" />
For example, in the Employee class we set the first name, last name, email and pay in our init method and those are set for the each instance of the employee that we create and I briefly mentioned class variable in the last video but we didn't go into detail and that's what we will go to learn in this video.
So class variables are the variables that are shared by all instances of the class. So while instance variables can be unique for each instance like our names, email and pay, class variables should be the same for each instance. so if you look here at our Employee class, what kind of data we would like to share among all instances (employees)? There are lots of different ideas that we can come up with, but for this example let's say our company gives annual raises every year. Now the amount can change from year to year but whatever that amount is, it's going to be the same for all employees. 
To create class variable I create a method called apply_raise and remember the method automatically takes 'self' instance argument. then inside the raise method we will say: self.pay= int(self.pay*1.04)
That is 4% raise
if we want to print the pay of employee1 before and after the raise, we can do this using the following code:
<img width="1286" height="846" alt="image" src="https://github.com/user-attachments/assets/e1806232-7191-4028-bd49-38005ae4e899" />
Now it is good to know the raise amount by
emp_1.raise_amount
or
Employee.raise_amount

To do that we have to go to class Employee and inside the class, we have to declare the class variable
raise_amount=1.04

<img width="1210" height="928" alt="image" src="https://github.com/user-attachments/assets/8f7eba56-9b86-4624-a854-1c0d3ad3d27e" />
Now in all methods of the class we need to replace 1.04 by 'raise_amoubt' as following:
<img width="1336" height="1056" alt="image" src="https://github.com/user-attachments/assets/6b924011-8c74-4e76-a479-22417dd1b075" />

If I run the code, we get name error:
<img width="1804" height="1210" alt="image" src="https://github.com/user-attachments/assets/fb2009d3-3c5a-4269-96af-be5a5dccef7f" />
This is because when in the methods we replace 1.04 by raise_amount is a problem, we have to either write Employee.raise_amount (i.e., get the class variable through class) or we can access through instance by self.raise_amount. So inside the class, all those methods use 1.04, we have to replace it either by Employee.raise_amount or by self.raise_amount like the followings: 

# Option 1: Through class:

<img width="1128" height="804" alt="image" src="https://github.com/user-attachments/assets/a15b711c-ba5c-485f-949d-58ba916d9b95" />

Option 2: Through Instance:
<img width="1218" height="804" alt="image" src="https://github.com/user-attachments/assets/05bbb555-2b07-4695-9278-6db16d2c8dbe" />
