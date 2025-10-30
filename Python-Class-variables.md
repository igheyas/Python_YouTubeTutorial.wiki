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

<img width="1320" height="990" alt="image" src="https://github.com/user-attachments/assets/25e5e9fd-b58d-4bab-916e-cd9a441ee9c8" />

From the last three print statement, we can see that we can access class variable both from class and from instances.
<img width="2032" height="1170" alt="image" src="https://github.com/user-attachments/assets/2961ed18-3aa5-4dde-8837-445c07c64bda" />

See above, through __dict__--we can see what is inside the class and each instance. You can see amount_raise is inside class.

<img width="1546" height="1096" alt="image" src="https://github.com/user-attachments/assets/fa3e1b56-1892-4546-a52b-df00b0be3275" />

Now you can see how we can easily change raise_amount from class.

<img width="1582" height="1108" alt="image" src="https://github.com/user-attachments/assets/769a25d7-c758-4202-a431-a43968c0ff26" />

Now see what would happen if we just change raise amount from an instance, then only that instance's raise_amount would change.
<img width="2034" height="990" alt="image" src="https://github.com/user-attachments/assets/4f7973e3-f231-4a00-90d9-0dcbc18cbdb3" />

Now see once you access class variable raise_amount through an instance, under that instance you can then see raise_amount value of that instance.
emp_2.raise_amount--increases the emp_3's raise_amount, not the classes raise_amount.
Now let's suppose we want estimate the total number of employees. We can do that by declaring a class variable "num_of_emps" and setting it to zero and every time when an instace is created, its value is incremented by 1. Since init method is run when an istace is created, we will place the following in init method:
Employee.num_of_emps +=1
<img width="1854" height="982" alt="image" src="https://github.com/user-attachments/assets/14225bf5-aace-4b8b-a822-6e27eb52ed77" />
<img width="1380" height="1056" alt="image" src="https://github.com/user-attachments/assets/b6473dbc-f81e-4f5c-a62c-a0655d0a52ac" />

now if we print(Employee.num_of_emp)--we can see 2 since it has two instances.
<img width="1652" height="1050" alt="image" src="https://github.com/user-attachments/assets/feeac85e-2632-4d88-8f94-d0fdedf97180" />
If we prints num_of_emps before creating emp_1 and emp_2 instances, I'll see 0.
Now hopefully you understand now better class variables and instance variables.
like class variables, there are class methos which may be static methods and also class methods. we'll look at the differences in the next video.
Source of the next video: https://www.youtube.com/watch?v=BJ-VvGyQxho