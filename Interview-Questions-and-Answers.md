*Abstract vs. Interface*
* An abstract method is a method that is declared without an implementation, e.g.:
`abstract void moveTo(double deltaX, double deltaY);`
* Interfaces can have only abstract methods. Abstract classes can have abstract and non-abstract methods.
* An abstract class can provide the implementation of the interface. An interface can't provide the implementation of abstract class. 
* Interface: "implements", abstract class: "extends"
* An interface can extend another Java interface only. An abstract class can extend another Java class and implement multiple Java interfaces.
* For an abstract class, there eventually has to be a subclass that actually implements the abstract method

```
abstract class Shape  
{ 
    // declare fields 
    String objectName = " "; 
      
    Shape(String name) 
    { 
        this.objectName = name; 
    } 
      
    // declare non-abstract methods 
    // it has default implementation 
    public void moveTo(int x, int y) 
    { 
        System.out.println(this.objectName + " " + "has been moved to"
                                   + " x = " + x + " and y = " + y); 
    } 
      
    // abstract methods which will be 
    // implemented by its subclass(es) 
    abstract public double area(); 
    abstract public void draw(); 
} 
  
class Rectangle extends Shape  
{ 
    int length, width; 
      
    // constructor 
    Rectangle(int length, int width, String name) 
    { 
        super(name); 
        this.length = length; 
        this.width = width; 
    } 
      
    @Override
    public void draw()  
    { 
        System.out.println("Rectangle has been drawn ");  
    } 
      
    @Override
    public double area()  
    { 
        return (double)(length*width); 
    } 
}  
  
class Circle extends Shape 
{ 
      
    double pi = 3.14; 
    int radius; 
      
    //constructor 
    Circle(int radius, String name) 
    { 
          
        super(name); 
        this.radius = radius; 
    } 
      
    @Override
    public void draw() 
    { 
        System.out.println("Circle has been drawn ");  
    } 
      
    @Override
    public double area()  
    { 
        return (double)((pi*radius*radius)/2); 
    } 
} 
```

```
interface Shape 
{ 
    // abstract method 
    void draw(); 
    double area(); 
} 
  
class Rectangle implements Shape  
{ 
    int length, width; 
      
    // constructor 
    Rectangle(int length, int width) 
    { 
        this.length = length; 
        this.width = width; 
    } 
      
    @Override
    public void draw()  
    { 
        System.out.println("Rectangle has been drawn ");  
    } 
      
    @Override
    public double area()  
    { 
        return (double)(length*width); 
    } 
}  
  
class Circle implements Shape  
{ 
      
    double pi = 3.14; 
    int radius; 
      
    //constructor 
    Circle(int radius) 
    { 
          
        this.radius = radius; 
    } 
      
    @Override
    public void draw()  
    { 
        System.out.println("Circle has been drawn ");  
    } 
      
    @Override
    public double area()  
    { 
          
        return (double)((pi*radius*radius)/2); 
    } 
      
} 
```

Consider using abstract classes if any of these statements apply to your situation:
* You want to share code among several closely related classes.
* You want to declare non-static or non-final fields. This enables you to define methods that can access and modify the state of the object to which they belong.

Consider using interfaces if any of these statements apply to your situation:
* You expect that unrelated classes would implement your interface. For example, the interfaces Comparable and Cloneable are implemented by many unrelated classes.
* You want to specify the behavior of a particular data type, but not concerned about who implements its behavior.
* You want to take advantage of multiple inheritance of type.

* You can't extend two different classes at the same time. Rather, use a single class to extend from, and implement multiple interfaces at once to include additional functionality. (Because it would not know which abstract class parent's implementation to use if there were conflicts)

**Static vs Final**

A `static` variable means there is only one copy of the variable in memory. Static fields are fields that do not belong to any particular instance of a class.
A static variable is still a variable (can change).
A static method can be called as ClassName.staticMethodName() - does not need an instance of ClassName().

The `final` keyword just means the value can't be changed. Without final, any object can change the value of the variable.

**Polymorphism**

```
public interface Vegetarian{}
public class Animal{}
public class Deer extends Animal implements Vegetarian{}
```

Now, the Deer class is considered to be polymorphic since this has multiple inheritance. Following are true for the above examples −


A Deer IS-A Animal
A Deer IS-A Vegetarian
A Deer IS-A Deer

