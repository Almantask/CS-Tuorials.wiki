## Extensions
We always use components which are made for us: basic types, some external libraries, system classes and so on. In basic use cases it is fine and enough, but sometimes we want more than that. Sometimes we want to extend those with our own methods. For example, what if you wanted to capitalise the first letter of every word in a string? What if you wanted to extend the string class with your method? Well, you can, using extension methods.
Extension methods should be written in their own namespace, a seperate static class. Inside that class, you start write a static method. The key is to write this keyword for the first para, which will mean that you are writing an extension for the type of the param.
```cs
public static class MyExtension
{
  public static string CapEachFirstLetterOfWord(this string sentence) 
{
 var result = "" ;
 var words = string.Split(sentence);
  foreach(var word in words) 
  {
    string firstCap = word[0];
    firstCap = firstCap.ToUpper();
    if(word.Length > 1)
      firstCap += word.Substring(1, word.Length) ;
    result += firstCap + " " ;
  } 
 return  result.Trim();
} 
}
```
```cs
// Usage
var text = "hello how are you, Martin?" ;
text.CapEachFirstLetterOfWord();
```
In this example we made an extension method for string  which capitalises first letter of every word in the given text. Note that when calling, we did not pass any paramos, since the param of that method was extension variable, which is use when you call extension from it, thus no need to pass it.
It is great to make extensions for something you constantly use and it makes your life easier. Nobody is perfect and stuff is almost always incomplete. But don't abuse extensions. Think twice, if you can't do it easily with what is given, without extending what there already is, or if it makes more sense slto write a simple method instead of extension. Extension should be used in two cases: when your type and nothing else is involved (very similar to static method) and when it doesn't overcomplicated things making your work faster and cleaner.