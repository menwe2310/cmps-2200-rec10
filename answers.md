# CMPS 2200 Recitation 10

## Answers

**Name:** Menwe Okafor
**Name:**_________________________


Place all written answers from `recitation-10.md` here for easier grading.



- **1) (3 pts)** In star contraction, what is the probability that a vertex $v$ with degree $d$ is removed?
    - Each vertex flips a coin. v gets removed if it flips tails (making it a satellite) and at least one of its d neighbors flips heads, so it has a center to join. v flips tails with probability 1/2, and the chance that at least one neighbor flips heads is 1 − (1/2)^d. Which gives 
    P(v is removed) = (1/2)(1 − (1/2)^d) 
    
    When d = 1 this is 1/4, which matches the notes, and with more neighbors it only gets bigger. So any vertex with at least one neighbor gets removed with probability at least 1/4.

- **2) (2 pts)** Suppose I come up with a contraction algorithm that is guaranteed to reduce $|V|$ by 5 at each iteration. In Big-Oh notation, what is the worst-case number of iterations this contraction algorithm will have?
    - Removing 5 vertices per round means it takes about n/5 rounds to get through all n vertices, and n/5 is still O(n). That's worse than star contraction, which removes a constant fraction of the vertices each round and only needs O(log n) rounds.
