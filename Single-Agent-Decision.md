Consider a world where agents are faced with task decisions in either single-agent or multi-agent settings.
Each task is seen as a lottery where the probability associated with a specific (sub)option is either given by a
belief or implicitly defined based on the number of times an agent observed a given option.

**Example:**

(T1=[A=(60%,3),B=(40%,-1)],T2=[A=(30%,[A1=(18,4),A2=(2,2)]),B=(40%,[B1=(80%,2),B2=(20%,3)]),C=(30%,1)])

An agent can either select a single task or allocate a percentage of effort across the possible tasks, receiving
in this latter case the proportional amount of utility. An agent can access the outcome of a decision when
pursuing a single task, and the rounded, total utility when considering a mix of tasks.
**Example: **

* agent> T2
* (3,T2.A.A3)
* agent> (31%,T1;69%,T2)
* (2,NA)

Encounters between two agents can occur. In this context, the perceived utility of executing a given task is
conditional to the task being executed by the other agent. Agents may have a different set of elicitable tasks.
Similarly to tasks in a single-agent setting, they are here seen as lottery based on believes and evidence.

**Example**: knowing a peer agent can execute tasks T1, T2 and T3, the aforementioned lottery is now given by:
(T1|T1=…,T1|T3=…,T1|T4=…,T2|T1=…,T2|T3=…,T2|T4=…,) 


## Challenge 

Program a rational agent that, given a lottery and a desirable number of decisions, places a
decision in accordance with the introduced rules. Assume agent’s rationality is oriented towards
current utility (the utility after the decision) and can use the decision’s outcome to improve behavior.

**Example:**

* console> decide-rational (T1=[A=(1,1)],T2=[A=(60%,-1),B=(40%,1)]) 4
* agent> T1
* console> (-3,T1.B)
* agent> T2
* console> (-2,T2.C)
* agent> T1
* console> (1,T1.A)

At the end, the internal lottery for task 2 is T2=[C=(1,-2)] since a single observation was recorded.

