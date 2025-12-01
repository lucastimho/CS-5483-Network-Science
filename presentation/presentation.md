---
marp: true
theme: default
paginate: true
header: "Influence Maximization on Temporal Networks"
footer: "Lucas Ho"
math: mathjax
style: |
  section {
    font-size: 24px;
  }
  h1 {
    color: #2c3e50;
  }
  h2 {
    color: #34495e;
  }
  code {
    background-color: #f4f4f4;
    padding: 2px 6px;
    border-radius: 3px;
  }
---

<!-- _class: lead -->

# Influence Maximization on Temporal Networks

## A Review

**Yanchenko, Murata, and Holme**

---

# Introduction

## The Fundamental Problem

**Influence Maximization (IM):** How do we select a minimal set of nodes—a **seed set**—to achieve the maximal diffusion of information, product, or disease across a network?

## The Core Challenge

Networks are **not static**—they are inherently **temporal**. Links appear and dissipate over time.

## Today's Focus

- Challenges and algorithmic resolutions for IM in temporal networks
- Two main paradigms
- Mathematical proofs and critical assessment
- Real-world deployment failure points

<!-- Speaker Notes: Begin with a greeting and introduction. Speak clearly and confidently about the problem. Target: 1 minute 30 seconds -->

---

# Influence Maximization: Problem Formulation

## Complexity and Models

## Formal Definition

We seek the optimal set $\mathbf{S^*}$ that maximizes expected influence $\sigma(\mathbf{S})$.

## Computational Complexity

1. **NP-hard:** Finding globally optimal seed set $\mathbf{S^*}$
2. **#P-hard:** Calculating expected influence spread $\sigma(\mathbf{S})$ for many models

<!-- Speaker Notes: Define the IM function and immediately state the complexity class challenges. Target: 1 minute 00 seconds -->

---

# Core Diffusion Mechanisms

## Three Fundamental Models

- **Independent Cascade (IC):** Probabilistic, single activation opportunity
- **Susceptible-Infected-Recovered (SIR):** Epidemiological framework with recovery ($\mu > 0$)
- **Linear Threshold (LT):** Accumulation model with personal thresholds

<!-- Speaker Notes: Explain the three core diffusion mechanisms used to model influence spread. Target: 1 minute 00 seconds -->

---

# Static Networks: Submodularity

## Key Properties

The bedrock of static IM relies on:

- **Monotonicity**
- **Submodularity** (Principle of Diminishing Returns)

## Submodularity

The marginal gain from adding vertex $v$ to seed set $\mathbf{S}$ **decreases** as $\mathbf{S}$ grows larger.

<!-- Speaker Notes: Define submodularity using the simple concept of diminishing returns. Target: 1 minute 30 seconds -->

---

# The Greedy Algorithm Guarantee

## Submodularity Enables Greedy Optimization

Submodularity grants us an incredible tool: the **Greedy Algorithm**. By consistently choosing the vertex that offers the maximal marginal gain in the current step, we are given a powerful mathematical guarantee:

$$\sigma(S_{greedy}) \ge \left(1 - \frac{1}{e}\right) \cdot \sigma(S_{opt}) \approx 63.2\% \text{ of the global optimum}$$

## Core Implication

This computationally efficient approach assures a result **proximate to the theoretically intractable optimum**.

<!-- Speaker Notes: Present the formula and explain the guarantee. This is the mathematical core. Target: 1 minute 00 seconds -->

---

# Temporal Networks: Submodularity Breakdown

## The Temporal Dimension

Network sequence: $G = (G_0, G_1, \dots, G_{T-1})$

**The theoretical elegance breaks down.**

## Critical Finding

The mathematical guarantee is **forfeited** when applying the SIR model to temporal graphs with recovery ($\mu > 0$).

<!-- Speaker Notes: Explain why the previous proof fails. The key word is 'forfeited'—the guarantee is lost. Target: 1 minute 00 seconds -->

---

# Mechanism of Failure in Temporal Networks

## Why Submodularity Breaks Down

- Recovered nodes (state R) function as **irreversible path obstructions**
- Timing conflicts can cause crucial blockers to recover prematurely
- Marginal gain becomes unpredictable, violating diminishing returns

## Practical Consequence

We cannot rely on deterministic proof. We must use **empirical validation** for reliability.

<!-- Speaker Notes: Explain the mechanism of failure in detail. Target: 1 minute 00 seconds -->

---

# Single Seeding: Algorithmic Cost Comparison

## Trade-off Between Accuracy and Speed

Single Seeding algorithms are defined by a trade-off between accuracy and speed:

