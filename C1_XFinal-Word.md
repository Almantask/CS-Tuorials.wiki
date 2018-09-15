## Final Word
In previous chapters I said that string is an array of chars. That is not true. In general string is a collection of chars, including some extra methods around it. For this reason 
```cs
string name = "my name" ;
name[0] = 'a' ;
```
Will give an error, because a char in a string has no setter. It is up to a language to decide on arbitrary implementation of a string. 
Knowing all that was written so far, opens a lot of possibilities. You know how to store values into variables, how to pass them around and wrap commands into functions. You understand what is a loop and can 
now  easily do something many times. You know how to store many and understand pros and cons of references vs values. You know how to control the flow of your program. You see things inside their scope. You understand the between int and float and dangers of loosing data when turning one into another.

Know, that all of this are the building blocks of every program and knowing them you can do almost everything. Feels empowering, doesn't it? 

A well written program needs, to be well organised, clean, repeat itself as little as possible. As commands are wrapped into functions, functions should be wrapped into classes. Functions should do only one thing, but do that very well, classes should have a single responsibility. All of this is told in discipline of Object Oriented Programming (OOP) 
Knowing all that, I invite you to Chapter 2: Basics of OOP