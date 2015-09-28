#
***
## ## What are Modifiers in Java?

Modifiers are keywords that you add to these definations to change their meanings . The java language has a wide variety of modifiers, A variable or method declared without any access control modifier is available to any other class in the same package.
TWO are the following:
 1. Access MOdifiers 
2 Non access Modifiers


# Access Modifiers:
Java provides a number of access modifiers to set access levels for classes, variables, methods and constructors. The four access levels are :

    
    Default : Default has scope only inside the same package
    Public : Public scope is visible everywhere
    Protected : Protected has scope within the package and all sub classes
    Private : Private has scope only within the classes




## Non_ Access Modifiers 
Non-access modifiers do not change the accessibility of variables and methods, but they do provide them special properties. Non-access modifiers are of 5 types,

    Final
    Static
    Transient
    Synchronized
    Volatile

# The **static **modifier for creating class methods and variables.
#  The **final** modifier for finalizing the implementations of classes, methods, and variables.
 # When an instance variable is declared as **transient**, then its value doesn't persist when an object is serialized.
# When a method is **synchronized** it can be accessed by only one thread at a time. We will discuss it in detail in Thread.

# **Volatile modifier **tells the compiler that the volatile variable can be changed unexpectedly by other parts of your program. Volatile variables are used in case of multithreading program.




### # Constructors in Java

A constructor is a bit of code that allows you to create objects from a class. You call the constructor by using the keyword new, followed by the name of the class, followed by any necessary parameters. For example, if you have a Dog class, you can create new objects of this type by saying new Dog().
class Dog extends Animal {
    String name;
    String breed;
  
    // first constructor
    public Dog(String s) {
        name = s;
        breed = "unknown";
    }
 
    // second constructor
    public Dog(String name, String breed) {
        this.name = name;
        this.breed = breed;
    }
}















