## Challenge

Program a risk-averse agent that, based on current observations, wants to maximize current
utility while: 
1. avoiding decisions that can produce a negative utility according to beliefs, and
1. distributing probabilities in the presence of selected tasks with equal utility expectations.

(Probabilities should be displayed with two decimal places.)

**Example:**

* console> decide-risk (T1=[A1=(2,1)],T2=[B1=(40%,-1),B2=(60%,5)],T3=[C1=(1,2)]) 1
* agent> (0.66,T2;0.33,T3)
* console> (1,NA)
