**Question:What are mutable objects and immutable objects?**

**ANS:immutable objects....**
                             An Immutable object is a kind of object whose state cannot be modified after it is created. This is as opposed to a mutable object, which can be modified after it is created.

In Java, objects are referred by references. If an object is known to be immutable, the object reference can be shared. For example, Boolean, Byte, Character, Double, Float, Integer, Long, Short, and String are immutable classes in Java, but the class StringBuffer is a mutable object in addition to the immutable String.

class Program {
  public static void main(String[] args) {
    String str = "HELLO";
    System.out.println(str);
    str.toLower();
    System.out.println(str);
  }
}


From the above example, the toLower() method does not impact on the original content in str. What happens is that a new String object "hello" is constructed. The toLower() method returns the new constructed String object's reference. Let's modify the above code:

class Program {
  public static void main(String[] args) {
    String str = "HELLO";
    System.out.println(str);
    String str1 = str.toLower();
    System.out.println(str1);
  }

The str1 references a new String object that contains "hello". The String object's method never affects the data the String object contains, excluding the constructor.