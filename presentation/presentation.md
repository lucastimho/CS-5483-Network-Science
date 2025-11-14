---
marp: true
theme: default
paginate: true
header: '**Influence Maximization on Temporal Networks**'
footer: '**Lucas Ho** | Network Science | Yanchenko, Murata, and Holme (2024)'
style: |
  section {
    background: #ffffff;
    color: #2c3e50;
    font-family: 'Georgia', 'Times New Roman', serif;
    font-size: 1.15em;
    line-height: 1.5;
  }
  h1 {
    color: #1a237e;
    font-size: 2.2em;
    border-bottom: 3px solid #3949ab;
    padding-bottom: 0.3em;
    margin-bottom: 0.8em;
    font-weight: 600;
  }
  h2 {
    color: #283593;
    font-size: 1.8em;
    border-left: 4px solid #3949ab;
    padding-left: 0.5em;
    margin-top: 0.5em;
    margin-bottom: 0.8em;
    font-weight: 600;
  }
  h3 {
    color: #3949ab;
    font-size: 1.4em;
    margin-top: 0.5em;
    margin-bottom: 0.5em;
    font-weight: 600;
  }
  strong {
    color: #1a237e;
    font-weight: 600;
  }
  code {
    background: #f5f5f5;
    color: #c7254e;
    padding: 0.2em 0.4em;
    border-radius: 3px;
    font-family: 'Courier New', monospace;
  }
  .columns {
    display: grid;
    grid-template-columns: repeat(2, minmax(0, 1fr));
    gap: 1.5rem;
  }
  .highlight-box {
    background: #e3f2fd;
    border: 2px solid #1976d2;
    border-left: 5px solid #1976d2;
    border-radius: 4px;
    padding: 1em;
    margin: 0.8em 0;
    font-size: 1.05em;
  }
  .warning-box {
    background: #fff3e0;
    border: 2px solid #f57c00;
    border-left: 5px solid #f57c00;
    border-radius: 4px;
    padding: 1em;
    margin: 0.8em 0;
    font-size: 1.05em;
  }
  .info-box {
    background: #f3e5f5;
    border: 2px solid #7b1fa2;
    border-left: 5px solid #7b1fa2;
    border-radius: 4px;
    padding: 1em;
    margin: 0.8em 0;
    font-size: 1.05em;
  }
  ul, ol {
    margin: 0.5em 0;
    padding-left: 1.5em;
  }
  li {
    margin: 0.4em 0;
  }
---

<!-- _class: lead -->
<!-- _paginate: false -->

# Influence Maximization on Temporal Networks
## A Review

**Lucas Ho**

*Based on the review by Yanchenko, Murata, and Holme (2024)*  
*Applied Network Science*

---

## The Paper

<div class="highlight-box">

**Influence maximization on temporal networks: a review**

</div>

- Provides a framework for understanding methods to maximize influence spread
- Addresses networks with constantly changing structure over time
- Critical for understanding diffusion in dynamic systems

---

## Motivation

<div class="columns">

<div>

### The Core Problem

Most real-world networked systems exhibit **profound temporal variation**:

- Social networks
- Biological networks
- Links form and disappear dynamically

<div class="info-box">

**Temporal dynamism is essential** — it greatly impacts diffusion rate and extent.

</div>

</div>

<div>

### The Influence Maximization (IM) Problem

Select a small **seed set** of nodes to maximize influence spread.

<div class="warning-box">

**Three Critical Challenges:**

1. Calculating expected influence spread is **#P-hard**
2. Selecting optimal seed set is **NP-hard**
3. Managing dynamic edge sets and diffusion processes

</div>

</div>

</div>

---

## Formalization

<div class="columns">

<div>

### Temporal Network Representation

<div class="info-box">

**G** = (G₀, ..., G_{T-1})

A sequence of graph snapshots

</div>

### Diffusion Mechanisms

- **IC**: Independent Cascade
- **LT**: Linear Threshold  
- **SIR**: Susceptible-Infected-Recovered

**Total influence spread**:  
σ(S) = expected number of influenced nodes for seed set S

</div>

<div>

### The Submodularity Challenge

<div class="warning-box">

- Classic greedy algorithm relies on **submodularity** (diminishing returns)
- In temporal networks, submodularity is **often violated**
- SIR model loses submodularity when recovery probability **μ > 0**
- Raises questions about greedy performance guarantees

</div>

</div>

</div>

---

## Methodological Paradigms

### Two Main Approaches

<div class="columns">

<div class="highlight-box">

**1. Single Seeding**

- All seed nodes activated at **t=0**
- Direct extension of static problem
- Fixed time activation

</div>

<div class="info-box">

**2. Multiple Seeding**

- Nodes activated at different time points
- Seed set updated as network evolves
- Includes:
  - Sequential seeding
  - Maintenance seeding
  - Node probing

</div>

</div>

---

## Single Seeding Strategies

### Three Strategic Approaches

<div class="columns">

<div>

**1. Greedy Algorithm**

<div class="highlight-box">

**Gold Standard**

- Computationally intensive
- Monte Carlo simulations
- Calculates marginal gain

</div>

**2. Probability-based Approximation**

<div class="info-box">

- Efficiently estimates σ(S)
- Calculates πᵢ(t) activation probability
- **2 orders of magnitude faster**
- Preferred for practitioners