| Method Category               | Example Complexity | Description                                          |
| :---------------------------- | :----------------- | :--------------------------------------------------- |
| **Monte Carlo (Baseline)**    | $O(nmkR)$          | High cost, high accuracy, requires many **R** runs.  |
| **Probability Approximation** | $O(nmk)$           | Removes **R** factor, near-optimal performance.      |
| **Reverse Reachable (RR)**    | Near-linear        | Highest efficiency for massive graphs.               |
| **Node Ranking Heuristics**   | $O(m)$             | Fastest, but provides **no theoretical guarantees**. |

## The Challenge

For small networks, we choose the computationally expensive Monte Carlo method. For the massive scale of online social networks, we must move toward the $O(m)$ heuristics or near-linear RR sketches.

<!-- Speaker Notes: Present the trade-off table and explain the challenge of choosing the right method for different network scales. Target: 1 minute 30 seconds -->

---

# Single Seeding: Baseline and Approximation Methods

## Paradigm 1: Single Seeding

All $k$ seed nodes are activated at $t=0$.

## Monte Carlo Greedy Baseline

- **Most accurate procedure**
- Multiple MC simulations across entire temporal sequence
- Complexity: $O(nmkR)$
- **Computationally prohibitive** for large networks

<!-- Speaker Notes: Introduce the first paradigm: choosing all seeds at once. Discuss the Monte Carlo baseline method. Target: 1 minute 00 seconds -->

---

# Single Seeding: Probability-based Approximation

## Efficient Alternative to Monte Carlo

- Avoids full MC simulation
- Uses dynamic recurrence relation for activation probability $\pi_i(t)$
- Based on temporal neighbors from previous step
- Complexity: $O(nmk)$
- **Near-optimal performance** at much greater speed

<!-- Speaker Notes: Contrast with the Monte Carlo method and explain the approximation approach. Target: 1 minute 00 seconds -->

---

# Single Seeding: Reverse Reachable Sketches

## Scalability for Massive Graphs

**Designed for massive graph structures**

- Re-casts IM as a **Maximum Coverage problem**
- Simulates influence **backward** from random target node
- Near-linear time complexity in static context
- **Temporal Challenge:** Backward traversal must preserve chronological ordering

<!-- Speaker Notes: Discuss the RR Sketches method for scalability. Target: 1 minute 30 seconds -->

---

# Single Seeding: Node Ranking Heuristics

## Maximum Speed Approach

**Bypasses influence calculation entirely**

- Selects top $k$ vertices based on dynamic centrality metric
- **"Forgetting" Mechanisms:** Decay functions diminish weighting of older snapshots
- Complexity: $O(m)$
- **No theoretical performance guarantees**

<!-- Speaker Notes: Discuss the fastest heuristic methods. Target: 1 minute 00 seconds -->

---

# Multiple Seeding: Sequential Strategies

## Paradigm 2: Multiple Seeding

Strategy evolves across time steps.

## Sequential Seeding

- Focuses on **optimal timing** for a fixed set of seeds
- Staggered, sequential activation allows dissipation of prior influence
- Often optimal for exploiting dynamic linkages

<!-- Speaker Notes: Transition to the second paradigm—adaptive influence. Discuss sequential seeding. Target: 1 minute 00 seconds -->

---

# Multiple Seeding: Maintenance Strategies

## Perpetual Tracking of Influentials

- Perpetually tracks influentials
- Updates seed set $S_t$ at each time interval $t$
- Uses **Interchange Heuristics** (local search optimization)
- Swaps one node in/out based on marginal gain
- Approximation guarantee: within $1/2$ of optimal
- Complexity: $O(kn)$ amortized time per update

<!-- Speaker Notes: Explain maintenance seeding and interchange heuristics. Target: 1 minute 00 seconds -->

---

# Paradigm Comparison: Strategic Implications

## When to Choose One Paradigm Over the Other

The decision rests on three strategic factors:

### Budget Constraint

- **Single Seeding:** Ideal for one-time, limited-budget campaigns (e.g., a one-day advertisement), as the cost is fixed at $k$ seeds
- **Multiple Seeding:** Better for sustained campaigns, as the total seeding budget is $k \times T$ (or $k$ seeds per time step)

<!-- Speaker Notes: Discuss budget constraints as the first strategic factor. Target: 30 seconds -->

---

# Paradigm Comparison: Strategic Implications (Continued)

### Model Sensitivity

- Sequential Seeding performs best with models like **IC/SI** (where a node spreads once) as it maximizes unique opportunities
- Performs poorly with **LT models**, which rely on influence accumulation

### Network Knowledge

- Maintenance Seeding implicitly requires some knowledge of the network's future or assumes fast observability to effectively run the interchange heuristic at each step

