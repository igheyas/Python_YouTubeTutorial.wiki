Tutorial Source: https://www.youtube.com/watch?v=ZDa-Z5JzLYM

In this video--we will learn creating simple classes:
When I say method, I mean a function associated with a class. Class gives us opportunity to repeat/reuse code. When we say attribute, we mean the data of each class.
Let's suppose we have an application for a company. We want to represent each individual employee. 
Each individual employee will have specific attributes and methods.
For example each individual employee will have a name, email address, a pay and also actions that they can perform.
So it would be nice to create a class as a blueprint to create each employee, so we do not have to create manually each time from scratch. 
# So let's create a simple employee class. 
So create a class is as simple as saying
"class Employee:" if we just leave it like this, python will give error massage.
So if we want to keep it empty for a time being, we have to write pass in the next line---then python will understand it is empty class at the moment:
<img width="974" height="520" alt="image" src="https://github.com/user-attachments/assets/7da16cee-e8b9-4ea6-9cdd-90fa6c1f54de" />

Verified:
<img width="698" height="232" alt="image" src="https://github.com/user-attachments/assets/acc61a1b-ce4b-4073-8e7c-59cc44c005f6" />
So we have created an Employee class with no attributes or methods.
Now I want to stop here to explain the difference between a class and an instance of a class. 
So our class is basically a blueprint for creating instances and each unique employee created by that class will be an instance of that class. 

For example, if we say:
emp_1= Employee()
emp_2=Employee()
<img width="450" height="170" alt="image" src="https://github.com/user-attachments/assets/fa89a75a-8389-41aa-a527-5256b2a2c690" />

then emp_1 and emp_2 will be two instances of the class Employee.

Verified:
<img width="704" height="318" alt="image" src="https://github.com/user-attachments/assets/51d05895-7bb2-4fda-b53e-6e4afc1bae9c" />
Instance variable contains data that is unique to each variable.

Now if I print both instances or objects
<img width="870" height="382" alt="image" src="https://github.com/user-attachments/assets/65c32748-6bf1-4aca-b2c2-5afe178749e1" />

