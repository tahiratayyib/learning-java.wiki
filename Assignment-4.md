##what is  abstraction ?
A class that is declared with abstract keyword, is known as abstract class in java. It can have abstract and non-abstract methods.
Abstraction is a process of hiding the implementation details and showing only functionality to the user. It shows only important things to the user and hides the internal details for example sending sms, we just type the text and send the message. we don't know the internal processing about the message delivery.

## Example:

abstract class Bike 

{  

  abstract void run();  

}  
  

class Honda4 extends Bike

{  

void run()

{

System.out.println("running safely..");

}  
  
public static void main(String args[])

{  

 Bike obj = new Honda4();  


 obj.run();  

}  

}  
## output
runing safely..
## what is interface?
An interface is a reference type in Java, it is similar to class, it is a collection of abstract methods. A class implements an interface, that's why inheriting the abstract methods of the interface . 
Writing an interface is similar to writing a class. But a class describes the attributes and behaviours of an object. And an interface contains behaviours that a class implements.
An interface is similar to a class in the following ways:
•	An interface can contain any number of methods.

•	An interface is written in a file with a .java extension, with the name of the interface matching the name of the file.

•	The byte code of an interface appears in a .class file.

•	Interfaces appear in packages, and their corresponding bytecode file must be in a directory structure that matches the package name.

However, an interface is different from a class in several ways, including:

•	You cannot instantiate an interface.

•	An interface does not contain any constructors.

•	All of the methods in an interface are abstract.

•	An interface cannot contain instance fields. The only fields that can appear in an interface must be declared both static and final.

•	An interface is not extended by a class; it is implemented by a class.

•	An interface can extend multiple interfaces.

## Example:

public class MammalInt implements Animal

{

   public void eat()

{

      System.out.println("Mammal eats");

   }


   public void travel()

{

      System.out.println("Mammal travels");

   } 

   public int noOfLegs()

{

      return 0;

   }


   public static void main(String args[])

{

      MammalInt m = new MammalInt();

      m.eat();

      m.travel();

   }

} 

## output
ammal eats

ammal travels
