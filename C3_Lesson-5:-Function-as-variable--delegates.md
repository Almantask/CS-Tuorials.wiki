## Function as variable- delegates
Sometimes, we have a few functions which do the same thing essentially, maybe a few lines differ but that's it. You could solve this by writing an abstract class, building a template for your function and implement the missing step in each function (which becomes a class, which inherits the abstract class). Writing classes for this particular case might be a bit redundant too and there is a better way. You can have a single function and pass the function you want to execute in the first one. So you have 
```cs
FBig(params..., littleFunc f)
{
// something big
f() ;
}
```
Like this we passed a delegate called littleFunc and called it like a function, because it is one. So how would it be implemented in C#?
First thing to note is that C# has 2 types of generic delegates: Action and Func. Action is same as void delegate. Function is a delegate which has a return value. Both of them can have 0 to 16 parameters. So instead of writing your own delegate you can use those like this:
```cs
Action<T> action = MyAction;
// Note that for function last generic parameter is for output type. 
Function<T> function = MyFunction;
```
Or like this
```cs
Action<T> action = new Action<T>(MyAction) ;
Func<T> function = new Func<T>(My Function) ;
```
And you can use it like this:
```cs
action(1);
var result = function() ;
```
In the previous version of C#, there were no predefined generic delegates and you always had to make your own.
```cs
delegate <type> name(<params>)
```
```cs
delegate string Shout(string) ;
```
Note that definition is very similar to function in interface, except you add delegates keyword.
```cs
public void DoSomething(Shout shout) 
{
//doing
var response =shout("test") ;
}
string ShoutImplementation(string words) 
{
  return words;
} 
```
```cs
DoSomething(ShoutImplementation) ;
```
The best use case of delegates is events. Remember that a delegate should not be a substitute for abstract method. Use it for what it was meant- callbacks, events.