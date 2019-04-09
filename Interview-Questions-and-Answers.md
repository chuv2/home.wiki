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