Q#1: What is object in java?
Ans: Object is an instance of a class.An entity that has state and behavior is known as an object e.g. chair, bike, marker, pen, table, car etc. It can be physical or logical (tengible and intengible). The example of integible object is banking system.

An object has three characteristics:

    state: represents data (value) of an object.
    behavior: represents the behavior (functionality) of an object such as deposit, withdraw etc.
    identity: Object identity is typically implemented via a unique ID. The value of the ID is not visible to the external user. But,it is used internally by the JVM to identify each object uniquely.

For Example: Pen is an object. Its name is Reynolds, color is white etc. known as its state. It is used to write, so writing is its behavior.

Q#2: What is class? 
Ans:A class is a group of objects that has common properties. It is a template or blueprint from which objects are created.

A class in java can contain:

    data member
    method
    constructor
    block
    class and interface

Syntax to declare a class:

    class <class_name>{  
        data member;  
        method;  
    }  
Q#3:Difference between class and object in Java?
Ans:     Object:-(1) Object is an instance of a class.
(2) Object is a real world entity such as pen, laptop, mobile, bed, keyboard, mouse, chair etc.
(3) Object is a physical entity.
(4) Object is created through new keyword mainly e.g.
Student s1=new Student();
(5) Object is created many times as per requirement.
(6) Object allocates memory when it is created.
(7) There are many ways to create object in java such as new keyword, newInstance() method, clone() method, factory method and deserialization.
 Class:- (1) Class is a blueprint or template from which objects are created.
(2) Class is a group of similar objects.
(3) Class is a logical entity.
(4) Class is declared using class keyword e.g.
class Student{}
(5) Class is declared once.
(6) Class doesn't allocated memory when it is created.
(7) There is only one way to define class in java using class keyword.
 
Q#4: difference between primitive and non primitive data types in java? 
Ans: Primitive Data Types:-

The Java programming language is statically-typed, which means that all variables must first be declared before they can be used. This involves stating the variable's type and name, as you've already seen:

int gear = 1;

Doing so tells your program that a field named "gear" exists, holds numerical data, and has an initial value of "1". A variable's data type determines the values it may contain, plus the operations that may be performed on it. In addition to int, the Java programming language supports seven other primitive data types. A primitive type is predefined by the language and is named by a reserved keyword. Primitive values do not share state with other primitive values. 
The eight primitive data types supported by the Java programming language are:
	
    boolean
    byte
    short
    char
    int
    long
    float
    double

non-primitive data types:-

Non-primitive data types are not defined by the programming language, but are instead created by the programmer. They are sometimes called "reference variables," or "object references," since they reference a memory location, which stores the data. In the Java programming language, non-primitive data types are simply called "objects" because they are created, rather than predefined.
