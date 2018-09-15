## Generics
We already know, that a function and a variable needs to have a type defined. If we wanted different types for return or input, we could simply rewrite the function with the difference, overloading it like that. Sometimes the difference between those functions is as small as a type. When that is the case, best solution would be writing a generic function. Generic function has one or more types, which will be passed when calling that function, not as params though. The syntax for defining a generic is as follows:
```cs
T AddItem<T>(T item)
{
  return item;
}
//call
AddItem<int>(1);
```
```cs
AddItem<string>("hhfd");
AddItem<double>(1.5);
```
The same could be done if we wrote
```cs
AddItem(object o);
{ 
  return o;
}
```
There is a catch though. Consider the following example:
```cs
var item = AddItem<int>(1);
var item1 = AddItem<int>(1);
var result = item + item1; //OK.
```
Now, what if we use polymorphism and object?
```cs
var item = AddItem(1);
var item1 = AddItem(1);
var result = item + item1; //Not OK,
```
 object + object =? 
We cannot add two objects together, since we don't know what they are this abstraction level, even though they're integers in the end. That's the advantage of generics over polymorphism. When you want to use the specific type and usually return that type as a result, you should use generics. Second use case is that generics don't have to be related and it allows you to put constraints, constraints which otherwise would need to be implemented by classes. For example, if you wanted to specify that you are passing a class instance, you write the following:
```cs
T AddItem<T>(T parama) where T: new()
{
  return new parama() ;
}
```
So when should you use generics? When something acts the same and the only difference is the type and polymorphism would not help, you should use generics.
Class can be generic too. Imagine if you wrote a website and each page had it's data model.  Response class would hold generic info about status and Web, but it would also store info about a specific data Model. So you have 5 pages with different data models. Do you make that 5 classes for each response too, even though the only difference is type? Nope. You should use generic class.
```cs
class Dm1
{
}

class Dm2
{
}

class Dm3
{
}

class Dm4
{
}

class<T> Response
{
  public T DataModel{set;get;} 
  private WebStatus status;
  public string Error{set;get;} 
  public bool IsSuccess
  {
    get
    {
      return string.IsNullOrEmpty(Error);
     } 
   } 
}
```
Like this you don't need to write 5 response classes. Like this you can also use a specific data model and writing it like this essentially removes a lot of duplicate code. Best example of a generic class is List or Dictionary. They are classes, which implement storage of a generic element. Storing an object would make it hard, because it would involve boxing and unboxing (so casting) and using generic we can use it right away.
Just be careful when you decide using generics, since the generic type can be anything. When it matters, put constraints, double check if the type is of type that you expect it to be and only then call what you want.