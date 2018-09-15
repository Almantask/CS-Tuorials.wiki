## Type conversion vs casting
In so many cases we convert one unit to another. Euros to dollars, meters to centimeters and so on. But that is not a type, since all of them are essentially floats. An example for type conversion is a boy turning into a man, or a man turning to a woman. Rounding up float to a whole number can turn it into int. Enforcing an int to act like float is also a type conversion. Simply saying that an a float turns into an int is enough to convert it, but on this case, with a cost. So how is it all done?
Most simple type conversion is Casting. It is done using brackets and a type in between. 
```cs
var result = (float) 5; // 5 was casted to float, so var will be float, not int. 
int number = 1;
object o = number;
```
 int becomes an object. A value type being converted to an object is called boxing. Note that you don't have to cast explicitly, it can be auto handled by Compiler. 
The opposite is called unboxing
```cs
int number = (int) o;
int number2 = o;
```
Note that both of the above are the same. 
S
Here is an example where changing a type changes the result:
```cs
int num1 = 5;
float num2 = 3.5f;
int num3 = (int) num2; // 3

var test = num2 / num3; //1.75f
var test2= num1 / num3; // 1
var test = num1 / (float)num3; // 1,66666..
If we do something like this:
float a = 1.5f;
int b = a; // error
```
You will get a compile error. This is because writing such casting will be done implicitly and Compiler won't like it, since it results in data loss.
Specifying explicitly that you want an int means you're well aware of the loss and Compiler won't mind that
```cs
float a = 1.5f;
int b = (int) a; // OK, though 0.5 part will be discarded, not rounded.
```
The last way of converting one type to another is user defined type conversion. The most common case is ToString(). To converting a string to some other type is called parsing. C# has parse methods for value types, for example you can say
```cs
int a = 1;
string s = a.ToString();
a = int.Parse(s);
```
And a will be the same in both lines, except that in third line it was parsed from a string. 
You could write your own implementations for any types and that is fine, as long as it actually represents what it should and maintains data.