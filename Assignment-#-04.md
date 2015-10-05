**Abstract class in Java**

       A class that is declared with abstract keyword is known as abstract class in java. It can have 

       abstract and non abstract methods.A Java abstract class is a class cannot create new instances of an

     abstract class. The purpose of an abstract class is to function as a base for subclasses.

**Abstraction in Java**

      Abstraction is a process of hiding the implementation details and showing only functionality to the  user.

      Another way, it shows only important things to the user and hides the internal details. 


**Ways to achieve Abstraction**

   There are two ways to achieve abstraction in java....

   *  Abstract class (0 to 100%)
   *  Interface (100%)

**Example abstract class**

    abstract class A{}  

**Abstract method**

     A method that is declared as abstract and does not have implementation is known as abstract method.
**Example abstract method**....

    abstract void printStatus();  //no body and abstract  

**Example of abstract class that has abstract method**

In this example, Bike the abstract class that contains only one abstract method run. It implementation is provided by the Honda class.

    abstract class Bike{  
      abstract void run();  
    }  
      
    class Honda4 extends Bike{  
    void run(){System.out.println("running safely..");}  
      
    public static void main(String args[]){  
     Bike obj = new Honda4();  
     obj.run();  
    }  

**Interface in Java....**

          An interface in java is a blueprint of a class. It has static constants and abstract methods only.
       interface in java is a mechanism to achieve fully abstraction.
       It is used to achieve fully abstraction and multiple inheritance in Java. It cannot be instantiated  just like abstract class.

**Why use Java interface..?**

    There are mainly three reasons to use interface. 


  * It is used to achieve fully abstraction.
*   By interface, we can support the functionality of multiple inheritance.
*   It can be used to achieve loose coupling.

 **Example of Java interface...**
In this example, Printable interface have only one method, its implementation is provided in the A class.

    interface printable{  
    void print();  
    }  
      
    class A6 implements printable{  
    public void print(){System.out.println("Hello");}  
      
    public static void main(String args[]){  
    A6 obj = new A6();  
    obj.print();  
     }  
    }  


  


