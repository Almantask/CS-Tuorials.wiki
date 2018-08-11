### Lesson 2: logical operations
Sometimes, when we want a straight answer to a question, we ask the person to answer either yes or no. Voting for something is the same, either for or against. Is it hot today? Yes!

Such questions have one thing in common- 2 possible answers. Something that can have only two possible answers is called a **bit** in programing and to make it more simple, it is either 0 or 1. 0 is false, 1 is true.
Logical, is just another type. In c# the name for such type is bool (boolean is the full name).
```cs 
bool myPrediction;
```
So let's say you wanted to store in a value marking if your code finished executing. You could write
```cs
bool isDone = true;
```
Now that you know how to store the result, how do you check if something is true or false? Here comes the if statement! 
Let's say a person voted and you want to check if it voted for or against. It would be done like this: 
```cs
string vote = "for" ;
bool isFor;
if(vote=="for") 
{
isFor = true;
} 
else if(vote=="against") 
{
  isFor = false;
}
else
{
  Console. WriteLine("invalid vote") ;
  // return is not a must, just stops execution. 
  return;
}
```
Inside the if block we can check a condition, in our case (vote=="for") and if it is true, we do the first block. Else if means a check for second condition (vote=="against") Else means for every other condition, this block will be executed.
Here are some more examples on logical expressions:
```cs
int a = 5;
int b =1;
if(a + b > 5)
  Console. Writeline("a + b is more than 5);
else{
  Console. WriteLine(" a + b is less than or equal to 5");
}
```
In this case first if will be executed. Note that one if has no "{}" and the other one does. Both mean the same thing. "{}" is scipable only when there is a single statement to be executed. For 2 or more "{}" is mandatory.
```cs
int a = 5;
int b =1;
bool isAMoreThanB = a  + b > 5;
if(isAMoreThanB)
  Console. Writeline("a + b is more than 5);
else{
  Console. WriteLine(" a + b is less than or equal to 5");
} 
```
Note that in this case we simply evaluate a condition (a > b) and store it to IsAMoreThanB. Then use that, to check if it is true or false. 
If in c# has an alternative- switch, but on that one later.(edited)
Just like with numbers, bool values have operations:
&&-  AND ( true if both sides are true)
||- OR (true if either side is true) 
! - NOT (inverts value) 
Examples:
```cs
bool a = true || false // true
bool b = true & & false // false
bool c = a & & b || true; // true
bool d = true || a & & b; // true
c = !d; // false
```
This might look tricky but if you follow the order of operations, it's less so
(first to last in order) :
*, /, % Multiplicative operators
+, - Additive operators
<, >, >=, <= Relational operators
==, != Then do any comparisons for equality and inequality
& Bitwise and
| Bitwise or
&& Logical and
|| Logical or
? : Conditional operator
= Assignment operator