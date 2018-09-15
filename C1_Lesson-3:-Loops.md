### Logical Operations
Workout! 1 sittup, 2 sittups 3... Computer does it too and it's called a loop. Loop is something that repeats itself until a certain condition is reached. The most simple loop is for loop:
```cs
void Workout() 
{
for(int i = 0; i <10 ; i++;) 
{
  DoASitup() ;
} 
}  
```
Just like in workout, you start with 0 sittups (i= 0) and add 1 to total sittups counter (i++), you planned to do only 10 so you stop when that condition is reached (i<10). 
Note:
```cs
i++;
```
is the same as 
```cs
i = i + 1;
```
same for
```cs
i--;
```
Another way to run a loop is using a while statement
```cs
float energyLeft = 100;
float energyConsumedPerSitup = 5;
while(energyLeft - energyConsumedPerSitup) > 0)
{
  DoSitup() ;
 energyLeft -= energyConsumedPerSitup;
} 
```
In this case, we first check if we will have energy left after doing a sit up and keep doing them while them while we can.
Note 'e-=a' is same as 'e=e-a' same for 'e+=a'.
There are some other kinds of loops, but about them later.
One important thing, when running poops, is to remember to always stop them at some point. Infinite loop is something that you don't want to happen, as it, and your program, never end.
Consider the following:
 ```cs
while(true)
{
DoSitup() 
} 
```
You would probably be wasted after 100 iterations, by the 1000th iteration you would probly need to be hospitalised, and eventually you would break- your program might simply crash.
We can force a loop to stop using a break statement.
The following:
 ```cs
while(true)
{
  DoASitup() ;
  break;
} 
```
Will happen only once.
Try to use the condition of loop definition, to stop it and avoid using loop conditions, that are always true, even though you break them inside of the loop as it is more risky and makes it harder to read.
A loop can have another loop inside itself, then it's called a nested loop.
 ```cs
int boxes Left = 10;
while(boxesLeft)
{
  OpenABox() ;
  int candiesCount = GetCandies() ;
  for(int i =0; i < candiesCount; i++) 
{
  FindAPerson() ;q
  GifACandy() ;
} 
boxesLeft--;
} 
```
Imagine you had many boxes of candies and you wanted to share every candy inside of those boxes with other people.  One loop is for every box then another one for every candy in the box.
This concludes lesson 3