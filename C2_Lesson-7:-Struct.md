## Struct
Imagine if you wanted something like a class but not quite. Something which could behave as a class except it would be by value, not by reference. For that purpose we have struct. Struct is defined like this:
```cs
public struct Point
{
  public float X;
  public float Y;
}
```
We just wrote a struct for a point. In this case, writing a struct makes more sense, since the encapsulation is very simple. Also a point is very much like a basic type, such as an int or float, since all it should do is store some values inside. If you have small entities (not more than 16 bit rule) , something that you don't plan to change (means that you won't need the goodies that reference gives) , the thing struct represents is single (like point) and if you won't try to go back to object with boxing then you can use a struct.
When it comes to using struct, it comes very much like a class. We create a new point, just like a class:
```cs
new Point(float x, float y)
```
But note that you always have to put all the fields of a struct in constructor. This is because you are being enforced to set everything and keep it that way. Also struct does not support inheritance. 
If struct have all of those limitations, why should it be used? Well, it works faster than a class. That's it. It's rare to see a custom struct in code, because to make use of it, it needs to be very limited (criteria discussed at the start). When it suits, please do use it, but 99% of the time class is the way to go.