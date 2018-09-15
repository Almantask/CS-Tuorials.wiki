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