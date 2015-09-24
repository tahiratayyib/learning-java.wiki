QUESTION:1 WHAT IS MODIFIER IN JAVA ?
    
Modifiers are keywords that you add to those definitions to change their meanings.
To use a modifier, you include its keyword in the definition of a class, method, or variable.
ther are to types of modifiers  are as follow
 
         i) Access Control Modifiers:
Java provides a number of access modifiers to set access levels for classes, variables, methods and constructors. The four access levels are:

1)Visible to the package, the default. No modifiers are needed.

2)Visible to the class only (private).

3)Visible to the world (public).

4)Visible to the package and all subclasses (protected).

ii) Non Access Modifiers:
Java provides a number of non-access modifiers to achieve many other functionality.

1)The static modifier for creating class methods and variables

2)The final modifier for finalizing the implementations of classes, methods, and variables.

3)The abstract modifier for creating abstract classes and methods.

4)The synchronized and volatile modifiers, which are used for threads.

          QUSTEION: WHAT IS CONSTRUCTOR IN JAVA ?

 Constructor methods take the same name as the class. Add the following constructor to your StudentResults class:-
Rules for creating java constructor

There are basically two rules defined for the constructor.

1)Constructor name must be same as its class name
2)Constructor must have no explicit return type
Types of java constructors:- 

There are two types of constructors:

             1) Default constructor (no-arg constructor)
                        2)Parameterized constructor
         i)JAVA DEFAULT CONSTRUCTOR:
              A constructor that have no parameter is known as default constructor.
           Syntax of default constructor:


Example of default constructor


class Bike1
{  
     Bike1()
 {
         System.out.println("Bike is created");
 }  
       public static void main(String args[])
{  
Bike1 b=new Bike1(); 
 
 }
  
}  

Output:

Bike is created
                         
 ii) PARAMETERIZES CONSTRUCTOR:- 
            Parameterized constructor is used to provide different values to the distinct objects.
Example of parameterized constructor


class Student4{  
    int id;  
    String name;  
      
    Student4(int i,String n){  
    id = i;  
    name = n;  
    }  
    void display(){
System.out.println(id+" "+name);}  
   
    public static void main(String args[]){  
    Student4 s1 = new Student4(111,"Karan");  
    Student4 s2 = new Student4(222,"Aryan");  
    s1.display();  
    s2.display();  
   }  
}  