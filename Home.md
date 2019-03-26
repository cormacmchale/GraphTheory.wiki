Welcome to the GraphTheory wiki!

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
