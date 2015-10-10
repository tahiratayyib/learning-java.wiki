## What is string?
 In java, string is an immutable object which means it is constant and can cannot be changed once it has been created. In string  perform function such as char charAt ,int compareTo,length(),replace(),replace All() etc.

## Method in string

### String trim()

Returns a copy of the string, with leading and trailing whitespace omitted.

###  String toUpperCase()

Converts all of the characters in this String to upper case using the rules of the default locale.

### string toLowerCase()

Converts all of the characters in this String to lower case using the rules of the default locale.


### ## startsWith()

This  method checks if this string starts with given prefix. It returns true if this string starts with given prefix else returns false.

### endsWith():

This method checks if this string ends with given suffix. It returns true if this string ends with given suffix else returns false.

### equals():

This  method compares the two given string. If any character is not matched, it returns false. If all characters are matched, it returns true.

### charAt():

This method returns a char value at the given index number. The index number starts from 0.

### compareTo():

This method compares the given string with current string. If first string is greater than second string, it returns positive number.If first string is less than second string, it returns negative number and if first string is equal to second string, it returns 0.

### concat():

This  method combines the two string .

### replace():

This method returns a string replacing all the old character to new character.

### length():

This  method determine the length of the string. It returns count of total number of characters.

## Examples are as follow:-

class StringsExamples{



public static void main(String arg[])
{

String str1="hello pakistan";

String str2="pakistan";

StringsExamples obj= new StringsExamples();


System.out.println("String compare ");

System.out.println(str1.compareTo(str2));


}


String strUpper = str1.toUpperCase();

  System.out.println("Original String: " + str1);

  System.out.println("String changed to upper case: "+ strUpper);

  
}

}`

##What is mutable and immuteable? 

 An Immutable object is a kind of object whose state cannot be modified after it is created.
In Java, objects are referred by references. If an object is known to be immutable, the object reference can be shared. For example, Boolean, Byte, Character, Double, Float, Integer, Long, Short, and String are immutable classes in Java, but the class StringBuffer is a mutable object in addition to the immutable String.
## Example

class Program 
{ 
public static void main(String[] args)

 {

 String str = "HELLO";

 System.out.println(str); 

str.toLower(); 

System.out.println(str);

 }

 }

## mutable

 An mutable object is a kind of object whose state can be modified after it is created.  
     adjective changeable, changing, variable, flexible, uncertain, volatile, inconsistent and undependable.

##Example:
 
class Program
 
{

 public static void main(String[] args)

 { 

String str = "HELLO"; 

System.out.println(str);

 String str1 = str.toLower(); 

System.out.println(str1);

 }