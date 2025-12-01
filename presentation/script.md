Good day. My name is Lucas and I will be presenting a formal review of Influence Maximization on Temporal Networks, based on the work by Yanchenko, Murata, and Holme.

--- SLIDE ---

The fundamental problem in Network Science is Influence Maximization (IM): How do we select a minimal set of nodes—a seed set—to achieve the maximal diffusion of information, product, or disease across a network?

The core challenge is that the networks we study—whether they are social connections, contact graphs, or infrastructure links—are not static; they are inherently temporal. Links appear and dissipate over time.

This presentation focuses on the challenges and algorithmic resolutions required to execute IM in these dynamically varying temporal networks. We will cover the two main paradigms, examine their mathematical proofs, and critically assess the failure points of deployment in the real world.

--- SLIDE ---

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

The bedrock of static IM relies on two crucial properties of the influence function, $\sigma(\mathbf{S})$: Monotonicity and Submodularity.

Submodularity is the Principle of Diminishing Returns. It dictates that the marginal gain—that is, the additional influence obtained by adding a vertex $v$ to a seed set—must decrease as the seed set grows larger.

--- SLIDE ---

This submodularity property grants us an incredible tool: the Greedy Algorithm. By consistently choosing the vertex that offers the maximal marginal gain in the current step, we are given a powerful Mathematical Guarantee that you see here.

$$\sigma(S_{greedy}) \ge \left(1 - \frac{1}{e}\right) \cdot \sigma(S_{opt}) \approx 63.2\% \text{ of the global optimum}$$

The core implication is that this computationally efficient greedy choice assures a final result that is proximate to the true, theoretically intractable optimum.

--- SLIDE ---

Now we introduce the temporal dimension: the network sequence $G = (G_0, G_1, \dots, G_{T-1})$. This dynamism is where the theoretical elegance breaks down.

The most critical finding is that the mathematical guarantee is forfeited when we apply the SIR model to temporal graphs under any condition where recovery is possible ($\mu > 0$).

--- SLIDE ---

Why does the guarantee fail?

The Mechanism of Failure involves the recovered node (state R), which functions as an irreversible path obstruction. If adding a new seed vertex causes a specific timing conflict that leads to a crucial blocker recovering prematurely, the marginal gain can behave unpredictably, thus violating the diminishing returns principle.

This means that the optimal path is not always "greedy"—sometimes, adding a new node to a small set can accidentally lead to a worse outcome than adding it to a larger set later on.

The Practical Consequence is profound: we cannot rely on deterministic proof. Instead, we must rely upon empirical validation—checking real-world performance—to establish the reliability of the greedy heuristic in these dynamic regimes.

--- SLIDE ---

Single Seeding algorithms are defined by a trade-off between accuracy and speed, as seen in Table 1 from the paper.

The challenge is clear: For small networks, we choose the computationally expensive Monte Carlo method. For the massive scale of online social networks, we must move toward the $O(m)$ heuristics or near-linear RR sketches.

--- SLIDE ---

Paradigm 1: Single Seeding - Baseline and Approximation (Target: 2 minutes 00 seconds)

We now turn to the two main paradigms of temporal IM. Paradigm 1 is Single Seeding, where all $k$ seed nodes are activated at $t=0$.

The Monte Carlo Greedy Baseline is the most accurate procedure. It relies on multiple Monte Carlo (MC) simulations across the entire temporal sequence to estimate marginal gain iteratively. However, with a complexity approximated at $O(nmkR)$, this high cost renders the method computationally prohibitive for large networks.

--- SLIDE ---

To overcome this, we use Probability-based Approximation. This method avoids full MC simulation by utilizing a dynamic recurrence relation to calculate the probability of activation $\pi_i(t)$. This is based only on the activation states of the temporal neighbors from the previous step. This strategy achieves a significant complexity reduction to approximately $O(nmk)$, offering near-optimal performance at a much greater speed.

--- SLIDE ---

For true scalability, we look to Reverse Reachable (RR) Sketches. This methodology is designed to process massive graph structures efficiently.

The Mechanism is ingenious: it re-casts IM as a Maximum Coverage problem by simulating influence backward from a random target node. By generating a sufficient number of these sketches, the optimal seed set can be identified. In the static context, this achieves near-linear time complexity. The Temporal Challenge remains complex: the backward traversal must strictly preserve the chronological ordering of links.

--- SLIDE ---

Finally, Node Ranking Heuristics completely bypass the need for influence calculation for maximum speed. These select the top $k$ vertices based on a dynamic centrality metric. The key is their "Forgetting" Mechanisms: they incorporate decay functions to appropriately diminish the weighting of older network snapshots, reflecting the diminishing relevance of past connections. While extraordinarily rapid ($O(m)$), these methods lack theoretical performance guarantees.

--- SLIDE ---

Paradigm 2: Sequential and Maintenance Seeding (Target: 2 minutes 00 seconds)

Paradigm 2 is Multiple Seeding, where strategy evolves across time steps.

