FrozenLake code
### Use LLM to find bottlenecks
[project files](https://github.com/jtristan123/HW-for-AI-ML-ECE-410/tree/main/Challenge%20%2310%20identify%20bottlenecks)
### LLM to identiy bottlenecks

```for episode in range(num_episodes):
    state = env.reset()
    for t in range(max_steps):
        action = choose_action(Q, state)
        next_state, reward, done, _ = env.step(action)
        Q[state, action] = update_rule(…)
        state = next_state
        if done: break
```
the LLM idenity this
The pure‐Python loop overhead here—especially the inner loop run tens of thousands of times—dominates runtime. 
### does it make sense?
### HW implementation