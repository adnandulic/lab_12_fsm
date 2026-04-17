# Number Theory: Addition

In this lab, you’ve learned about One Hot and Binary state machines and how to build them.

## Rubric

| Item | Description | Value |
| ---- | ----------- | ----- |
| Summary Answers | Your writings about what you learned in this lab. | 25% |
| Question 1 | Your answers to the question | 25% |
| Question 2 | Your answers to the question | 25% |
| Question 3 | Your answers to the question | 25% |

## Name
Shadrick Zulu & Adnan Dulic
## Summary

## Lab Questions

### Compare and contrast One Hot and Binary encodings
The One  Hot encoding works with a bunch of DFFs taking in outputs from previous DFFs to influence the output of each subsequent DFF. One Hot is based upon the output of the previous DFF and since states can go between multiple other states, we can use simple algebra and logic to determine which state the output will go to. 

Binary works in a similar way in which it only uses three DFFs as opposed to the six DFFs of One Hot with the outputs and conditions for moving to the next DFF being influenced by the three wide bit State input. It is similar to how One Hot works but the DFFs are cut in half and the conditions to move on are influenced by what each three wide bit is.
### Which method did your team find easier, and why?
One Hot was a significantly easier method to work on as the multiple DFFs can link together to influence one another. Furthermore, any rerouting done by the FSM can be done with basic logic at the bottom that can immediately reroute.
### In what conditions would you have to use one over the other? Think about resource utilization on the FPGA.
Binary encoding works best when there is a small number of states where each bit can be used to get to the next state similar to how we specifically looked for Next[0], Next[1], and Next[2].

One-Hot encoding can be used when you have a large number of states as it can reduce the amount of flip flops and logic used. In this lab, the DFFs were used for each state with equations at the bottom used to tell the signal where to switch to.

