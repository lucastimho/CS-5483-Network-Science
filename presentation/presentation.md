---
marp: true
theme: default
paginate: true
style: |
  @import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&display=swap');

  section {
    font-family: 'Inter', 'Segoe UI', system-ui, sans-serif;
    background: linear-gradient(135deg, #f5f7fa 0%, #ffffff 100%);
    color: #2c3e50;
    padding: 40px 60px 35px 60px;
    overflow: visible;
  }

  h1 {
    color: #1a237e;
    border-bottom: 4px solid #3f51b5;
    padding-bottom: 10px;
    margin-bottom: 20px;
    font-weight: 700;
    font-size: 2em;
    letter-spacing: -0.5px;
  }

  h2 {
    color: #283593;
    margin-top: 8px;
    margin-bottom: 10px;
    font-weight: 600;
    font-size: 1.3em;
    border-left: 5px solid #5c6bc0;
    padding-left: 12px;
  }

  h3 {
    color: #3949ab;
    font-weight: 600;
    font-size: 1em;
    margin-top: 6px;
    margin-bottom: 6px;
  }

  ul, ol {
    line-height: 1.4;
    margin: 6px 0;
  }

  li {
    margin: 3px 0;
    padding-left: 5px;
  }

  strong {
    color: #1a237e;
    font-weight: 600;
  }

  code {
    background-color: #e8eaf6;
    color: #1a237e;
    padding: 3px 8px;
    border-radius: 4px;
    font-family: 'Consolas', 'Monaco', monospace;
    font-size: 0.9em;
  }

  table {
    border-collapse: collapse;
    width: 100%;
    margin: 15px 0;
    box-shadow: 0 2px 8px rgba(0,0,0,0.1);
    border-radius: 8px;
    overflow: hidden;
    font-size: 0.95em;
  }

  th {
    background: linear-gradient(135deg, #3f51b5 0%, #5c6bc0 100%);
    color: white;
    padding: 12px;
    text-align: left;
    font-weight: 600;
  }

  td {
    padding: 10px 12px;
    border-bottom: 1px solid #e0e0e0;
  }

  tr:last-child td {
    border-bottom: none;
  }

  tr:nth-child(even) {
    background-color: #f5f5f5;
  }

  tr:hover {
    background-color: #e8eaf6;
    transition: background-color 0.2s;
  }

  blockquote {
    border-left: 4px solid #5c6bc0;
    padding-left: 20px;
    margin: 20px 0;
    color: #424242;
    font-style: italic;
  }

  section.title {
    background: linear-gradient(135deg, #1a237e 0%, #3f51b5 50%, #5c6bc0 100%);
    color: white;
    text-align: center;
    display: flex;
    flex-direction: column;
    justify-content: center;
  }

  section.title h1 {
    color: white;
    border: none;
    font-size: 2.8em;
    margin-bottom: 30px;
  }

  section.title p {
    font-size: 1.3em;
    opacity: 0.95;
    margin: 10px 0;
  }

  section.title strong {
    color: white;
    font-size: 1.1em;
  }
---

<!-- _class: title -->

# Influence Maximization on Temporal Networks

## A Review

**Eric Yanchenko, Tsuyoshi Murata, Petter Holme**

_Applied Network Science, 2024_  
_DOI: 10.1007/s41109-024-00625-3_

---

## Title and Citation

<div style="background: #e8eaf6; padding: 15px; border-radius: 10px; margin: 10px 0; font-size: 0.9em; line-height: 1.5;">

**Paper Title:** Influence maximization on temporal networks: a review

**Authors:**

- Eric Yanchenko
- Tsuyoshi Murata
- Petter Holme

**Publication:**

- **Journal:** Applied Network Science
- **Year:** 2024
- **DOI:** 10.1007/s41109-024-00625-3

**Type:** Review Paper

</div>

---

## Motivation & Problem Statement

### Research Significance

<div style="display: grid; grid-template-columns: 1fr 1fr; gap: 4px; margin: 3px 0;">

<div style="background: #fff3e0; padding: 6px; border-radius: 6px; border-left: 3px solid #ff9800; font-size: 0.72em; line-height: 1.2;">

**Temporal dynamics in real-world networks**

Most real-world networks exhibit significant temporal variation

</div>

<div style="background: #e1f5fe; padding: 6px; border-radius: 6px; border-left: 3px solid #03a9f4; font-size: 0.72em; line-height: 1.2;">

**Temporal ordering effects**

The temporal sequence of interactions substantially impacts information diffusion processes

</div>

<div style="background: #f3e5f5; padding: 6px; border-radius: 6px; border-left: 3px solid #9c27b0; font-size: 0.72em; line-height: 1.2;">

**Limitations of static network models**

Traditional algorithms assume static topologies, failing to capture temporal dynamics

</div>

<div style="background: #e8f5e9; padding: 6px; border-radius: 6px; border-left: 3px solid #4caf50; font-size: 0.72em; line-height: 1.2;">

**Practical applications**

<div style="margin-top: 2px; line-height: 1.15;">
- Viral marketing campaigns
- Information dissemination
- Public health interventions
- Rumor control
</div>

</div>

</div>

---

## Motivation & Problem Statement (cont.)

### Research Challenges

<div style="display: flex; flex-direction: column; gap: 8px; margin: 3px 0 0 0;">

<div style="background: linear-gradient(90deg, #e3f2fd 0%, #ffffff 100%); padding: 9px; border-radius: 8px; border-left: 5px solid #2196f3; font-size: 0.78em; line-height: 1.25;">

**1. Time-dependent connectivity**

Network topology varies temporally as edges appear and disappear over time

</div>

<div style="background: linear-gradient(90deg, #f1f8e9 0%, #ffffff 100%); padding: 9px; border-radius: 8px; border-left: 5px solid #8bc34a; font-size: 0.78em; line-height: 1.25;">

**2. Temporal ordering constraints**

The temporal sequence of interactions fundamentally affects diffusion dynamics

</div>

<div style="background: linear-gradient(90deg, #fff3e0 0%, #ffffff 100%); padding: 9px; border-radius: 8px; border-left: 5px solid #ff9800; font-size: 0.78em; line-height: 1.25;">

**3. Computational complexity**

Temporal network representations introduce additional complexity compared to static models

</div>

<div style="background: linear-gradient(90deg, #fce4ec 0%, #ffffff 100%); padding: 9px; border-radius: 8px; border-left: 5px solid #e91e63; font-size: 0.78em; line-height: 1.25;">

**4. Scalability requirements**

Real-world networks are characterized by large scale and continuous temporal evolution

</div>

</div>

---

## Background

### Influence Maximization in Static Networks

<div style="background: #f5f5f5; padding: 20px; border-radius: 10px; margin: 15px 0; border: 2px solid #e0e0e0; font-size: 0.95em;">

**Problem formulation**

Given a network _G_ and budget _k_, select _k_ nodes (seed set) to maximize expected influence spread under a specified diffusion model

**Computational complexity**

Established as **NP-hard** optimization problem

**Algorithmic approaches:**

- Greedy algorithms with Monte Carlo simulation
- CELF (Cost-Effective Lazy Forward) optimization
- Heuristic approaches based on centrality measures

</div>

---

## Background (cont.)

### Temporal Network Representation

<div style="display: grid; grid-template-columns: 1fr 1fr; gap: 10px; margin: 8px 0;">

<div style="background: #e8eaf6; padding: 10px; border-radius: 8px; font-size: 0.8em; line-height: 1.35;">

**Formal definition**

Networks where edges are annotated with temporal information (timestamps or time intervals)

**Representation methods:**

- Time-ordered edge lists
- Time-sliced network snapshots
- Temporal motif structures

</div>

<div style="background: #e0f2f1; padding: 10px; border-radius: 8px; font-size: 0.8em; line-height: 1.35;">

**Key temporal properties**

- Temporal burstiness patterns
- Time-respecting paths
- Temporal reachability sets

</div>

</div>

---

## Background (cont.)

### Diffusion Models

<div style="display: flex; flex-direction: column; gap: 12px; margin: 15px 0;">

<div style="background: #fff9c4; padding: 15px; border-radius: 8px; border: 2px solid #fdd835; font-size: 0.95em;">

**1. Independent Cascade (IC) Model**

- Each activated node attempts to activate neighbors with specified probabilities
- Activation occurs independently for each edge

</div>

<div style="background: #c8e6c9; padding: 15px; border-radius: 8px; border: 2px solid #66bb6a; font-size: 0.95em;">

**2. Linear Threshold (LT) Model**

- Nodes activate when cumulative influence from neighbors exceeds a threshold
- Influence is weighted by edge weights

</div>

<div style="background: #bbdefb; padding: 15px; border-radius: 8px; border: 2px solid #42a5f5; font-size: 0.95em;">

**3. Temporal Extensions**

Incorporate time delays and temporal constraints on activation windows

</div>

</div>

---

## Methodology

### Core Methodological Approaches

<div style="display: grid; grid-template-columns: 1fr 1fr; gap: 18px; margin: 15px 0;">

<div style="background: linear-gradient(135deg, #e1bee7 0%, #f3e5f5 100%); padding: 18px; border-radius: 10px; box-shadow: 0 4px 6px rgba(0,0,0,0.1); font-size: 0.95em;">

**1. Snapshot-based Methods**

- Aggregate temporal network into discrete time slices
- Apply static influence maximization algorithms to each temporal snapshot
- Aggregate results across temporal snapshots

</div>

<div style="background: linear-gradient(135deg, #90caf9 0%, #e3f2fd 100%); padding: 18px; border-radius: 10px; box-shadow: 0 4px 6px rgba(0,0,0,0.1); font-size: 0.95em;">

**2. Path-based Methods**

- Consider time-respecting paths in the temporal network
- Compute temporal reachability sets
- Optimize seed selection based on temporal reachability analysis

</div>

</div>

---

## Methodology (cont.)

### Algorithmic Strategies

<div style="display: grid; grid-template-columns: 1fr 1fr; gap: 15px; margin: 15px 0;">

<div style="background: #fff3e0; padding: 15px; border-radius: 8px; border-top: 4px solid #ff9800; font-size: 0.95em;">

**Temporal Greedy Algorithms**

- Extend classical greedy algorithms to temporal network settings
- Incorporate temporal ordering constraints in influence spread computation
- Employ temporal Monte Carlo simulation techniques

</div>

<div style="background: #e8f5e9; padding: 15px; border-radius: 8px; border-top: 4px solid #4caf50; font-size: 0.95em;">

**Heuristic Approaches**

- Temporal degree centrality measures
- Temporal betweenness centrality metrics
- Temporal closeness centrality computations
- Burst-based temporal metrics

</div>

</div>

---

## Methodology (cont.)

### Temporal Diffusion Models

<div style="display: flex; flex-direction: column; gap: 15px; margin: 15px 0;">

<div style="background: linear-gradient(90deg, #e3f2fd 0%, #ffffff 100%); padding: 16px; border-radius: 8px; border-left: 6px solid #2196f3; font-size: 0.95em;">

**Temporal Independent Cascade (TIC)**

- Activation probabilities are time-dependent
- Influence decay functions incorporate temporal factors
- Temporal constraints define activation windows

</div>

<div style="background: linear-gradient(90deg, #f1f8e9 0%, #ffffff 100%); padding: 16px; border-radius: 8px; border-left: 6px solid #8bc34a; font-size: 0.95em;">

**Temporal Linear Threshold (TLT)**

- Activation thresholds exhibit temporal variation
- Influence accumulation follows temporal dynamics
- Edge weights are time-dependent

</div>

</div>

---

## Methodology (cont.)

### Computational Considerations

<div style="background: #fafafa; padding: 18px; border-radius: 10px; margin: 15px 0; border: 1px solid #e0e0e0; font-size: 0.95em;">

<div style="display: grid; grid-template-columns: 1fr 1fr; gap: 12px;">

<div style="line-height: 1.5;">
- <strong>Computational complexity</strong>: Exponential time complexity in worst-case scenarios

- <strong>Approximation algorithms</strong>: Achieve (1-1/e) approximation guarantees under submodularity assumptions
</div>

<div style="line-height: 1.5;">
- <strong>Sampling techniques</strong>: Employed to reduce computational overhead

- <strong>Scalability</strong>: Development of methods suitable for large-scale network analysis

- <strong>Online algorithms</strong>: Designed for streaming temporal network data
</div>

</div>

</div>

---

## Results and Findings

### Key Contributions

<div style="display: grid; grid-template-columns: 1fr 1fr; gap: 15px; margin: 15px 0;">

<div style="background: #e8eaf6; padding: 15px; border-radius: 8px; text-align: center; font-size: 0.95em;">

**1. Comprehensive Taxonomy**

Systematic classification of temporal influence maximization approaches

</div>

<div style="background: #e0f2f1; padding: 15px; border-radius: 8px; text-align: center; font-size: 0.95em;">

**2. Comparative Framework**

Structured framework for evaluating different methodological approaches

</div>

<div style="background: #fff3e0; padding: 15px; border-radius: 8px; text-align: center; font-size: 0.95em;">

**3. Performance Analysis**

Empirical evaluation across diverse network types and characteristics

</div>

<div style="background: #fce4ec; padding: 15px; border-radius: 8px; text-align: center; font-size: 0.95em;">

**4. Research Gap Identification**

Systematic identification of limitations and gaps in current research

</div>

</div>

---

## Results and Findings (cont.)

### Empirical Findings

<div style="display: flex; flex-direction: column; gap: 12px; margin: 15px 0;">

<div style="background: linear-gradient(90deg, #c8e6c9 0%, #ffffff 100%); padding: 14px; border-radius: 8px; border-left: 5px solid #4caf50; font-size: 0.95em;">

**Temporal methods demonstrate superior performance**

Incorporating temporal dynamics yields improved influence spread compared to static approaches

</div>

<div style="background: linear-gradient(90deg, #bbdefb 0%, #ffffff 100%); padding: 14px; border-radius: 8px; border-left: 5px solid #2196f3; font-size: 0.95em;">

**Path-based approaches**

Exhibit higher accuracy at the cost of increased computational complexity

</div>

<div style="background: linear-gradient(90deg, #fff9c4 0%, #ffffff 100%); padding: 14px; border-radius: 8px; border-left: 5px solid #fbc02d; font-size: 0.95em;">

**Snapshot methods**

Provide favorable trade-offs between accuracy and computational efficiency

</div>

<div style="background: linear-gradient(90deg, #f8bbd0 0%, #ffffff 100%); padding: 14px; border-radius: 8px; border-left: 5px solid #e91e63; font-size: 0.95em;">

**Network-dependent performance**

Method performance exhibits significant variation across different network types and characteristics

</div>

</div>

---

## Results and Findings (cont.)

### Performance Trade-offs

<div style="margin: 15px 0;">

| Approach           | Accuracy   | Efficiency | Scalability |
| ------------------ | ---------- | ---------- | ----------- |
| **Exact Temporal** | High       | Low        | Poor        |
| **Snapshot-based** | Medium     | Medium     | Good        |
| **Heuristic**      | Low-Medium | High       | Excellent   |

</div>

---

## Results and Findings (cont.)

### Key Insights

<div style="display: grid; grid-template-columns: 1fr 1fr; gap: 12px; margin: 15px 0;">

<div style="background: #e1f5fe; padding: 14px; border-radius: 8px; font-size: 0.95em;">

**1. Temporal ordering significance**

Early activation timing can produce cascading effects in influence propagation

</div>

<div style="background: #f3e5f5; padding: 14px; border-radius: 8px; font-size: 0.95em;">

**2. Network evolution considerations**

Methodological approaches must account for temporal topology changes

</div>

<div style="background: #fff3e0; padding: 14px; border-radius: 8px; font-size: 0.95em;">

**3. Context-dependent performance**

Optimal method selection depends on specific network characteristics

</div>

<div style="background: #e8f5e9; padding: 14px; border-radius: 8px; font-size: 0.95em;">

**4. Empirical validation requirements**

Additional empirical studies are needed to validate theoretical findings

</div>

</div>

---

## Critical Reflection

### Strengths

<div style="display: grid; grid-template-columns: 1fr 1fr; gap: 12px; margin: 15px 0;">

<div style="background: #c8e6c9; padding: 14px; border-radius: 8px; border-top: 4px solid #4caf50; font-size: 0.95em;">

**Comprehensive coverage**

Systematic review encompassing a wide range of methodological approaches

</div>

<div style="background: #bbdefb; padding: 14px; border-radius: 8px; border-top: 4px solid #2196f3; font-size: 0.95em;">

**Clear taxonomic organization**

Well-structured classification framework for existing methods

</div>

<div style="background: #fff9c4; padding: 14px; border-radius: 8px; border-top: 4px solid #fbc02d; font-size: 0.95em;">

**Practical relevance**

Addresses real-world application domains and use cases

</div>

<div style="background: #f8bbd0; padding: 14px; border-radius: 8px; border-top: 4px solid #e91e63; font-size: 0.95em;">

**Current research integration**

Incorporates recent developments and state-of-the-art methods

</div>

</div>

---

## Critical Reflection (cont.)

### Limitations

<div style="display: flex; flex-direction: column; gap: 12px; margin: 15px 0;">

<div style="background: #ffebee; padding: 14px; border-radius: 8px; border-left: 5px solid #f44336; font-size: 0.95em;">

**Limited empirical validation**

Insufficient real-world case studies and empirical evaluations

</div>

<div style="background: #fff3e0; padding: 14px; border-radius: 8px; border-left: 5px solid #ff9800; font-size: 0.95em;">

**Scalability constraints**

Many existing methods exhibit limited scalability to very large network instances

</div>

<div style="background: #fce4ec; padding: 14px; border-radius: 8px; border-left: 5px solid #e91e63; font-size: 0.95em;">

**Parameter sensitivity**

Method performance demonstrates significant dependence on parameter configuration

</div>

<div style="background: #e1bee7; padding: 14px; border-radius: 8px; border-left: 5px solid #9c27b0; font-size: 0.95em;">

**Residual static assumptions**

Some approaches retain assumptions from static network models

</div>

</div>

---

## Critical Reflection (cont.)

### Research Gaps

<div style="display: grid; grid-template-columns: 1fr 1fr; gap: 10px; margin: 10px 0;">

<div style="background: #e8eaf6; padding: 12px; border-radius: 8px; font-size: 0.85em; line-height: 1.4;">

**1. Theoretical analysis**

Additional approximation ratio analyses and theoretical guarantees are required

</div>

<div style="background: #e0f2f1; padding: 12px; border-radius: 8px; font-size: 0.85em; line-height: 1.4;">

**2. Dynamic seed selection**

Current methods predominantly select seed sets at a single temporal point

</div>

<div style="background: #fff3e0; padding: 12px; border-radius: 8px; font-size: 0.85em; line-height: 1.4;">

**3. Multi-objective optimization**

Need for frameworks balancing influence maximization, cost constraints, and temporal considerations

</div>

<div style="background: #fce4ec; padding: 12px; border-radius: 8px; font-size: 0.85em; line-height: 1.4;">

**4. Uncertainty handling**

Methods must account for incomplete or uncertain temporal network data

</div>

</div>

---

## Critical Reflection (cont.)

### Future Research Directions

<div style="display: grid; grid-template-columns: 1fr 1fr; gap: 6px; margin: 5px 0;">

<div style="background: linear-gradient(135deg, #c8e6c9 0%, #e8f5e9 100%); padding: 8px; border-radius: 8px; font-size: 0.8em; line-height: 1.25;">
<strong>Adaptive algorithms</strong>

Development of methods that learn and adapt to network dynamics

</div>

<div style="background: linear-gradient(135deg, #bbdefb 0%, #e3f2fd 100%); padding: 8px; border-radius: 8px; font-size: 0.8em; line-height: 1.25;">
<strong>Streaming algorithms</strong>

Real-time influence maximization for continuously evolving networks

</div>

<div style="background: linear-gradient(135deg, #fff9c4 0%, #fffde7 100%); padding: 8px; border-radius: 8px; font-size: 0.8em; line-height: 1.25;">
<strong>Multi-layer temporal networks</strong>

Extension of methods to multiplex and multi-layer temporal network structures

</div>

<div style="background: linear-gradient(135deg, #f8bbd0 0%, #fce4ec 100%); padding: 8px; border-radius: 8px; font-size: 0.8em; line-height: 1.25;">
<strong>Fairness considerations</strong>

Integration of fairness constraints to ensure diverse seed selection

</div>

<div style="background: linear-gradient(135deg, #e1bee7 0%, #f3e5f5 100%); padding: 8px; border-radius: 8px; grid-column: 1 / -1; font-size: 0.8em; line-height: 1.25;">
<strong>Privacy-preserving methods</strong>

Development of methods suitable for sensitive network data

</div>

</div>

---

## Critical Reflection (cont.)

### Recommended Future Work

<div style="display: flex; flex-direction: column; gap: 8px; margin: 8px 0;">

<div style="background: #e8eaf6; padding: 10px; border-radius: 8px; border-left: 5px solid #3f51b5; font-size: 0.85em; line-height: 1.4;">
<strong>1. Benchmark datasets</strong>

Development of standardized temporal network datasets for comparative evaluation

</div>

<div style="background: #e0f2f1; padding: 10px; border-radius: 8px; border-left: 5px solid #009688; font-size: 0.85em; line-height: 1.4;">
<strong>2. Unified framework</strong>

Construction of a general theoretical framework for temporal influence maximization

</div>

<div style="background: #fff3e0; padding: 10px; border-radius: 8px; border-left: 5px solid #ff9800; font-size: 0.85em; line-height: 1.4;">
<strong>3. Theoretical analysis</strong>

Advancement of complexity analysis and approximation ratio results

</div>

<div style="background: #fce4ec; padding: 10px; border-radius: 8px; border-left: 5px solid #e91e63; font-size: 0.85em; line-height: 1.4;">
<strong>4. Empirical validation</strong>

Additional case studies across diverse application domains

</div>

<div style="background: #e1bee7; padding: 10px; border-radius: 8px; border-left: 5px solid #9c27b0; font-size: 0.85em; line-height: 1.4;">
<strong>5. Open-source implementations</strong>

Development of accessible software tools for practitioners

</div>

</div>

---

## Summary

<div style="background: linear-gradient(135deg, #667eea 0%, #764ba2 100%); color: white; padding: 25px; border-radius: 12px; margin: 15px 0; box-shadow: 0 8px 16px rgba(0,0,0,0.2);">

<div style="font-size: 1em; line-height: 1.7;">

- Temporal network models provide more accurate representations of real-world network dynamics

- Temporal influence maximization methods demonstrate improved accuracy compared to static approaches

- Fundamental trade-offs exist between solution accuracy and computational efficiency

- This represents an active research area with numerous open research questions

- Applications span multiple domains including social networks, epidemiology, and information systems

</div>

</div>

---

## References

<div style="background: #f5f5f5; padding: 20px; border-radius: 10px; margin: 15px 0; border-left: 6px solid #3f51b5; font-size: 0.95em;">

Yanchenko, E., Murata, T., & Holme, P. (2024). Influence maximization on temporal networks: a review. _Applied Network Science_. https://doi.org/10.1007/s41109-024-00625-3

</div>
