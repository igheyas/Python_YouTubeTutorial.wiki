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
We can see two different objects has been created since both have different id. Now we can assign attribute values (like first name and surname) to two both instances separately and manually:
<img width="792" height="490" alt="image" src="https://github.com/user-attachments/assets/61d0506c-767c-43c1-95c1-76f63537dbd9" />

Verified:

<img width="650" height="442" alt="image" src="https://github.com/user-attachments/assets/6dc02147-4131-4468-944f-9a2e1b8030a8" />

If we add manually instance value like above we do not get much benefit of using class. To setup this things automatically initially  we use init method.
Now inside our class, I will create this special init method:
<img width="494" height="152" alt="image" src="https://github.com/user-attachments/assets/f9f5849e-b937-4a68-8141-6657eaf6f227" />
You can consider init method as initialiser or constructor. init method use instance as argument
By convention we call the instance 'Self'. After self we need to specify what other arguments it needs to access
<img width="856" height="182" alt="image" src="https://github.com/user-attachments/assets/a556bce0-01a4-43a4-b853-b55d8d9d1847" />

We have put first name, last name and pay. Email can be created by first and last name-- so it has not been included. 
<img width="960" height="246" alt="image" src="https://github.com/user-attachments/assets/31dc7c52-cd71-4769-8b7a-85205f97daa2" />
We first give parameter values in parenthesis after self.
Then write
self.first (first is the parameter name)= first (parameter value or arguments)
self.firstname=first (so parameter name and argument can be different, but we sometimes keep the same for the ease of understanding.)

So now when we create the instance, we will put in parentheis--the arguments (i.e., the parameter values of the instance) leaving off self:
Now we can just put the values of parameters to create the instance like the following (order must be the same):
<img width="768" height="128" alt="image" src="https://github.com/user-attachments/assets/5d22c163-5724-4635-b204-0963ff499d5c" />
So when we create instance like above the init method will automatically assign the parameter values for the instance. 
So names, email, pay etc. all are attributes of our class 'Employee'. Now let's assume we want to give some sort of ability for the instance to perform actions.
No we want to add some methods to our class.  Now let's say we want to show the ability to display the full name of our employee. We can do this manually outside the class. 

We can do this outside the class, like the following:
print({},{})--we put two empty curly brackets for two arguments for the first and last name as a placeholder then dot format(emp_1.first, emp_1.last}
<img width="772" height="74" alt="image" src="https://github.com/user-attachments/assets/1f0e489a-1f77-4571-a3af-95cb8cc88fad" />

Verified:

Initialise class like the following:
<img width="690" height="234" alt="image" src="https://github.com/user-attachments/assets/1aedfdc8-e2d1-44c7-a52c-4f147cc1aa98" />

Now we will create a method called 'fullnmame' inside the class that will show the full name of the employee. Method will take only argument 'self' that way all values in init method will be passed to it
then we will put like previous: {}.{},format(self.first,self.last)--here we have replaced instance name (e.g., emp_1, emp_2) by self
<img width="1394" height="354" alt="image" src="https://github.com/user-attachments/assets/2584196b-6338-4389-bc0b-34282a5909c0" />
Now to print the first and last names of employee1
print(emp_1().fullname())

Verified:

<img width="1038" height="564" alt="image" src="https://github.com/user-attachments/assets/01b48739-32aa-4a18-aee9-ff8dae20547c" />
 see if you do not give parenthesis after fullname method like this  print(emp_1.fullname()), you will see the following since it is a method, not an attribute:
<img width="1520" height="588" alt="image" src="https://github.com/user-attachments/assets/a98aabd7-e715-4e84-8f87-81d256c740e9" />

One common mistake, I see when creating a method is forgetting self argument for the instance--let's see below what's happened if we create a method like this: def fullname(): [here we did not write self inside the parenthesis
<img width="1466" height="832" alt="image" src="https://github.com/user-attachments/assets/2ca2495a-319d-4e2a-9b39-edd85aa91493" />
It might be confusing when we call methods like:
print(em_2.fullname())---because here is no self but self is automatically passed, that's why we put self when define method in the class.
Also if you want to call by class. method()--then inside the method--you have to put the instance name: Employer.fullname(emp_2). See the example below:
<img width="1226" height="604" alt="image" src="https://github.com/user-attachments/assets/23116d6e-85b4-4ecf-b709-f9f5fe139687" />
So the following two things do the exact same thing:
<img width="496" height="150" alt="image" src="https://github.com/user-attachments/assets/b45b2396-ca17-4735-ba6a-ffe734e3c72f" />

https://www.youtube.com/watch?v=BJ-VvGyQxho
Python Class Variables

# Source: 
<img width="1484" height="910" alt="image" src="https://github.com/user-attachments/assets/74f6f2e6-d6be-40e4-9675-117370c1a220" />

In this video we will learn Python class inheritence. Inheritance allows use to inherit attributes and methods from the parent class. This is useful because we can create subclasses and get all of the functionality of our parent class and we can overwrite or add completely new functionality without affecting the parent class anyway. So let's go ahead and see an example of this and we'll see why this is useful. So for our object-orented video so far, we've working with this employee class.

<img width="1744" height="750" alt="image" src="https://github.com/user-attachments/assets/6040da67-0050-47c4-9ec5-d98baab3eb3f" />
<img width="1112" height="774" alt="image" src="https://github.com/user-attachments/assets/8ed61d9e-7377-4bfb-a6dd-8a5926b853ac" />
<img width="1134" height="1058" alt="image" src="https://github.com/user-attachments/assets/2bfe6183-b6fc-43c2-91bf-bf11e5aa970b" />
<img width="1036" height="910" alt="image" src="https://github.com/user-attachments/assets/f1bd881a-8234-46d4-b009-ca50eef6757a" />
<img width="842" height="810" alt="image" src="https://github.com/user-attachments/assets/4bd463b4-f040-4ce4-836c-f1d4eadc41df" />
<img width="1046" height="608" alt="image" src="https://github.com/user-attachments/assets/5669a68c-1e73-484b-a3af-cd6204df1af7" />
<img width="1060" height="668" alt="image" src="https://github.com/user-attachments/assets/64ae4181-d889-44b2-ac80-f38f4e431e9e" />
<img width="1124" height="364" alt="image" src="https://github.com/user-attachments/assets/167f1d4b-7f05-499d-85fe-f8b5f556d325" />
