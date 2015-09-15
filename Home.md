            Welcome to the learning-java wiki!
                  Question no :1  what is object?


             Definition: An object is a software bundle of variables and related methods.

  Object - Objects have states and behaviors.
               

                             Example: A dog has states - color, name, breed as well as behaviors -wagging, barking, eating.
          An object is an instance of a class.

	If you compare the software object with a real world object, they have very similar characteristics.	Software objects also have a state and behavior. A software object's state is stored in fields and ehavior is shown via methods.

	So in software development, methods operate on the internal state of an object and the object-to-object communication is done via methods.

               Question no:2 What Is a Class?

	Class - A class can be defined as a template/blue print that describes the behaviors/states that object of its type support.
    Example:
	
      public class Dog{

	   String breed;
	   int ageC
	   String color;
		   void barking(){
	   }
	   
	   void hungry(){
	   }
	   
	   void sleeping(){
	   }
	}
A class can contain any of the following variable types.**
	Local variables: Variables defined inside methods, constructors or blocks are called local variables. The variable will be declared and initialized within the method and the variable will be destroyed when the method has completed.


	Instance variables: Instance variables are variables within a class but outside any method. These variables are initialized when the class is instantiated. Instance variables can be accessed from inside any method, constructor or blocks of that particular class.


	Class variables: Class variables are variables declared with in a class, outside any method, with the static keyword.


Question no :3 Difference between class and object?

                 The difference between class and object are as follow:-
              An object is an instance of a class
The term ‘object’, however, refers to an actual instance of a class. Every object must belong to a class. Objects are created and eventually destroyed – so they only live in the program for a limited time. While objects are ‘living’ their properties may also be changed signficantly.
Example:-
Suppose we have a class called ‘Animal’. All Animals have bodies and brains – and these could be the attributes of our fictional Animal class. We can also add some methods that would be common to all Animals – like “movement”, because all animals can move.
An instance of the Animal class would be a specific animal – like a lion, a cat, or a zebra. These instances of the Animal class would be called objects. Whereas the Animal class is a general concept, the instances of that class – the lions, cats, etc – take that general concept and create a real instance of it.
That is why programmers define constructors for their classes – so that when someone wants to create an object of the class, they can just pass in the actual properties that they wants the object to have – like what kind of animal it is, the name, the weight, etc.
Objects have a lifespan but classes do not
And, as our Animal example clearly shows, every object has a lifespan associated with it – a cat or zebra can not live forever. And, the properties of those objects can change as well while they ‘live'; if we have a ‘size’ variable defined in the class that would of course change as the cat object grows bigger.
Object versus class summary
So, we can say that whereas a class is a general concept (like an Animal), an object is a very specific embodiment of that class, with a limited lifespan (like a lion, cat, or a zebra). Another way of thinking about the difference between a class and an object is that a class provides a template for something more specific that the programmer has to define, which they will do when creating an object of that class.

Question no :4 Difference between preemptive and non preemptive datatype?


           A primitive data structure is generally a basic structure that is usually built into the language, such as an integer, an array or a linked-list. 

A non-primitive data structure is built out of primitive data structures linked together in meaningful ways, such as a binary search tree, AVL Tree, Hashtable, etc.

 A data type is a classification of data, which can store a specific type of information. Data types are primarily used in computer programming, in which variables are created to store data. Each variable is assigned a data type that determines what type of data the variable may contain.
The term "data type" and "primitive data type" are often used interchangeably. Primitive data types are predefined types of data, which are supported by the programming language.
 For example,integer character and string are all primitive data types. Programmers can use these data types when creating variables in their programs. For example, a programmer may create a variable called "lastname" and define it as a string data type. The variable will then store data as a string of characters.
Non-primitive data types are not defined by the programming language, but are instead created by the programmer. They are sometimes called "reference variables," or "object references," since they reference a memory location, which stores the data. In the java programming language, non-primitive data types are simply called "objects" because they are created, rather than predefined. While an object may contain any type of data, the information referenced by the object may still be stored as a primitive data type.
