## Class
Look around yourself and stop for a moment to think. What do you see?  - -
A room, with furniture, a window, pc, some lamps, phone, cables. Look outside: sky, clouds, blue, road, people. And as crazy as it is, but all of them have one thing in common- they're all objects.
All clouds share a range of min/max height, a color of a clouds gives away a chance to rain.. A person has a name, age, gender, height, weight... A vehicle can be a car or a plane or a bicycle, it has a brand, it can be for land for water or sky. All of those are objects of their own categories, which define what they are and what they can do. Such a category is called a class.
So a class is like a factory for same kind of objects, which encapsulates 2 things: properties and methods of that kind.
A class is defined writing an access modifier, class keyword and a name of the class, like this:
```cs
public class Person
{
}
```
Then within the scope of the class you can write methods, properties and fields:
```cs
public class Person
{
  string name;
  int age;
  float weight;
  float height;
  Gender gender;
}
```
We just wrote some fields for a person class. Fields are variables of a function. 
Note that I wrote Gender as a type. Should it be a class? If we care about a gender only at a level of knowing if it's a she or he, then we don't have to write a class. We can simply write some labels for category. And for that case, enum is perfect. It would be like this:
enum Gender {male, female}. Enum starts from 0, but you can override it's index by assigning a value to it.
Now what does a person do? Work(), Eat(); Sleep(float time), Talk(string message)
Let's add one!
```cs
public class Person
{
  string name;
  int age;
  float weight;
  float height;
  Gender gender;

public void Talk(string message) 
{
  Console.WriteLine(message) ;
} 
private void Eat() 
{ 
Talk("Oom noomnoom") ;
} 
void Work() 
{
Talk("Is it 5 pm already?");
} 
private Sleep(float time) 
{
  while(time > 0)
{
Talk("Zzzz...") ;
float timeItTookForZzz = 1;
time-= TimeItTookForZzz;
}
} 
} 
```
The important thing to note here is private and public. Private means that a method or field is visible only inside the scope of a class and it won't be accessible on the outside. Note that by default access modifier is private. Also, remember that in C# code cannot float. It will always be within a type scope (class or strut).
Usually we do not access fields directly. It is done through setters and getters. A property is a special "variable" inside a class which defines the two. A property is not a variable by itself, it uses an already existing field.
```cs
public class Person
{
  string name;
  public string Name
{
set
{name = value;} 
get
{return name;} 
} 
  int age;
public int Age
{
set{age=value;)} 
get{return age;} 
} 
  float weight;
public float Weight
{
set{weight = value;} 
get{return weight;} 
} 
 public float Height{set;get} 

  public Gender Gender1;
//the rest of code
}
```
Note the pattern, that Property usually has the same name as the field it refers to, except capitalised. Fields are usually privates, properties are usually public. Also note property Weight and Height.
Height has essentially the same structure, except that {set;get} is like a shortcut of what we wrote for other properties with referencing a private field. Also note, that under the hood it generates a field as well, but you don't see it. Gender remained as field, except now it's public.
The good thing about setters and getters is that they can do more than that. With ease, you could add validation while setting element, you could restrict setting to being public, getting to private. and many more. Imagine if you had your program for a long time and you get name of a person hundreds of times. Imagine if your client would want every name to be capitalised when you get it. But when you use it privately, it should still be non capitalised. What would you do if you didn't make setters and getters? Would you change the name hundreds in times in every place to be capitalised? That would be a pain. Instead you could add something to your getter and return a capitalised name there. That way it would be consistent
Now that we have a class, we can start making objects! To create you call a new keyword of that class:
```cs
var baby1 = new Person() ;
```
This assign a reference (just like in array) and sets default values (0, ",..).
Then you can set values of fields by using properties:
```cs
baby1. Name =" Timmy";
baby1. Gender1= Gender.Male; // use of enum
```
You call a method of a class like this:
```cs
baby1.Talk("My first words!") ;
```
Now the question is- how does new Person() work?
By writing new, you call a constructor. A constructor is a special method, which sets default values for a new object. Every class has one. When you don't write our own constructor, it has a default empty constructor. What if we wanted all Person s to be Timmy by default? Let's do that!
```cs
public class Person
{
//.. 
public string Name{set;get;} 
public Person() 
{
Name = "Timmy" ;
Age = 0;
} 

public Person(string name, int age, float height, float weight, Gender Gender1) 
{
Name = name;
Age = age;
Height = height;
Weight = weight;
this.Gender1 = Gender1;
} 
//.. 
}
```
In this example we made two constructors: default and parameterised. Default constructor specified what will be the initial values for a newly created object, if we pass no arguments to the constructor. The second constructor works a lot like a method, except with a single goal in mind--set initial values of an object. Note "this" keyword. It means that you're referring to this instance of a Person class (to itself). In this case, the purpose of this is to know if we assign a value to Gender parameter or to Gender property. This.Gender = Gender means that we set property Gender to be equal to para gender. So to sumarrise: a class is like a factory of objects. A class encapsulates what an object is and what it can do. A field is a variable inside a class. A property is a getter/setter for a field. A method is a function of a class. Constructor is a special method of a class which creates instances of that class and assigns initial values. Every class has an empty constructor if you didnt write one. Constructors without parameters are called default, with- parameterised.
Note that a method requires an instance to be called from an object, but sometimes we can call it from class itself.