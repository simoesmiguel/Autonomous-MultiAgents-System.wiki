Two competing agents may interact and the perceived expected conditional utilities seen as a game
encounter given by a bi-matrix of payoffs per agent.
Assume agents are rational and:

* agents will opt for pure-strategies whenever there are Nash equilibria
* if there is more than one Nash equilibrium, the Nash with the highest sum of payoffs should
be returned. If still undecidable the Nash corresponding to the task with lower index for your
agent and then for the peer agent should be returned
* the observed outcome is used to update their beliefs

Agents will opt for mixed-strategies otherwise (probabilities should assume two decimal places)
**Example:**
// input line always separated by white-spaces (no newlines or tabs)
console> decide-conditional
 mine=(T1|T1=[A11=(1,1)],T1|T3=[A13=(1,-1)],T2|T1=[B21=(1,-1)],T2|T3=[B23=(1,1)])
 peer=(T1|T1=[A11=(1,1)],T1|T2=[A12=(1,1)],T3|T1=[B21=(1,-1)],T3|T2=[B23=(1,-1)])
 2
agent> mine=T2,peer=T1
console> mine=-3,peer=3
// and other=(…T1|T2= [A121=(1,1),A122=(1,3)]…) leading to a bi-matrix without Nash equilibria
agent> mine=(0.50,0.50),peer=(0.50,0.50)
console> mine=1,peer=2

We can constrain the agent to uniquely search for Nash equilibria or for a mixed-strategy by replacing
decide-conditional by either decide-nash [15%] or decide-mixed [15%], respectively.
There is no need to implement decide-mixed behavior for more than two tasks.
If there is no Nash or if task allocation (under a mixed-strategy) cannot be found the agent should return
blank-decision
Program this agent behavior when facing a decision in the presence of a peer agent.
Guarantee the decide-nash behavior allows decisions with variable number of tasks