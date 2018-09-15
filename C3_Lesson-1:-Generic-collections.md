## Generic collections
The most simple way to store something many of the same type is an array. But it is not very convenien, since to make it dynamic you need to implement element removal, expansion, etc. Sometimes something like that is not our concern. A shortcut- would be a generic collection. The most simple generic collection is a list. You can add and remove elements from a list at ease.
```cs
List<myType> myList = new List<myType>();
List<string> myList = new List<string>() ;
```
The <T> in list indicates that it is generic, meaning that it will be additionally of type T, where T is any type.
```cs
myList.Add("first");
myList.Add("second") ;
myList.Remove("first") ;
myList.Clear();
myList.ToArray();
```
Those are just some of the examples a list can do. As easy and intuitive as it can get.
List stores elements giving them an integer as an indexer. Sometimes we would like a more meaningful index for elements in our collections. What if we wanted to store translations from one language to another?
Literally a dictionary comes to help. Dictionary is a generic collection with two types in itself, storing key-value pairs. Key needs to be unique, value can be whatever.
```cs
Dictionary<string, string> enToLt = new Dictionary<string, string>() ;
enToLt. Add("Hi", "Labas) ;
// assigns Labas to translation. 
var translation = enToLt[" Hi"] ;
```
You can make this more complex nesting collections into one another, like making a list of dictionaries, or within a dictionary all have another dictionary. But don't abuse it too much, because if you simply want to encapsulate variables, use a class and transfer them via objects.
The thing to remember about generic collections is that they all implement IEnumerable interface , meaning they have an iterator method, which let's us move through the full collection. Generic collections are slower than arrays in most cases, but if you want some extra functionality that they can provide, don't be afraid and use them.