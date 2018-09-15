## More about types
Types vary a lot and you can even define your own, which encapsulates many variables (on that later). Some types are better suited for certain things than others. Banks store numbers with extreme precision, so they use double datatype. Sometimes you might want only positive end of numbers, in that case you would use uint (int without a sign- u for unsigned).  Sometimes an int is too short and you want a bigger number, then into help comes long. Sometimes an int is too much, then you can use short and sometimes when even that is too much, you can use Byte.
Sometimes, you don't care or it's obvious what the type is. In that case, you can use var keyword.
```cs
var myNumber = 5;  // var will be actually int
```
In the example, the type assigned will be int. In many cases it is fine for compiler to "guess" the type using var.