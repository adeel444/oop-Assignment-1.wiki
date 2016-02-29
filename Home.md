##  Adeel Ahmad.   Roll No:45

###  Q:1 What is Class in Java?
### INTRODUCTION TO JAVA CLASSES. A class is nothing but a blueprint or a template for creating different objects which defines its properties and behaviors. Java class objects exhibit the properties and behaviors defined by its class. A class can contain fields and methods to describe the behavior of an object.
### Example:
### public class Dog{
###    String breed;
###    int ageC
###    String color;

###    void barking(){
###    }
###    
###    void hungry(){
###    }
###    
###    void sleeping(){
###    }
### }
### Q:NO 2 what is difference between local and class variables?
### A class can contain any of the following variable types.
### •	Local variables: Variables defined inside methods, constructors or blocks are called local variables. The variable will be declared and initialized within the method and the variable will be destroyed when the method has completed.
### •	Class variables: Class variables are variables declared with in a class, outside any method, with the static keyword.
### A class can have any number of methods to access the value of various kinds of methods. In the above example, barking(), hungry() and sleeping() are methods.
### Q No:3 Constructors:
### When discussing about classes, one of the most important sub topic would be constructors. Every class has a constructor. If we do not explicitly write a constructor for a class the Java compiler builds a default constructor for that class.
### Each time a new object is created, at least one constructor will be invoked. The main rule of constructors is that they should have the same name as the class. A class can have more than one constructor.
### public class Puppy{
###    public Puppy(){
###    }

###    public Puppy(String name){
###       // This constructor has one parameter, name.
###    }
### }
### Creating an Object:
### As mentioned previously, a class provides the blueprints for objects. So basically an object is created from a class. In Java, the new key word is used to create new objects.
### There are three steps when creating an object from a class:
### •	Declaration: A variable declaration with a variable name with an object type.
### •	Instantiation: The 'new' key word is used to create the object.
### •	Initialization: The 'new' keyword is followed by a call to a constructor. This call initializes the new object.


### Q NO:4 What is java access modifier? 
### There are two types of modifiers in java: access modifiers and non-access modifiers.
### The access modifiers in java specifies accessibility (scope) of a data member, method, constructor or class.
### There are 4 types of java access modifiers:
### 1.	private
### 2.	default
### 3.	protected
### 4.	public
### There are many non-access modifiers such as static, abstract, synchronized, native, volatile, transient etc. Here, we will learn access modifiers.
### 1) Private access modifier
### The private access modifier is accessible only within class.

### 2) Default access modifier
### If you don't use any modifier, it is treated as default by default. The default modifier is accessible only within package.
### 3) Protected access modifier
### The protected access modifier is accessible within package and outside the package but through inheritance only.
### The protected access modifier can be applied on the data member, method and constructor. It can't be applied on the class….
### 4) Public access modifier
### The public access modifier is accessible everywhere. It has the widest scope among all other modifiers.



