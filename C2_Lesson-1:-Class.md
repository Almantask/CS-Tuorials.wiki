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
