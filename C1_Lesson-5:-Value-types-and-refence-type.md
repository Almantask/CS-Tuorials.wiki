## Value types and refence type
There are many more types of data than just int, float string and bool. The key thing to note here, that you can make your own custom types. You can make types which encapsulate multiple variables. But this lesson is about a different thing: about types for values and types for references. First of all- in C# all types derive from a single point- object. All value types derive from System.ValueType and all reference types derive from System.ReferenceType. The ValueType inheritance is a special case and the only available such case to inherit for value types.
The key point in ValueType vs Reference Type is that value stores a value and passes around a copy of itself to functions. References on the other hand store a pointer to the value it stores and this changing a value by reference within a method will as an input, will hold the change outside the method. You can easily define a value type as reference type, all it takes is a question mark next to a type. You can also pass non reference type by reference with ref keyword. Consider the following examples:
```cs
int valueType = 1;
int? referenceType = 1;

void Add1(int no)
{
  no++;
}

void Add2(int? no) 
{
  no++;
}
void Add3(ref int no) 
{
  no++;
} 
```
By val:
```cs
Add1(valueType) ;
```
By ref:
```cs
Add2(referenceType) ;
Add3(ref valueType) ;
```
valueType remains 1 after Add1 is done, because it actually passed a copy of that value and there was no link between the copy and the original. referenceType will keep the change, so it will be 2 in the end. It will change, because it passes a copy of a reference instead, which points to the same value.