Welcome to the GraphTheory wiki!

#Description of Program

This python program takes a string in infix notation and converts it to a regular expression which identifies a set of particular strings. It does this using three python files.
## shunt.py
This is the beginning of the program. The string taken from here and passed to a function that uses the shunting yard algorithm developed by Edsger Dijkstra and works as follows, before I continue the explanation it's necessary to mention that this implementation uses the String data structure as a stack by using LIFO(last in first out) logic and I will use the terms interchangeably. Loop through the string one character at a time. Push every regular character into a postfix Stack. Push every operator { '(' , ')' , '+', '*', '.' , '?' }  to an operator stack. Now for adding everything on the operator stack to the postfix stack we apply the following logic, (while looping through infix) push '(' to the stack, when we encounter ')' push everything on the operator stack onto the postfix stack, removing the parenthesis from memory. If you encounter a special character  {'+', '*', '.' , '?'} then push it to the stack so long as it has a lower precedence than the last special operator on the stack. Finally Push everything from the operator stack to the postfix stack and return this from the function to have the string in postfix notation. The reasons for having the string in postfix notation is that in the second part of this program a string in postfix is required for the algorithm.

***

## thompsons.py
The next part of the program implements Thompsons construction by looping through the characters in the postfix expression and building up an NFA for accepting strings over the alphabet of the expression. The following is how it deals with the characters and operators in postfix. In this part of the program we have a object state with a label (representing the character) and two edges (representing following the empty string in an NFA), and we also have an NFA object with two states(initial and accept) representing the beginning and end of the nfa.

For a Regular Character:

Make the the label of the initial state represent the character and point the the initial state to the accept state along one of the edges.

For a concatenation '.':

Pop the two NFA's off the stack, the shunt.py will ensure that an operator requiring two NFA's will be preceded by two characters that will in turn push two NFA's to that stack, make the accept state of the second NFA popped of the stack (first character in string) point towards the initial state of the first character of the stack and append a new NFA formed by the initial of the second and the accept of the first to the stack.

For an or '|':
Pop the two NFA's off the stack (again shunt.py will handle this). Make an initial state and an accept state. Make the initial state point towards the initial state of both NFA's and the accepts states of both NFA's point towards the the accept state.

For a Kleene star '*':
Pop the NFA off the stack. Make an initial state and an accept state. Make the initial point towards the initial of the NFA and towards the except state. Make the NFA accept point towards the accept and it's own initial state. Append a new NFA to the stack with initial and accept as it's states.

For a plus '+':
Pop the NFA of the stack. Create a new NFA. Make the NFA off the stack loop back into it's own initial state and point towards the initial of the new NFA. Make the new NFA's initial point towards it's accept and then append the NFA off the stacks initial and the new NFA's accept as a new NFA onto the stack.

For a questionMark '?':
Pop the NFA of the stack. Make a new initial state. Make this point towards the NFA's initial and accept states. Append a new NFA to the stack with the initial and and the accept state of the NFA from the stack.


***

## regExMatching.py
regExMatching is comprised of two functions:

1.FollowE:
A state is passed into this function as a parameter.
This function begins by initializing a set of states. Then following all the edges from the state passed into the function that are not labeled with a character and for each state that you visit pass the state into a set of states representing where you are currently at in your automaton.
The set of states is then returned from the function.

2.Match:
Match takes in a string in infix and also a regular string to compare against the NFA built from the infix string to see if it is accepted. First shunt(infix) and then build the NFA from the compile function from thompsons.py. Initialize two empty sets to keep track of the set of states you are in as you run the string through the NFA. First make the currentState set the set of states following all of the initial E arrows. Then for each character in the string.. check if a label representing accepting that character is present in the set of current states. If found build up the next set of states by following the edges from the node with that label. Make current state the next set of states and empty nextState and repeat the logic. At the end of the string if there is an accept state in currentState then the string has been accepted by the NFA.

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

edit: see precedence issue
