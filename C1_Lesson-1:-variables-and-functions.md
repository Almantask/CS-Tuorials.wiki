## Intro
The building blocks of any program are variables and functions. Functions are instructions that tells a computer (CPU) to do something. The definition should be familiar if you remember maths. F(x) = x * x + 1 is an example of a simple maths function. Note x here. We can put any number instead of x and we will get the result back. F(1) = 2, F(10)= 101 and so on.
A parameter for function is called a variable. A variable needs to be defined and always has a type. Some languages have no type definitions ,  it guessses the type. Languages like that are weakly typed. But we will be learning C# and it has types for every variable, that's why the language is strongly typed.

## Variables
There are different types for variables: int is short for integer, float is short for floating point number, string- used for text. In C# you declare a variable by first saying it's type and then a name. You define the value by writing '=' sign. For example:
```cs 
int someWholeNumber;
string someText;
float someNumberWithComma;
float c = 1.005;
string SomeText = "abc";
int SomeWholeNumber = 123;
```
Note here, that SomeWholeNumber and someWholeNumber are 2 different variables. Capitalisation in C# matters!
So let's go back to our example and write a function in C#! :)

## Functions
Just like a variable a function needs to have a type and a name. Plus, it also needs to have 0 to n parameters.
```cs
float Test(float x)
{
  float ourRes = x * x + 1;
  return ourRes;
}
```
A parameter inside a function is a variable, so it has a type and a name (float x). We store result to another variable (ourRes). 
In the end we want a number to be returned from a function, so we return it with the return statement-
return ourRes
We call our function like this: 
```csTest(1);```
Or 
```csTest(10.1);```
Every line of code (more precisely every instruction of code) has to be separated with ';' in C#.
A function doesn't need to have any parameters to be passed. It doesn't even need to return anything. But when a function has nothing to return its type is void. Imagine if just wanted to program your routine (let's say it doesn't change). 
```cs
void MyDay()
{
  WakeUp() ;
  Shower() ;
  Breakfast();
  BrushTeeth() ;
  Travel() ;
  Work() ;
  Lunch() ;
  Work() ;
  Travel() ;
  Dinner() ;
  Chill() ;
  BrushTeeth() ;
  Shower() ;
  Sleep() ;
}
```
Lastly, functions can be called only from other functions. There is a root function in every program (sometimes it is hidden under an engine or framework). In C#, it is 
```cs 
public static void Main(string[] args) 
{
  // Your initial code goes there.
}
```
or something along those lines.
There is a special keyword in c#, called return. void returns at the end of function by default. But you can return earlier. Return keyword stops execution of a function and returns it to the place where it was called from. Return is also used to return a variable from a function. Example:
```cs
void Test()
{
  Console.WriteLine("I will be printed");
  return;
  Console.WriteLine("I will not be printed");
}
```