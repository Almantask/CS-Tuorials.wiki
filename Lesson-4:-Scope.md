## Scope
How far can you see? It all depends where and who you are. The same goes for elements in code.
A function and a variable and a class (more about it later) all have a scope. Scope is a range which says from where to where a variable function or class is visible. We want our programs to know and store just enough to work, that's why seeing everything and storing everything is simply inefficient. Scope essentially is {}. Outside the scope stuff does not exist.
A few things to note about arrays: index will never be less than 0 and trying to get an element of bigger index than elements count - 1 will result in out of range exception (exception is an error). Also, you cannot change size of an array without creating a new one and you cannot copy arrays with '=', because it will link them, but not make a copy. The magic behind this will be explained in future lessons.
 **Lesson 4: Scope **
How far can you see? It all depends where and who you are. The same goes for elements in code.
A function and a variable and a class (more about it later) all have a scope. Scope is a range which says from where to where a variable function or class is visible. We want our programs to know and store just enough to work, that's why seeing everything and storing everything is simply inefficient. Scope essentially is {}. Outside the scope stuff does not exist.
 ```cs
void Test1()
{
  int a = 5;
}  
void Test2()
{
  int b = 6;
  Console.WritelLine(a); //compile errror
  for(int i = 0; i < 10; i++)
  {
    Console.WriteLine(b);
  }
} 
```
Test1 has int a, which is not visible in the scope of Test2 function, therefore we cannot use it. On the other hand Test2 has int b, which will be visible inside the scope of for, because it is of higher scope. You cannot get anything from something that is a detail outside your scope, only something which is in your scope or holds you in their scope. So
b will be printed, because the scope of b includes the inner scope of where b is printed.
So scope hierarchy would go likes this: 
Solution (your projects holder), 
Project (your code files holder), 
namespace (basically a folder), 
global variable,
class/struct/interface, 
function, 
local variable.
 Local variable can only be used inside the function it was defined. If variable was defined in a loop, it won't be accessible outside it. Same goes for higher levels of hierarchy: you need a reference to another solution in order to use it. You need to import another name space, if you want to use it in your own, you cannot access variables or functions of a class without going through it first (either via instance or static name). Scopes work this way, because we want to use something and then get rid of it immediately after.