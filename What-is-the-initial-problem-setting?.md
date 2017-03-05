#Answer
##setting of system?

SK model of spin glass
+ each unit _i_ has a state("spin") _s_ of binary value +-1
+ each pair of units has connection strength _Jij_
+ system energy defined as ~J*s*s (quadratic to state value)

##what features to study?
+ probability of system state distribution: P(*s*)

    Under equilibrium, Gibbs distribution. 
    =>*lower energy, higher probability*

    Furthermore, the landscape can be depicted as multiple lumps of local minimum

+ What are those high probability/low energy state *s*, exactly?(i.e. solving a global minimum problem)
    Exact form of *s* depends on exact form of J(connectivity matrix). We would rather learn more general properties independent of J. 

+ How similar two activity patterns can be?
    By calculating the states overlapping level q; more precisely, it's distribution P(q) given a J. 
    >*Why is q probabilistic?*   
    `Note q is "overlap between two activity patterns", and activity patterns are not single *s*, but a series of s that can evolve. And activity patterns different from each other mainly by their probability of belonging to one valley or another -- this is the main probabilistic part. Whereas the shape of valleys is determined by J, not a random thing(thus q_ab) is not probabilistic.`  
    *Yet still, "activity pattern" hasn't been well defined*.

+ How to calculate the similarity(/"overlapping") distribution P(q) over all possible J?
    Here we need Replica solution(finally!)

# Related questions
## Sub-questions
+ [Why do we study SK model? Is that comparable with neuron network at all?](https://github.com/tree-pi/Read_Advani2013/wiki/What-is-the-neuroscience-analogy-of-this-model(SK-model-of-spin-glass)%3F) 
    + [Are we assuming equilibrium here? Is that a necessary assumption? Is that a useful assumption in neuroscience?]()
    + [Why do we wanna study overlapping distribution? How does that relate with experimental measurements in neural system?]()
+ [How could you think of looking at(defining) "overlapping" of two activity patterns?]()