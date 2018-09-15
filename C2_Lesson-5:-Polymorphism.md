## Polymorphism
The word polymorphism means that something has many forms. In inheritance, we saw that a special car is a car, a car is a vehicle and everything is an object in the end. In interface implementation we saw that a Soldier and a Criminal are both IFighters. In other words- they have multiple forms.
So in our case, a Gambler is a IFighter, Person and ILucky. So it has 3 forms. Soldier was an IFighter too, so was Criminal. So the question is, do Gambler, Soldier and Criminal share in common?
The answer- they share some of their forms and that's why they share their abstract functionality too. Soldier, Gambler and Criminal are all IFighter implementations thus they all have their way of executing Fight(IFighter fighter) and Status(). So the beauty of it all is we can create a bunch of objects of different classes, but use them as one, if one of their forms match. Let's do that!
```cs
IFighter fighter1 = new Soldier();
IFighter fighter2 = new Gambler() ;
IFighter fighter3 = new Criminal() ;
var fighters[] = {fighter1, fighter2, fighter3} ;
```
So we have a bunch of fighters.So what? Let's make them fight each other! (everyone will fight each other twice, because it will run the loop twice without extra check.) 
```cs
void MortalCombat() 
{
foreach(var fighterA in fighters)
{
foreach(var fighterB in fighters) 
{
// comparing references, in other words checking if different objects don't point to same ref, so they don't fight each other. 
// Note that I could clone one of those and they would be an object with same values but **different reference**
if(fighterA! = fighterB) 
{
fighterA.Fight(FighterB);
fighterA.Status();
fighterB.Status();
} 
} 
}
}
```cs
If we would not be able to use polymorphism, we would probably need n methods for each type of IFighter, also check type of IFighter... That's just unacceptable and unmaintainable and should be refactored as soon as possible into working with abstraction and exploiting multiform objects :).

Lesson 5: Upcasting and downcasting
First let's go back to inheritance. Same multiforms exist there. A SpecialCar is a car, a car is a vehicle, so is a plane and a bicycle. So:
```cs
Vehicle v1 = new Bicycle() ;
Vehicle v2 = new Plane() ;
Vehicle v3 = new Car() ;
Vehicle v4 = new SpecialCar() ;

var vehicles = {v1, v2,v3, v4} ;
```
We created a bunch of vehicles, assigned them to an array. We did same typed array as IFighter, but functionality is quite different. But there is a different interesting note here.
What if we wanted to go back from v3 to Car?
In other words, from a Vehicle to a Car. This can be done by casting. And is not as expensive as boxing, as it simply changes the scope, expanding it in this case.
```cs
Car car = (Car) v3;
``` 
If you had a vehicle and you wanted to refer back to a car, you'd simply reference to another place, reducing the scope. 
```cs
Vehicle v = (Vehicle) car;
```
The following is called upcasting and downcasting.
Upcasting is great when you want polymorphism. Downcasting is great when you want something from a child, that a parent doesn't have.  There is a little danger downcasting to child. Consider the following:
```cs
class Human{} 
class Male:Human{} 
class Female:Human{} 
//... 
// ok
var girl = new Female() ;
// ok
var human = (Human) girl;
// ok for compiler, but runtime will gi e error
 var boy = (Male) girl;
```
This will compile, but when the code tries to cast from Human to Male we will get an error. If you don't have a reference with the same type initially, it will break. In other words a boy is not a girl, though both are humans. A boy was never a girl and thus cannot be casted to it.