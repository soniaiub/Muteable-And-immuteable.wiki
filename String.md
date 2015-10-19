
String Class in JAVA:

The java.lang.String class provides a lot of methods to work on string. These methods perform operations on string such as trimming, concatenating, converting, comparing, replacing strings etc.

Methods of String Class:

Some methods of string class as follows:

-1) toUpperCase() and toLowerCase() method:

The java string toUpperCase() method converts this string into uppercase letter and string toLowerCase() method into lowercase letter.

-2) trim() method:


trim() method eliminates white spaces before and after string.

3)startsWith():

startsWith() method checks if this string starts with given prefix. It returns true if this string starts with given prefix else returns false.

-5)endsWith():

TendsWith() method checks if this string ends with given suffix. It returns true if this string ends with given suffix else returns false.

-6)equals():

equals() method compares the two given strings based on the content of the string. If any character is not matched, it returns false. If all characters are matched, it returns true.

-7)charAt():

charAt() method returns a char value at the given index number. The index number starts from 0.

-8)compareTo():

The java string compareTo() method compares the given string with current string. If first string is greater than second string, it returns positive number.If first string is less than second string, it returns negative number and if first string is equal to second string, it returns 0.

-9)concat():

concat() method combines specified string at the end of this string. It returns combined string.

-10)replace():

replace() method returns a string replacing all the old character to new character.

-11)length():

length() method length of the string. It returns count of total number of characters.

-12)valueOf():

valueOf() method converts different types of values into string.

-13)indexOf():

indexOf() method returns index of given character value.If it is not found, it returns -1. The index counter starts from zero.

-14)replaceAll():

replaceAll() method returns a string replacing all the sequence of characters matching regex and replacement string.

-15)isEmpty():

isEmpty() method checks if this string is empty. It returns true, if length of string is 0 otherwise false.

-16)toCharArray()

-17)intern()

-18)getBytes

Program using some methods:

package stringclass;

import java.lang.String;

public class StringClass {

public static void main(String[] args) {

String s1=" Java Programming";

String s2="OOP Programming";

System.out.println("Simple String:");

System.out.println(s1);

System.out.println("String in Lower case: ");

System.out.println(s1.toLowerCase());

System.out.println("String in Upper case: ");

System.out.println(s1.toUpperCase());

System.out.println("before and after spaces remove from string:");

System.out.println(s1.trim());

System.out.println("Check prefix from start: ");

System.out.println(s1.startsWith(" J"));

System.out.println("check suffix:");

System.out.println(s1.endsWith(s1));

System.out.println("Strings are equal or not:");

System.out.println(s1.equals(s2));

System.out.println("char at:");

System.out.println(s1.charAt(8));

System.out.println("String campare with anothewr string: ");

System.out.println(s1.compareTo(s2));

System.out.println("Strings concat:");

System.out.println(s1.concat(s2));

System.out.println("Tells string length: ");

System.out.println(s1.length());

System.out.println("Replace charcter:");

System.out.println(s1.replace('a','b'));

System.out.println("Replace string/words");

System.out.println(s1.replaceAll(" Java","c++"));

System.out.println("Check Empty or not: ");

System.out.println(s1.isEmpty());

System.out.println("Check index number: ");

System.out.println(s1.indexOf("m"));

}

}

Output:

Java Programming

String in Lower case:

java programming

String in Upper case:

JAVA PROGRAMMING

before and after spaces remove from string:

Java Programming

Check prefix from start:

true

check suffix:

true

Strings are equal or not:

false

char at:

o

String campare with anothewr string:

-47

Strings concat:

Java ProgrammingOOP Programming

Tells string length:

17

Replace charcter:

Jbvb Progrbmming

Replace string/words

c++ Programming

Check Empty or not:

false

Check index number:

12

Q:Difference between mutable and immutable objects?

Immutable Object:

An Immutable object is a kind of object whose state cannot be modified after it is created.
Immutable objects are particularly useful in concurrent applications.Since they cannot change state, they cannot be corrupted by thread interference or observed in an inconsistent state.

A Strategy for Defining Immutable Objects:

Don't provide "setter" methods,methods that modify fields or objects referred to by fields.

Make all fields final and private.

Don't allow subclasses to override methods.

If the instance fields include references to mutable objects, don't allow those objects to be changed:

Example:

class Program {

public static void main(String[] args) {

String str = "HELLO";

System.out.println(str);

str.toLower();

System.out.println(str);
}

}

The output result is:

HELLO HELLO

Mutable Object:

A mutable object which can be modified after it is created. Mutable objects can have their fields changed after construction.

Example:

class Program {

public static void main(String[] args) {

String str = "HELLO";

System.out.println(str);

String str1 = str.toLower();

System.out.println(str1);
}

}

The output result is:

HELLO






Muteable and immutable;;;

Mutable Object:-

Mutable objects have fields that can be changed, immutable objects have no fields that can be changed after the object is created. Mutable objects can have their fields changed after construction.

public class MutableClass {

private int value;

public MutableClass(int aValue) { value = aValue; }

public void setValue(int aValue) { value = aValue; }

public getValue() { return value; }

}

public class ImmutableClass {

private final int value;

public MutableClass(final int aValue) { //The value is set. Now, and forever. value = aValue; }

public final getValue() { return value; }

}

Immutable Objects

An object is considered immutable if its state cannot change after it is constructed. Maximum reliance on immutable objects is widely accepted as a sound strategy for creating simple, reliable code.

final public class ImmutableRGB {

// Values must be between 0 and 255.
final private int red;
final private int green;
final private int blue;
final private String name;

private void check(int red,
                   int green,
                   int blue) {
    if (red < 0 || red > 255
        || green < 0 || green > 255
        || blue < 0 || blue > 255) {
        throw new IllegalArgumentException();
    }
}

public ImmutableRGB(int red,
                    int green,
                    int blue,
                    String name) {
    check(red, green, blue);
    this.red = red;
    this.green = green;
    this.blue = blue;
    this.name = name;
}


public int getRGB() {
    return ((red << 16) | (green << 8) | blue);
}

public String getName() {
    return name;
}

public ImmutableRGB invert() {
    return new ImmutableRGB(255 - red,
                   255 - green,
                   255 - blue,
                   "Inverse of " + name);
}
}
