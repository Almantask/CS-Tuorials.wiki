## Abstract Class
So often it happens that we heard or understood something, but not everything. Sometime we have only the big picture of things, knowing our goal, but not being sure about the specifics. In other words-details, some abstractions. Details = class, abstraction = interface. Sometimes the abstraction is so deeply connected with a class, that it wouldn't make sense to split it into a class and an interface or sometimes you would like to use the abstractions in your other implemented methods immediately, basically writing steps for a method, which essentially are to be implemented details. In those cases, an abstract class comes to the rescue.
Abstract class is a mix of details and abstraction. It has some implemented methods, some defined properties/fields and it has methods which need to be implemented. In c# it is defined with an abstract keyword next to a class and same goes for each method which has no implementation:
```cs
abstract class Vehicle
{
public string Name{set;get;} 
//ms/s
public float Speed{set;get;} 
private float _distanceComplete;
public float CurrentX{set;get;} 
public float CurrentY{set;get;} 
public void GoTo(float x, float y) 
{
_distance Complete = 0;
var totalDistance= GetDistance(x, y) ;
// 1s
float timePerStep = 1000;
while_distanceComplete < 1) 
{
  if(Speed <= GetAllowedSpeed()) 
    Accelerate();
  else
    Deaccelerate() ;
  _distanceComplete += Speed *  timePerStep/1000 / totalDistance;
// By default time is in ms. 
thread.Sleep(timePerStep);
} 
} 
public float GetDistance(float toX, float toY) 
{
  float squareXDiff = (toX-CurrentX) * (toX-CurrentX); 
  float squareYDiff = (toY - CurrentY) * (toY - CurrentY) ;
  return (float)Math.Root(squareXDiff + squareYDiff) ;
} 
public abstract float public abstract float GetAllowedSpeed(); 
public abstract void Accelerate();
public abstract void Deaccelerate() ;
}
```
So now we need to implement the abstract methods in a child class :)
```cs
class Car:Vehicle
{
  public override float GetAllowedSpeed() 
{
  // some logic for this specific class
  return 130;
}
public override void Accelerate
{
  Speed+=3;
} 
public override Break()
{
Speed - =1;
}
}
```
Like this we defined what a Vehicle does without giving details. We said that it has a method GoTo(x,y) , which is implemented using abstract steps, such as Accelerate(), Deaccelerate(), GetAllowedSpeed(). A car speeds up quite fast, not much extra is needed. A car can go in reverse, the speed limit is not more than 130 km/h.
If we had a ship class, we could change those details, because a ship can't go in reverse, it changes speed differently, has completely different speed limitations. Same for plane, since altitude come in action.. Still, all of them are vehicles and have to be able to move to some location. They do it in some generalised way, defined in parental class, leaving child classes handle the specifics of each substep.