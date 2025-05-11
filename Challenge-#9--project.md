Learning goals:
* • Understand the problem.
* • Answer the Heilmeier questions.
* • Analyze the algorithm, identify bottlenecks, generate data-flow graphs, profile the code, generate
* call graphs.
* • Draw a high-level block diagram and/or flow chart of your algorithm (unless you can find one online).
* • Get a first idea of what parts of your code would benefit from a HW acceleration.
## PROJECT INTRO
(later)
[Geeksforgeeks.org provided the genetic algorithms background and information](https://www.geeksforgeeks.org/genetic-algorithms/)

### Cprofile
_cProfile the code by Geeksforgeeks_
```         1110093 function calls (1110065 primitive calls) in 0.398 seconds

   Ordered by: cumulative time
   List reduced from 136 to 10 due to restriction <10>

   ncalls  tottime  percall  cumtime  percall filename:lineno(function)
      3/1    0.000    0.000    0.398    0.398 {built-in method builtins.exec}
        1    0.000    0.000    0.398    0.398 GA.py:1(<module>)
        1    0.021    0.021    0.396    0.396 GA.py:86(main)
    15030    0.125    0.000    0.289    0.000 GA.py:42(mate)
    62326    0.038    0.000    0.106    0.000 C:\Users\Skyline V2\AppData\Local\Programs\Python\Python312\Lib\random.py:341(choice)
    32266    0.010    0.000    0.065    0.000 GA.py:24(mutated_genes)
    62326    0.033    0.000    0.053    0.000 C:\Users\Skyline V2\AppData\Local\Programs\Python\Python312\Lib\random.py:242(_randbelow_with_getrandbits)
   315786    0.047    0.000    0.047    0.000 {method 'append' of 'list' objects}
   300600    0.033    0.000    0.033    0.000 {method 'random' of '_random.Random' objects}
    15130    0.005    0.000    0.025    0.000 GA.py:20(__init__)
```

<div style="overflow: auto;">
  <img
    src="https://github.com/user-attachments/assets/205b2b8f-18c4-4e62-9096-9f45b89420aa" 
    alt="Descriptive alt text" 
    style="float: right; margin: 0 0 1em 1em;"
    align="right"
  />
  <p>

* Most of the time is cumulatived at the mate function
* The profile clearly shows the mate method and its associated random number calls (random.choice, random.random) are the primary candidates for hardware acceleration
* Taking a closer look at the mate function we can see random.random being called more than a few times and the append function
  </p>
</div>
<br clear="all" />

## Where should I consider HW acceleration?
To answer this, we need to identify which part of the mate function is consuming the most time.

* Mating (crossover & mutation): Could benefit greatly from specialized hardware, potentially parallelizing crossover computations and random operations.

* Random number generation: Often a perfect candidate for hardware acceleration, especially with FPGA or dedicated chiplets.


Using snkaeviz to get an interactive visualization of the profiler
![snakeviz](https://github.com/user-attachments/assets/54e48b2f-c4d1-44cc-99b1-93b4a4cedaa0)
### Next up what HW accelerator?
The mate function High-Level Block Diagram (Draw by Chatgpt)
this is the block diagram of the mate algorithm and how it generates a new child
```       
          ┌─────────┐      ┌───────────────┐      ┌───────────┐
Parent1 → │ Register│─────▶│               │─────▶│           │
          └─────────┘      │               │       │           │
                           │   Gene-by-Gene│       │           │
          ┌─────────┐      │   Processing  │       │ Child Reg │
Parent2 → │ Register│─────▶│     Unit      │─────▶│           │
          └─────────┘      │               │       └───────────┘
                           │               │
                           └───────────────┘
                                    ▲
                                    │
                              ┌──────────┐
                              │  RNG     │
                              └──────────┘

```
I guess I shounld run a test to see what kind of arithmetic instructions
py_compile and dis and count how many of each instruction

# Gameplan
plan A:
Instead of using the random libary, we can replace it with a LSFR to generate the numbers


