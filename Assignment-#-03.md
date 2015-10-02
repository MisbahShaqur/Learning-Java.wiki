**Question:What is java.util?**

**Ans**: Package java.util contains the collection of frame works, legacy collection classes,event mode,date,time facilities, internationalization and miscellaneous utility classes.

**classes of java.util:**


*    Date
*    Scanner
*    Timer
*    Formatter
*    LinkedList
*    HashSet
*    collections
*    Random
*    bitset
*    TimerTask
*    Arrays
*    Objects
*    EventObject

**Scanner class:-**

     The declaration for java.util.Scanner class:-

               public final class Scanner
               extends object
               implements iterator<String>

**Methods of Scanner class:-**

*       nextByte()
*       next()
*       nextLine()
*       nextDouble()
*       nextBoolean()
*       toString()
*       remove()
*       nextBigInteger()
*       nextFloat()
*       nextLong()
*       wait()
*       reset()
*       nextInt()

**Use of Scanner class:-**

           package learningjava;

          import java.util.Scanner; public class LearningJava {

          public static void main(String[] args) {
          Scanner in = new Scanner(System.in);
          int first,second;
          System.out.println("Enter value for  first");
          first=in.nextInt();
          System.out.println("Enter value for  second");
          second=in.nextInt();
          System.out.println("Value of first and second is here");
          System.out.println("first="+first);
          System.out.println("second="+second);
}

}

**Other Packages in Java:-**

   * **java.math:**

It provides classes for mathematical operations i.e BigDecimal and BigInteger.

*  **java.net:**

It provides classes that are implementing for networking applications.


 * **java.sql:**

It provides the API for accessing and processing data stored in a data source (Relational database) using the Java programming language.

* **java.io:**

It provides for system input and output through data streams, serialization and file systems.

  java.applet: 

java.applet provides the classes that are necessary to create an applet and the classes an applet uses to communicate with its applet context.
 * **java.security:**

It provides the classes and interfaces for the security frameworks.
 * **java.text:**

It provides classes and interfaces for handling text, date, time and messaging.
 

 * **java.lang:**

It provides classes that are fundamentals to the design of the java programming language.
    
   



