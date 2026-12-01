# Reinforcement Learning for Power-Grid Topology Control

This machine learning and data science project asks whether a controller can reduce transmission overloads under uncertain demand by changing which branches are in service. It compares tabular Q-learning with a fixed grid and a one-step greedy controller on the IEEE 14-bus benchmark.

## Run the notebook

1. Install Python 3, then run these commands from the directory containing the notebook.

   ```bash
   python -m pip install notebook numpy matplotlib
   python -m notebook Grid_Topology_RL_Commented.ipynb
   ```

2. In Jupyter, run all cells from top to bottom. The notebook regenerates the scenarios, trains the policies, and produces the evaluation tables and plots. The grid data are embedded, so there is no separate dataset download.

For Colab, upload the notebook and select **Runtime > Run all**. To edit the report, upload the LaTeX ZIP to Overleaf and compile with pdfLaTeX.

## Dataset and experiment

The simulator uses the public [MATPOWER IEEE 14-bus case](https://matpower.org/docs/ref/matpower6.0/case14.html) for branch parameters and base loads. It models active-power flows with a lossless DC approximation. Demand trajectories and branch limits are synthetic. The 20 eligible configurations keep all buses connected and allow at most one open branch.

At each step, the controller observes two regional demand regimes and the current topology. Bus-level demand variation is realized after it acts. The objective adds the sum of squared overload-ratio excesses to a cost of 0.025 per topology change.

The notebook compares four policies on matched held-out demand paths. The zero-discount Q-learning policy provides a comparison for measuring the effect of including future rewards. The discounted policies are trained with three seeds. A separate 160-episode paired experiment varies demand level and bus-level noise independently and uses 5,000 whole-episode bootstrap resamples to estimate uncertainty in mean differences.

## Main results

Lower total cost is better. Values are per simulation step and include switching costs.

| Controller | Nominal demand | Higher, more variable demand |
|---|---:|---:|
| Fixed topology | 0.0516 | 0.2690 |
| Greedy switching | 0.0516 | 0.2690 |
| Q-learning, discount 0 | 0.0516 | 0.2690 |
| Q-learning, discount 0.90 | 0.0550 | 0.2767 |

Discounted Q-learning switched about 11 times per episode and cost more than the fixed grid in both tests. Even with perfect information and free switching, the available configurations could reduce mean overload cost by only 1.9% in the nominal test and 1.6% in the shifted test.

In the paired experiment, raising demand by 12% increased fixed-grid cost by 0.1885 per step at nominal variability. Doubling the noise half-width from 6% to 12% increased it by 0.0112 at nominal demand. Discounted Q-learning cost more in all four paired settings. The bootstrap intervals describe variation across test episodes for the fitted policies.

## Limitations and future work

The results depend on synthetic ratings and demand, the DC approximation, and the single-branch action set. Follow-up experiments could vary branch limits and switching costs, compare against an exact dynamic-programming policy for the small simulator, or test richer actions in an AC power-flow benchmark.

## References

- [MATPOWER case14 documentation](https://matpower.org/docs/ref/matpower6.0/case14.html)
- [Marot et al., Learning to Run a Power Network challenge](https://doi.org/10.1016/j.epsr.2020.106635)
- [Watkins and Dayan, Q-learning](https://doi.org/10.1007/BF00992698)
- [Manczak et al., Hierarchical Reinforcement Learning for Power Network Topology Control](https://arxiv.org/abs/2311.02129)
