## Inheritance
I travel by bus, car, bycicle or plane. Bus, car, bycicle and plane are all classes. Do they have anything in common?
They are meant to be used for traveling or transporting. They share common properties, such as speed, max speed, color, amount of seats, etc..
In other words, they share properties of a vehicle. Vehicle is a class just like them. Except that this class is a generalisation of them all- a parent class.
So let's define those classes:
```cs
enum BicycleType{Mountain, BMX} 
class Bicycle
{
  public BicycleType Type{set;get;} 
  public bool IsAdjustableSeat{set;get;} 
}

enum Fuel{petrol, diesel} 
class Car
{
  public bool IsAutomatic{set;get;} 
  public Fuel FueledBy{get;set;} 
  public float KmDriven{get;set;} 
}

class Vehicle
{
  public string Brand{set;get;} 
  public float CurrentSpeed{set;get} 
  public float MaxSpeed{set;get;} 
  public int MaxPassengers{set;get;} 
} 

So without inheritance, we would need to duplicate the code of Vehicle inside both Bicycle and Car. With the help of inheritance, properties and methods, which are public or protected, get shared to those, who inherit it. So if we wanted to share Vehicle properties in the other 2 class, we would need to inherit it. Inheritance in c# is done through ":" sign. It goes like this:
class Bicycle:Vehicle
{
// bicycle specifics
} 
class Car:Vehicle
{
// car specifics
}
```
Inheritance can be multi level. Imagine if we had a class SpecialCar. And that class would be a child of a normal car. Like this:
```cs
class SpecialCar:Car
{
  public string[] SpecialThings{set;get;} 
}
```
So a special car would have everything that a normal car has, as long as it is public or protected and everything that a vehicle has, as long as it is public. Note that I didn't include protected in things which will be inherited by SpecialCar from Vehicle class. It's because protected is a special access modifier, which essentially means private, but also let's you inherit the private property or method.
This concludes lesson 3
Lesson 4: **interface**
How often do we sign papers or agree to some sort of deals? The moment we agree to something like that, we are bound by rules that we agreed upon. In programming, you can enforce such contracts too. It's called an interface.
An interface is a contract for your class. It tells what your class should do, without telling it how to do it. It wraps your class into a black box and gives it a name. interface has same access modifier as a class. It has a keyword interface. After that you write a name for your interface(it is preferred that interfaces start with letter I). Inside its' scope you define what it does, without saying how. So let's write our first interface!
```cs
public interface IFighter
{
   public void Fight(IFighter target) ;
   public void PrintStatus();
}
```
So we just defined IFighter interface. It does 2 things: 
Fight(IFighter fighter) - fights another fighter
and
Status() - prints status of a fighter.
Both of methods are a black box to us. We know that a fighter can do that. How does it do it? Who knows? A class does. We use an interface just like inheriting a class. A class which inherits an interface has to implement the methods that interface defines.
```cs
class Soldier:IFighter
{
  // Soldier specifics... 
public void Fight(IFighter fighter) 
{
  Console.WriteLine("Hurt fighter");
  fighter.PrintStatus();
} 

public void PrintStatus() 
{
  Console.WriteLine("OK") ;
} 
}

class Criminal:IFighter
{
  // Criminal specifics... 
public void Fight(IFighter fighter) 
{q5
  Console.WriteLine("");
  fighter.PrintStatus();
} 

public void PrintStatus() 
{
  Console.WriteLine("Cheating on") ;
} 
}
```
So we defined two classes: Criminal, Solder which both implement the IFighter interface, specifying how each of them fight and how they say their status. Note that unlike a class, we can implement multiple interfaces. You can inherit a class and implement an interface at the same time. 
```cs
interface ILucky
{
  public bool WasILucky() ;
}

public class Gambler: Person, ILucky, IFighter
{
public void Fight(IFighter fighter) 
{
// implement fight
} 

public void Status() 
{
  //Implement status 
} 

public bool WasILucky() 
{
// implement WasILucky() 
} 

// some details on gambler
}
```
The most important thing, though, is not a contract. What matters the most is the possibilities, which this unlocks. I am talking about polymorphism.