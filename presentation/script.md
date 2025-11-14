Spoken Presentation Script: Influence Maximization on Temporal Networks

Title & Introduction (Target: 1 minute 30 seconds)

(Speaker Notes: Begin with a greeting and introduction. Speak clearly and confidently about the problem.)

Good day. My name is Lucas and I will be presenting a formal review of Influence Maximization on Temporal Networks, based on the work by Yanchenko, Murata, and Holme.

--- SLIDE ---

The fundamental problem in Network Science is Influence Maximization (IM): How do we select a minimal set of nodes—a seed set—to achieve the maximal diffusion of information, product, or disease across a network?

The core challenge is that the networks we study—whether they are social connections, contact graphs, or infrastructure links—are not static; they are inherently temporal. Links appear and dissipate over time.

This presentation focuses on the challenges and algorithmic resolutions required to execute IM in these dynamically varying temporal networks. We will cover the two main paradigms, examine their mathematical proofs, and critically assess the failure points of deployment in the real world.

--- SLIDE ---

The IM Problem: Complexity and Models (Target: 2 minutes 00 seconds)

(Speaker Notes: Define the IM function and immediately state the complexity class challenges.)

Let's begin with the formal definition. We are attempting to determine the optimal set $\mathbf{S^*}$ that maximizes the expected influence, $\sigma(\mathbf{S})$. This is computationally severe.

First, resolving the globally optimal seed set $\mathbf{S^*}$ is rigorously characterized as an NP-hard problem.

Second, the very act of calculating the expected influence spread $\sigma(\mathbf{S})$ for many models is classified within the complexity class #P-hard. This means even verifying the influence of a chosen set is difficult.

--- SLIDE ---

Influence Maximization: Problem Formulation

We use three core diffusion mechanisms to model this spread:

The Independent Cascade (IC) model, a probabilistic construct where an active node gets a single opportunity to activate a neighbor when the link is present.

The Susceptible-Infected-Recovered (SIR) model, an epidemiological framework where infected nodes can subsequently recover ($\mu > 0$), resulting in deactivation.

The Linear Threshold (LT) model, an accumulation model where a node activates only after the aggregated influence from its active neighbors supersedes a personal threshold.

--- SLIDE ---

The Static Foundation: Submodularity and the Greedy Guarantee (Target: 2 minutes 30 seconds)

(Speaker Notes: Slow down here. This is the mathematical core. Define submodularity using the simple concept of diminishing returns, then present the formula.)

The bedrock of static IM relies on two crucial properties of the influence function, $\sigma(\mathbf{S})$: Monotonicity and Submodularity.

Submodularity is the Principle of Diminishing Returns. It dictates that the marginal gain—that is, the additional influence obtained by adding a vertex $v$ to a seed set—must decrease as the seed set grows larger.

--- SLIDE ---

This submodularity property grants us an incredible tool: the Greedy Algorithm. By consistently choosing the vertex that offers the maximal marginal gain in the current step, we are given a powerful Mathematical Guarantee:

$$\sigma(S_{greedy}) \ge \left(1 - \frac{1}{e}\right) \cdot \sigma(S_{opt}) \approx 63.2\% \text{ of the global optimum}$$

The core implication is that this computationally efficient greedy choice assures a final result that is proximate to the true, theoretically intractable optimum.

--- SLIDE ---

Temporal Challenges: Submodularity Breakdown (Target: 1 minute 30 seconds)

(Speaker Notes: Explain why the previous proof fails. The key word is 'forfeited'—the guarantee is lost.)

Now we introduce the temporal dimension: the network sequence $G = (G_0, G_1, \dots, G_{T-1})$. This dynamism is where the theoretical elegance breaks down.

The most critical finding is that the mathematical guarantee is forfeited when we apply the SIR model to temporal graphs under any condition where recovery is possible ($\mu > 0$).

--- SLIDE ---

The Mechanism of Failure involves the recovered node (state R), which functions as an irreversible path obstruction. If adding a new seed vertex causes a specific timing conflict that leads to a crucial blocker recovering prematurely, the marginal gain can behave unpredictably, thus violating the diminishing returns principle.

The Practical Consequence is profound: we cannot rely on deterministic proof. Instead, we must rely upon empirical validation—checking real-world performance—to establish the reliability of the greedy heuristic in these dynamic regimes.

--- SLIDE ---

Paradigm 1: Single Seeding - Baseline and Approximation (Target: 2 minutes 00 seconds)

(Speaker Notes: Introduce the first paradigm: choosing all seeds at once. Contrast the two methods shown here.)

We now turn to the two main paradigms of temporal IM. Paradigm 1 is Single Seeding, where all $k$ seed nodes are activated at $t=0$.

The Monte Carlo Greedy Baseline is the most accurate procedure. It relies on multiple Monte Carlo (MC) simulations across the entire temporal sequence to estimate marginal gain iteratively. However, with a complexity approximated at $O(nmkR)$, this high cost renders the method computationally prohibitive for large networks.

--- SLIDE ---

To overcome this, we use Probability-based Approximation. This method avoids full MC simulation by utilizing a dynamic recurrence relation to calculate the probability of activation $\pi_i(t)$. This is based only on the activation states of the temporal neighbors from the previous step. This strategy achieves a significant complexity reduction to approximately $O(nmk)$, offering near-optimal performance at a much greater speed.

--- SLIDE ---

Paradigm 1: Single Seeding - Scalability and Heuristics (Target: 2 minutes 30 seconds)

