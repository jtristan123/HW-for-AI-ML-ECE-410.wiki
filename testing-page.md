```mermaid
sequenceDiagram
  participant GA_Python as GA Software (Python)
  participant LFSR_HW as LFSR (Verilog)
  participant Cocotb as cocotb Testbench
  participant VerilogSim as Icarus/Verilator
  participant SPI as SPI Bus

  GA_Python->>LFSR_HW: Request random (conceptual)
  note right of GA_Python: Swaps random.random() for hw_rand()

  GA_Python->>Cocotb: Send test harness (Python)
  Cocotb->>VerilogSim: Compile & run lfsr16.v
  VerilogSim->>LFSR_HW: Simulate LFSR logic
  LFSR_HW-->>VerilogSim: Output rnd_out bits

  VerilogSim-->>Cocotb: Return waveform results
  Cocotb-->>GA_Python: Validate correctness

  GA_Python->>SPI: (Future) Read rnd_out via SPI
  SPI-->>GA_Python: Random 16-bit word (hardware output)
```

```mermaid
sequenceDiagram
  participant User
  participant GA
  participant LFSR

  User->>GA: Run generation
  GA->>LFSR: Request random number
  LFSR-->>GA: Return 16-bit value
```

```diff 
- random.random() 
+ hw_rand() / 65536.0 
```


- random.random()
+ hw_rand() / 65536.0


```mermaid
gantt
  title Project Timeline
  section Simulation
    Setup      :a1, 2024-06-01, 3d
    Testing    :a2, after a1, 2d
```

<details>

```mermaid
flowchart TD
  A[Initialize Population] --> B[Evaluate Fitness]
  B --> C{Fitness == 0?}
  C -- No --> D[Select Parents → Mate → Mutate]
  D --> E[Form New Generation]
  E --> B
  C -- Yes --> F[Output Best Solution]
```
</details>

### Release checklist  
- [x] Tests pass  
- [ ] Update CHANGELOG  
- [ ] Tag v1.4.0  



<table align="right" width="35%">
<tr><td>

> 💡 **Quick tip**  
> Stash before you switch branches to avoid “would be overwritten” errors.

</td></tr></table>


<br></br>
## test
<details>
<summary>Why do we use Git-flow?</summary>

Because trunk-based makes Jim cry, that’s why.  
(Click again to collapse)
</details>

<details>


</details>

<table align="right">
  <tr><td align="center">
    <img src="https://github.com/user-attachments/assets/51ef10e1-c081-405a-a747-92be5e6f142a"
         title="Figure 1 – Output!"
         alt="Git branching workflow"><br>
    <em>Figure&nbsp;1 — GA.py Output</em>
  </td></tr>
</table>

<p>
**Git’s typical branching strategy lets contributors work in isolation while**
**the <code>main</code> branch stays deployable.  **
**New features are developed in short-lived branches, merged via pull requests,**
**and deleted once tested.  Release branches and hot-fix branches follow the**
**same pattern, giving you a clean, linear history on <code>main</code>.**
</p>

<p>
Because the table is using the old-school <code>align="right"</code> attribute,
browsers treat it like a floating element: it hugs the right margin and later
inline content flows alongside on the left. :contentReference[oaicite:0]{index=0}
</p>

<br clear="all">

<p>
Any content that comes after this clear-break will begin on a new line beneath
the image-and-caption block.
</p>




<table align="right">
  <tr><td align="center">
    <img src="https://github.com/user-attachments/assets/33623d0b-769c-4052-a0ab-698c6c630956"
         title="Figure 1 – Output!"
         alt="Git branching workflow"><br>
    <em>Figure&nbsp;1 — GA.py Output</em>
  </td></tr>
</table>

<p>

* find where to improve
* design chipset to improve speed
* The image on the right show the time and HW acceleration is only worth if less than T3
* measure and take to account all Ts (T5,T6,T7) make sure to benchmark 
<code>main</code>.

</p>

<p>
Because the table is using the old-school <code>align="right"</code> attribute,
browsers treat it like a floating element: it hugs the right margin and later
inline content flows alongside on the left.
</p>

<br clear="all">

<p>
Any content that comes after this clear-break will begin on a new line beneath
the image-and-caption block.
</p>