Sequential Seeding focuses on the optimal timing for a fixed set of seeds. Research indicates that the staggered, sequential activation of seeds—allowing for the dissipation of prior influence before the introduction of the next—is often the optimal strategy for exploiting dynamic linkages.

--- SLIDE ---

Maintenance Seeding, on the otherhand, is about perpetually tracking influentials. The goal is to update the seed set $S_t$ at each time interval $t$ to sustain maximal influence. This is often solved using Interchange Heuristics, a form of local search optimization. This method efficiently updates $S_t$ by swapping one node in with one node out based on marginal gain. This approach provides an approximation guarantee (e.g., within $1/2$ of the optimal solution) in efficient $O(kn)$ amortized time per update cycle.

--- SLIDE ---

When should a practitioner choose one paradigm over the other? The decision rests on three strategic factors:

1. Budget Constraint: Single Seeding is ideal for one-time, limited-budget campaigns (e.g., a one-day advertisement), as the cost is fixed at $k$ seeds. Multiple Seeding is better for sustained campaigns, as the total seeding budget is $k \times T$ (or $k$ seeds per time step).

--- SLIDE ---

2. Model Sensitivity: Sequential Seeding performs best with models like IC/SI (where a node spreads once) as it maximizes unique opportunities. It performs poorly with LT models, which rely on influence accumulation.

and 3. Network Knowledge: Maintenance Seeding implicitly requires some knowledge of the network's future or assumes fast observability to effectively run the interchange heuristic at each step.

--- SLIDE ---

Paradigm 2: Node Probing and POMDP (Target: 2 minutes 30 seconds)

A highly practical challenge is Node Probing, which addresses networks with inherently unknown topologies. Since observation is costly, the objective is to select a small subset of vertices to probe—that is, observing their current neighborhoods—in order to acquire maximal information necessary for efficacious seeding.

--- SLIDE ---

This sequential decision-making challenge is rigorously modeled utilizing the Partially Observable Markov Decision Process (POMDP) framework. A POMDP is mandatory when the network state is subject to partial observability.

The optimal Policy is derived by maximizing the expected long-term rewards. This is achieved through the integration of sequential observations and the maintenance of a belief state, which constitutes the probability distribution across all possible network configurations.

--- SLIDE ---

A critical theoretical finding in the paper is the distinction between two types of time, and how the researcher’s choice affects the outcome:

Extrinsic Time is based on absolute, clock-based units, such as seconds or hours between interactions.

And Intrinsic Time is based purely on network events, such as the number of structural changes or transitions in the edge set.

--- SLIDE ---

Research shows that diffusion behavior is highly sensitive to this choice. When using Extrinsic Time, the topological changes in the network greatly affect the diffusion. However, when using Intrinsic Time, the diffusion mechanism itself is the dominant factor. This proves that time scale definition is not a mere detail—it fundamentally dictates the model's behavior.

--- SLIDE ---

We must now address the critical weakness separating theoretical achievement from practical success: Epistemic Uncertainty.

Most highly-efficient algorithms assume ex post knowledge—meaning they assume they know the future network structure before the diffusion starts. This is a critical deficiency for any predictive, real-world application.

Real-world deployment, demonstrated by the HIV Awareness Case Study, is plagued by:

1. Network Uncertainty: The topology is hidden, requiring continuous sampling and inference just to build the graph.

2. Seed Activation Uncertainty: Nodes may refuse to participate or comply, meaning the intervention is probabilistic.

and 3. Influence Quantification: It is extremely difficult to empirically measure subtle behavioral changes, like awareness or compliance.

--- SLIDE ---

In short, current methods excel in a clean lab environment, but often fail under real-world uncertainty.

--- SLIDE ---

This leads us directly to the Key Future Research Directions required to bridge this gap:

1. Ex Ante IM using Machine Learning: We need to develop Link Prediction algorithms, often leveraging Graph Neural Networks (GNNs). While GNNs are powerful, their computational cost must be managed so the prediction step doesn't outweigh the IM runtime benefit. This integrates machine learning directly into the optimization pipeline.

2. Algorithmic Optimization: The continued adaptation of Reverse Reachable (RR) Sketches for the dynamic environment is required to finally bring near-linear scalability to the temporal domain.

--- SLIDE ---

3. Influence Minimization: We must explore the dual problem, such as optimizing vaccination strategies. The opposing goals—vaccinating the most vulnerable versus vaccinating the most highly connected—present complex ethical and computational deliberations.

and 4. Uncertainty Quantification: Research must deliver measures of uncertainty for optimal seed sets, telling practitioners not just which set is best, but how sensitive that choice is to small errors in the data.

--- SLIDE ---

In summary, the integration of temporal networks is essential for achieving verisimilitude, but this dynamism irrevocably annihilates the established theoretical properties of the classical IM problem.

The computational science community has responded effectively by developing highly scalable techniques, such as RR Sketches, and robust sequential decision frameworks, like POMDPs.

However, the primary, unresolved challenge remains the practical transition from theoretical ex post models to robust ex ante solutions capable of performing optimally under conditions of pervasive uncertainty.

--- SLIDE ---

Thank you for your attention.