(Speaker Notes: Discuss the most complex (RR Sketches) and the fastest (Heuristics) methods.)

For true scalability, we look to Reverse Reachable (RR) Sketches. This methodology is designed to process massive graph structures efficiently.

The Mechanism is ingenious: it re-casts IM as a Maximum Coverage problem by simulating influence backward from a random target node. By generating a sufficient number of these sketches, the optimal seed set can be identified. In the static context, this achieves near-linear time complexity. The Temporal Challenge remains complex: the backward traversal must strictly preserve the chronological ordering of links.

--- SLIDE ---

Finally, Node Ranking Heuristics completely bypass the need for influence calculation for maximum speed. These select the top $k$ vertices based on a dynamic centrality metric. The key is their "Forgetting" Mechanisms: they incorporate decay functions to appropriately diminish the weighting of older network snapshots, reflecting the diminishing relevance of past connections. While extraordinarily rapid ($O(m)$), these methods lack theoretical performance guarantees.

--- SLIDE ---

Paradigm 2: Sequential and Maintenance Seeding (Target: 2 minutes 00 seconds)

(Speaker Notes: Transition to the second paradigm—adaptive influence.)

Paradigm 2 is Multiple Seeding, where strategy evolves across time steps.

Sequential Seeding focuses on the optimal timing for a fixed set of seeds. Research indicates that the staggered, sequential activation of seeds—allowing for the dissipation of prior influence before the introduction of the next—is often the optimal strategy for exploiting dynamic linkages.

--- SLIDE ---

Maintenance Seeding, on the otherhand, is about perpetually tracking influentials. The goal is to update the seed set $S_t$ at each time interval $t$ to sustain maximal influence. This is often solved using Interchange Heuristics, a form of local search optimization. This method efficiently updates $S_t$ by swapping one node in with one node out based on marginal gain. This approach provides an approximation guarantee (e.g., within $1/2$ of the optimal solution) in efficient $O(kn)$ amortized time per update cycle.

--- SLIDE ---

Paradigm 2: Node Probing and POMDP (Target: 2 minutes 30 seconds)

(Speaker Notes: This is a great place to emphasize the need for computer science frameworks to handle real-world uncertainty.)

A highly practical challenge is Node Probing, which addresses networks with inherently unknown topologies. Since observation is costly, the objective is to select a small subset of vertices to probe—that is, observing their current neighborhoods—in order to acquire maximal information necessary for efficacious seeding.

--- SLIDE ---

This sequential decision-making challenge is rigorously modeled utilizing the Partially Observable Markov Decision Process (POMDP) framework. A POMDP is mandatory when the network state is subject to partial observability.

The optimal Policy is derived by maximizing the expected long-term rewards. This is achieved through the integration of sequential observations and the maintenance of a belief state, which constitutes the probability distribution across all possible network configurations.

--- SLIDE ---

Critical Analysis: The Gap Between Theory and Practice (Target: 2 minutes 00 seconds)

(Speaker Notes: Dedicate this slide to the core weakness and use the case study to give it weight. Focus on the EX POST vs EX ANTE distinction.)

We must now address the critical weakness separating theoretical achievement from practical success: Epistemic Uncertainty.

Most highly-efficient algorithms assume ex post knowledge—meaning they assume they know the future network structure before the diffusion starts. This is a critical deficiency for any predictive, real-world application.

Real-world deployment, demonstrated by the HIV Awareness Case Study, is plagued by:

1. Network Uncertainty: The topology is hidden, requiring continuous sampling and inference just to build the graph.

2. Seed Activation Uncertainty: Nodes may refuse to participate or comply, meaning the intervention is probabilistic.

and 3. Influence Quantification: It is extremely difficult to empirically measure subtle behavioral changes, like awareness or compliance.

--- SLIDE ---

In short, current methods excel in a clean lab environment, but often fail under real-world uncertainty.

--- SLIDE ---

Slide 10: Future Research Directions (Target: 1 minute 30 seconds)

(Speaker Notes: This slide outlines where the research must go to close the gap discussed in Slide 9.)

This leads us directly to the Key Future Research Directions required to bridge this gap:

Ex Ante IM using Machine Learning: We need to develop Link Prediction algorithms, often leveraging Graph Neural Networks (GNNs), to reliably forecast the unknown future topology. This integrates machine learning directly into the optimization pipeline.

Model Robustness: It is essential to quantify the impact of Model Misspecification—choosing the wrong diffusion model—on real-world outcomes.

--- SLIDE ---

Algorithmic Optimization: The continued adaptation of Reverse Reachable (RR) Sketches for the dynamic environment is required to finally bring near-linear scalability to the temporal domain.

Influence Minimization: Finally, we must explore the dual problem, such as optimizing vaccination strategies, which presents complex ethical and computational deliberations.

--- SLIDE ---

Final Conclusion (Target: 1 minute 30 seconds)

(Speaker Notes: Conclude strongly and invite questions, making sure you hit the time target.)

In summary, the integration of temporal networks is essential for achieving verisimilitude, but this dynamism irrevocably annihilates the established theoretical properties of the classical IM problem.

The computational science community has responded effectively by developing highly scalable techniques, such as RR Sketches, and robust sequential decision frameworks, like POMDPs.

However, the primary, unresolved challenge remains the practical transition from theoretical ex post models to robust ex ante solutions capable of performing optimally under conditions of pervasive uncertainty.

--- SLIDE ---

Thank you for your attention.