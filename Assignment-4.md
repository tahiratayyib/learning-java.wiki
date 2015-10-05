##what is  abstraction ?
A class that is declared with abstract keyword, is known as abstract class in java. It can have abstract and non-abstract methods.
Abstraction is a process of hiding the implementation details and showing only functionality to the user. It shows only important things to the user and hides the internal details for example sending sms, we just type the text and send the message. we don't know the internal processing about the message delivery.
abstract class Bike 
{  

  abstract void run();  

}  
  

class Honda4 extends Bike{  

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