<!-- Speaker Notes: Discuss model sensitivity and network knowledge requirements. Target: 1 minute 00 seconds -->

---

# Multiple Seeding: Node Probing

## Challenge: Networks with Unknown Topologies

- Observation is costly
- Select small subset of vertices to probe (observe neighborhoods)
- Acquire maximal information for efficacious seeding

<!-- Speaker Notes: Discuss the node probing challenge. Target: 1 minute 00 seconds -->

---

# Multiple Seeding: POMDP Framework

## Partially Observable Markov Decision Process (POMDP)

**Mandatory when network state is partially observable**

- Models sequential decision-making rigorously
- **Optimal Policy:** Maximizes expected long-term rewards
- Integrates sequential observations
- Maintains **belief state:** probability distribution across possible network configurations

<!-- Speaker Notes: This is a great place to emphasize the need for computer science frameworks to handle real-world uncertainty. Target: 1 minute 30 seconds -->

---

# The Critical Role of Temporal Time Scales

## Two Types of Time

A critical theoretical finding: the distinction between two types of time, and how the researcher's choice affects the outcome.

### Extrinsic Time

Based on absolute, clock-based units, such as seconds or hours between interactions.

### Intrinsic Time

Based purely on network events, such as the number of structural changes or transitions in the edge set.

<!-- Speaker Notes: Explain the distinction between extrinsic and intrinsic time. Target: 1 minute 00 seconds -->

---

# Temporal Time Scales: Research Finding

## Impact on Diffusion Behavior

Diffusion behavior is **highly sensitive** to this choice:

- **Extrinsic Time:** Topological changes in the network greatly affect diffusion
- **Intrinsic Time:** The diffusion mechanism itself is the dominant factor

**Time scale definition is not a mere detail—it fundamentally dictates the model's behavior.**

<!-- Speaker Notes: Emphasize how this choice fundamentally affects model behavior. Target: 1 minute 00 seconds -->

---

# Critical Analysis: Theory vs. Practice

## Critical Weakness: Epistemic Uncertainty

Most efficient algorithms assume **ex post knowledge**—knowing future network structure before diffusion starts.

**This is a critical deficiency for real-world applications.**

## Real-World Deployment Challenges

### HIV Awareness Case Study

1. **Network Uncertainty:** Topology is hidden, requires continuous sampling and inference
2. **Seed Activation Uncertainty:** Nodes may refuse to participate or comply
3. **Influence Quantification:** Extremely difficult to measure subtle behavioral changes

<!-- Speaker Notes: Dedicate this slide to the core weakness and use the case study to give it weight. Focus on the EX POST vs EX ANTE distinction. Target: 1 minute 30 seconds -->

---

# Critical Analysis: Conclusion

## The Gap Between Theory and Practice

Current methods excel in clean lab environments, but **often fail under real-world uncertainty**.

<!-- Speaker Notes: Emphasize the conclusion about the gap between theory and practice. Target: 30 seconds -->

---

# Future Research Directions

### 1. Ex Ante IM using Machine Learning

- Develop **Link Prediction algorithms** powered by Graph Neural Networks (GNNs)
- Keep the prediction stage lightweight so ML gains outweigh IM runtime cost
- Integrate these forecasts directly into the influence maximization pipeline

### 2. Algorithmic Optimization

- Adapt **Reverse Reachable (RR) Sketches** for dynamic environments
- Push toward near-linear scalability on temporal graphs

<!-- Speaker Notes: Emphasize ML forecasting plus runtime control, then the need to extend RR sketches to dynamic graphs. Target: 1 minute 00 seconds -->

---

# Future Research Directions (Continued)

### 3. Influence Minimization

- Explore the dual problem (e.g., vaccination strategies)
- Balance vaccinating the most vulnerable vs. the most connected—an ethical and computational tension

### 4. Uncertainty Quantification

- Produce uncertainty measures for recommended seed sets
- Report how sensitive optimal sets are to noise or small data errors

<!-- Speaker Notes: Cover the vaccination trade-offs and the need to quantify uncertainty in seed recommendations. Target: 30 seconds -->

---

# Conclusions

## Summary

1. **Temporal networks are essential** for achieving verisimilitude
2. **Dynamism annihilates** established theoretical properties of classical IM
3. **Computational science community** has responded with:
   - Scalable techniques (RR Sketches)
   - Robust sequential frameworks (POMDPs)

## Primary Unresolved Challenge

The practical transition from **theoretical ex post models** to **robust ex ante solutions** capable of performing optimally under conditions of **pervasive uncertainty**.

---

## Thank You

<!-- Speaker Notes: Conclude strongly and invite questions, making sure you hit the time target. Target: 1 minute 30 seconds -->
