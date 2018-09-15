## Error handling
Lesson 3: **Error handling**
Everybody makes mistakes, everybody has those days! Nobody is perfect, especially are programs and even more especially people who use them. A program will not work as intended all the time, but it is a programmers responsibility to predict potential fails both expected and unexpected, caused by either program fault or faulty user input. So how is it done? In C#, a try-catch block is needed. In try block you put some dangerous peace of code and in catch, you do something if it fails, in other words handle error. If you want something to happen in any case, you can add finally block in the end. 
```cs
try
{
//Dangerous code
} 
catch // Or catch(Exception e) , in case you want to do something with Exception, like logging the error message- most likeable case.
{
  // Handle failure.
} 
// Optional
finally 
{
  // Something you want to happen for sure. 
} 
```
Like this, your application will not break. Like this you can log your errors, manage them nicely and give a user friendly error message or redirect, instead of an ugly default exception. Exception are for programmers, to know what broke, not for the users. When handling exceptions, know what is your priority. Is the fact that you handle an error is important? Do you just want to handle it and that is all? Based on that you can either put your try catch within a method which does just that or outside it. Try catch blocks can be nested, with intention that an inner exception will give different details about an error to be caught.
Try catch can sometimes be a very bad thing. Imagine if you put one global try catch across your functions. It's too general and failing there won't save your program from a potential crash and it might not give you the necessary details. Try catch should be put around the block of code that might fail, nothing more. Global try catch (or some module handling unexpected crashes) is okay too, since it will prevent too detailed errors for user and will be enough to give your program a second chance to save itself. Again, don't replace local try catches with global and you will be fine. Handle your errors. It's easy. All it takes is to try something dangerous and catch the errors when the danger happens.