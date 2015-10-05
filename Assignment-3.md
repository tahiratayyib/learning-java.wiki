**java.util.scanner**

A Scanner breaks the input into tokens using a delimiter pattern, which by default matches whitespace. The result is taht the tokens may then  converted into values of different types using the various next methods.

The different mathod of class scanner are as follows:-

1) Void close()

2) Patteran delimeter()

3) Boolean hasNext()

4) Boolean hasNext(Pattern pattern)

5)Boolean hasNextBigDecimal()

6) Local local()

7) String next()

8) BigDecimal nextBigDecimal()

9) Byte nextByte()

10) String nextLine()

**java lang**

Java.util package contains the classes that are fundamental to the design of the Java programming language.

**java.io**

Provides for system input and output through data streams, serialization and the file system.

**java.awt**

The java.awt package provides classes for AWT api such as 
TextField, Label, TextArea, RadioButton, CheckBox, Choice, List etc.

**java.math**

The class Math contains methods for performing basic numeric operations such as the elementary exponential, logarithm and square root. 

**java.applet**

 A Java applet is a small application which is written in Java and delivered to users in the form of bytecode.

**java.sql**

Provides the API for accessing and processing data stored in a data source (usually a relational database) using the Java programming language.

## What is garbage collector?

The garbage collector is a program which runs on the Java Virtual Machine which gets rid of objects which are not being used by a Java application anymore. It is a form of automatic memory management.

When a typical Java application is running, it is creating new objects, such as Strings and Files, but after a certain time, those objects are not used anymore. For example, take a look at the following code:

for (File f : files)

 {

    String s = f.getName();

}

In the above code, the String s is being created on each iteration of the for loop. This means that in every iteration, a little bit of memory is being allocated to make a String object.