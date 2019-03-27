Welcome to the GraphTheory wiki!

**# Description of Program**

This python program takes a string in infix notation and converts it to a regular expression which identifies a set of particular strings. It does this using three python files.
## shunt.py
This is the beginning of the program. The string taken from here and passed to a function that uses the shunting yard algorithm developed by Edsger Dijkstra and works as follows, before I continue the explanation it's necessary to mention that this implementation uses the String data structure as a stack by using LIFO(last in first out) logic and I will use the terms interchangeably. Loop through the string one character at a time. Push every regular character into a postfix Stack. Push every operator { '(' , ')' , '+', '*', '.' , '?' } to an operator stack. Now for adding everything on the operator stack to the postfix stack we apply the following logic, (while looping through infix) push '(' to the stack, when we encounter ')' push everything on the operator stack onto the postfix stack, removing the parenthesis from memory. If you encounter a special character {'+', '*', '.' , '?'} then push it to the stack so long as it has a lower precedence than the last special operator on the stack. Finally Push everything from the operator stack to the postfix stack and return this from the function to have the string in postfix notation. The reasons for having the string in postfix notation is that in the second part of this program a string in postfix is required for the algorithm.
## thompsons.py


***


# **Unexpected Results***
## Odd number of a's
![oddA](https://github.com/cormacmchale/GraphTheory/blob/master/anomalies/WhyNo3a.PNG)

Here I was expecting the NFA to accept strings with an odd number of a's but it wasn't working

![fixOddA](https://github.com/cormacmchale/GraphTheory/blob/master/anomalies/Fix3a.PNG)
edit: this code seeems to have fixed that problem

***

##  (A+.a+.B+.b+)*
will randomly sometimes not match
AaBbAaBbAaBbAaBb
 ![strange result](https://github.com/cormacmchale/GraphTheory/blob/master/anomalies/wut.PNG)

edit: see precedence edit

***

## Precedence
Unsure about the recursion error when you give the + operator a smaller precedence than the kleene star

edit: after talking to the lecturer it turns out that I was wrong about the way I was programming a solution. Specifically because Thompsons algorithm should have no edges pointing out of the accept state!
