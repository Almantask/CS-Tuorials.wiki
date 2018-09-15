## Static
Lesson 2: **Static**
Static means that it is one for all, shared. 3 things can be static: class, variable in a class or a method. Static class simply means there can be one of it. So that means no new instances, because that would allow us to create many. A static property or field means that the value it has is shared. It cannot be accessed from instance, only from a class. Lastly, static method is a method which does not require an instance and can be called directly. The biggest drawbacks: they stay in memory and it's hard to track their change, because it doesn't have to be called from its' class scope.
Here is an example of static:
```cs
public static class Helper
{
  public static Datetime LastCall{set;get;} 
  public static void Log()
{ 
  var date = DateTime.Now() ;
  LastCall = date;
  System.WritelLine(date) 
} 
}
```
We could use it like this:
```cs
Helper.Log();
Console.WriteLine(Helper.LastCall);
```
The thing to be careful about static is not to use it inside an instance method. It should stay consistent. If it really makes sense to use it, then don't write a public instance method for it, which changes value for static, because it makes it really difficult to unstandder (static variable should have a static set method if you decided to change the value)(edited)
Still, use static as little as possible. When something doesn't work, it might be really hard to track what changed a static variable.
The best use case for static methods is helper methods when they can live completely by themselves, without the context of an instance (object of any class).  The best example is Math class for that. It has a bunch of methods like Abs, Root and so on and none of them require an instance of a class. Why is that? Because all of them are static. You have input and output and nothing in between, as it all happens in the scope of those methods.(edited)
The best use case for static properties or fields is global variables. For example a Settings class, where you store your configuration for the entire program from config file. You don't want to create an instance of Settings every time, when you simply need to set or get resolution.
Don't abuse statics and use it only when something is shared and needs no instance context at all.