</div>

</div>

<div>

**3. Node Ranking Heuristics**

<div class="warning-box">

- Fastest approach
- Dynamic centrality or entropy
- No theoretical guarantees
- Can suffer from overlap

</div>

</div>

</div>

---

## Single Seeding: Key Finding

<div class="highlight-box" style="font-size: 1.2em; padding: 1.5em;">

Greedy loses theoretical guarantee but is **empirically effectively submodular** — yields results within **97% of optimal** on real-world networks

</div>

---

## Multiple Seeding Strategies

<div class="columns">

<div>

**1. Sequential Seeding**

<div class="highlight-box">

- Activate nodes one at a time
- For long processes (T large): **sequential > single seeding**
- **Optimal strategy** for any temporal graph

</div>

**2. Maintenance Seeding**  
*(Dynamic Tracking)*

<div class="info-box">

- Essential for highly dynamic networks
- Seed set **Sₜ** updated at each time step **t**
- Uses interchange heuristic
- Guaranteed approximation ratio

</div>

</div>

<div>

**3. Node Probing**

<div class="warning-box">

- Most practical for unknown topologies
- Select subset to probe
- Observe neighborhoods
- Use partial information for IM seeding

</div>

<div class="info-box">

**Applications:**
- Large online networks
- Hard-to-reach populations

</div>

</div>

</div>

---

## Practical Utility & Challenges

<div class="warning-box">

### The Validation Gap

**Striking lack of empirical validation**

- No papers implement IM algorithms on dynamic networks in the field
- Closest examples: sequential seeding on assumed-static networks

</div>

### Real-World Application: HIV Awareness

<div class="info-box">

**Four Major Challenges:**

1. **Network Uncertainty**: Social network partially constructed
2. **Seed Uncertainty**: Youth may refuse training (probabilistic activation)
3. **Dynamic Revealing**: New network information collected during experiment
4. **Quantifying Spread**: Highly non-trivial measurement

</div>

---

## The Ex Post Assumption Problem

<div class="warning-box">

Most theoretical methods assume entire future topology **G₀, ..., G_{T-1}** is **known at t=0** — largely **unrealistic** for real-world applications

</div>

---

## Research Gaps

<div class="columns">

<div>

**1. The Ex Ante Problem**

<div class="warning-box">

- Algorithms for unknown future network evolution
- Move from ex post to predictive models

</div>

**2. Reverse Reachable (RR) Sketches**

<div class="info-box">

- State-of-the-art for static IM
- Extension to temporal networks not straightforward
- Important research direction

</div>

**3. The Online Setting**

<div class="warning-box">

- Most methods require network aggregation (loses information)
- Need algorithms for continuous node/edge addition/deletion

</div>

</div>

<div>

**4. Model Misspecification**

<div class="warning-box">

- Effects of wrong diffusion model selection
- Standard models may grossly underestimate realistic spread

</div>

**5. Multiple Seeding under Uncertainty**

<div class="info-box">

- Sequential seeding with unknown graph snapshots
- Practically relevant open problem

</div>

</div>

</div>

---

## Future Directions

<div class="columns">

<div>

**1. Robust Ex Ante Models**

<div class="highlight-box">

- Machine learning (link prediction)
- Forecast network topology
- Improve seeding strategies

</div>

**2. Graph Neural Networks (GNNs)**

<div class="info-box">

- Recently applied to static IM
- Potential for efficient temporal IM solutions
- Deep learning for network analysis

</div>

</div>

<div>

**3. Influence Minimization**

<div class="warning-box">

- "Vaccination" problem
- Stopping rumor/disease spread
- Complex ethical and political decisions

</div>

**4. Quantifying Uncertainty**

<div class="info-box">

- Measures for uncertainty of optimal seed sets
- Determine if many seed sets yield comparable spread
- Assess criticality of absolute optimum

</div>

</div>

</div>

---

## Theoretical Analysis

<div class="columns">

<div>

### Influence Function Properties

<div class="highlight-box">

Greedy algorithm requires:

- **Monotonicity**: Addition of node never diminishes spread
- **Submodularity**: Diminishing returns for adding nodes

</div>

### Timing Sensitivity

<div class="info-box">

**Key Question**:  
Simultaneous seeding at **t=0** vs. sequential activation?

**Answer depends on diffusion model:**

- **Transient EIC model**: Timing-sensitive — favors sequential seeding
- One chance to propagate on transient active link

</div>

</div>

<div>

### SIR Model Complexity

<div class="warning-box">

- Influence function **not strictly submodular** when **μ > 0**
- Recovered state can "block" propagation paths

</div>

<div class="highlight-box">

**Empirical Finding**

Submodularity rarely violated — **effectively submodular** for applied purposes

</div>

</div>

</div>

---

<!-- _class: lead -->
<!-- _paginate: false -->

## Conclusion

### Key Takeaways

<div class="columns">

<div>

- Temporal networks require specialized IM approaches
- Single vs. multiple seeding trade-offs
- Theory-practice gap needs addressing

</div>

<div>

- Ex ante algorithms critical for real-world applications
- Empirical validation urgently needed
- Future: GNNs and ML-based approaches

</div>

</div>

---

<div style="text-align: center; padding-top: 2em;">

# Thank You

</div>

