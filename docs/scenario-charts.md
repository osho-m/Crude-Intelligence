# Trace a scenario chart to its inputs

The notebook builds two views of the same four-week horizon. They draw from different sources.

| Output | Where the lines come from |
| --- | --- |
| `summary_dashboard.html` | Plotly reads the three price columns in [the scenario CSV](../ml_scenario_forecasts.csv). The five rows run from `Now` through `W+4`. |
| `monte_carlo_scenarios.png` | The simulation cell starts each path at 93 and draws weekly shocks from the parameters in `scenarios`. |

The simulation shows the first 200 paths for each scenario. Its mean and shaded 5th to 95th percentile band use all 1,000 paths. To reproduce the same draws, rerun the entire cell starting at `np.random.seed(42)`.

If a CSV edit seems to have no effect, rerun the cell that loads `scenario_df`, then regenerate the HTML. The simulation reads its own starting value and parameters directly from the notebook.
