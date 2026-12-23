# Brief Disclaimer

For those who haven't read [[Mathematical Descriptions of Models A and G]], I suggest you do so, as this article serves as an extension of this.

# The Structure

Model V (created by Vladmir Vincent) is very much similar to Model A in the regard that for both models, $\mathbb{S} \cong D_{4} \times \mathbb{Z}_{2}$ acts on the set of 8 functions transitively, and both models would be classified under $8T_{9}$ using GAP's classification code of finite transitive groups and share the same automorphism class, but the key thing that separates them is that the elements used are different. In Model A, the standard information elements are used, whereas in Model V, elements that are shared by mirror pairs are used, which I will call 'mirror elements' (MEs for short). So, Model V can be described by $F$ (the set of functions) and the set 

$$ M = \{ \text{?(NT)}, \text{!(SF)}, \text{?(NF)}, \text{!(ST)}, \text{!(NT)}, \text{?(SF)}, \text{!(NF)}, \text{?(ST)} \}$$

of mirror elements, or 'information blocks'. Formally, $\mathbb{S}$ acts via pre-compositions on the set of bijections from $F$ to $M$ in Model V and the set of types $T$ can be defined as all arrangements which result from applying every permutation in $\mathbb{S}$. 

## The Surjection

If we consider that $|\mathbb{S}| = 16$ and $|F| = 8$, then it can be extrapolated that the relationship between $F \to \mathbb{S}$ is surjective (one-to-many).

### List of Surjections in Model A

**Function 1:** Identity, Kindred  
**Function 2:** Mirror, Supervisee  
**Function 3:** Superego, Lookalike  
**Function 4:** Conflictor, Supervisor   
**Function 5:** Dual, Semi-dual  
**Function 6:** Activator, Beneficiary  
**Function 7:** Extinguisher, Mirage  
**Function 8:** Quasi-identical, Benefactor  

### List of Surjections in Model V

**Function 1:** Identity, Mirror  
**Function 2:** Kindred, Supervisor  
**Function 3:** Superego, Conflictor   
**Function 4:** Lookalike, Supervisee  
**Function 5:** Dual, Activator   
**Function 6:** Semi-dual, Benefactor  
**Function 7:** Extinguisher, Quasi-identical     
**Function 8:** Mirage, Beneficiary  

It is interesting of note that for both sets of functions that the elements that are shared between the models are all contained in the Process/Result subgroup, in the sense that for example that there is only one $\text{?(NT)}$ for a Process type.

# Systems of Injections for Model V

An acceptable system of injections on Model V must arise from an index-2 subgroup of $\mathbb{S}$ corresponding to a _converse_ dichotomy. These include Irrational/Rational, Extroverted/Introverted, Process/Result, and Questim/Declatim.

The reason for this restriction is structural. Each mirror element $m \in M$ admits a decomposition into its associated monadic elements in $\mathcal{E}$, and any admissible injection must preserve this correspondence. Equivalently, for every function in $F$ either the unsplit element $m$ or exactly one of its associated monadic refinements must be present, uniformly across all types.

Index-2 subgroups not associated with converse dichotomies (these are the *vector* dichotomies, which when intersected define the 'Challenge Response' tetrachotomy) fail to satisfy this condition, as they induce splittings that cannot be reconciled with the monadic decomposition of elements in $M$. Consequently, no other index-2 subgroup of $\mathbb{S}$ satisfies the uniform monadic-refinement constraint above.

## Classification Proposal of the V-Models

Model $\text{V}[\mathbb{S}]$ is the baseline Model V: $\mathbb{S} \cong D_{4} \times \mathbb{Z}_{2}$ acting transitively on the 8 functions, with the information blocks.

Each Model $\text{V}[C_{i}]$ below has two orbits. The action on each sheet is regular.

|       Model       |   Dichotomy preserved   |                 $C_i$                  |                                 Use                                 |
| :---------------: | :---------------------: | :------------------------------------: | :-----------------------------------------------------------------: |
| $\text{V}[C_{1}]$ |   Irrational/Rational   |            $\mathbb{Z}_2^3$            |                             Theoretical                             |
| $\text{V}[C_{2}]$ | Extroverted/Introverted |                $D_{4}$                 |                             Theoretical                             |
| $\text{V}[C_{3}]$ |     Process/Result      | $\mathbb{Z}_{2} \times \mathbb{Z}_{4}$ | SCS for Model A; School of Humanitarian Socionics (SHS) for Model G |
| $\text{V}[C_{4}]$ |  Positivist/Negativist  |                $D_{4}$                 |                             Theoretical                             |

# Further Reading / References

- [[Dichotomy Table (Semidual Mirage HEF)]]
- https://en.wikipedia.org/wiki/Bijection,_injection_and_surjection
- [https://drive.google.com/file/d/1qbUsbxJyXBlsOIIcm96fJA9xfOorDA_4/view?usp=drivesdk](https://drive.google.com/file/d/1qbUsbxJyXBlsOIIcm96fJA9xfOorDA_4/view?usp=drivesdk "https://drive.google.com/file/d/1qbUsbxJyXBlsOIIcm96fJA9xfOorDA_4/view?usp=drivesdk")