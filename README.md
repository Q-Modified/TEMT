# TEMT

TEMT is an efficient configuration tuning approach for Apache Flink, designed for scenarios where multiple streaming jobs run concurrently on a shared cluster. It reduces resource usage while satisfying per-job SLA constraints through Dynamic Constrained Bayesian Optimization and Importance-Aware Parameter Reduction.

## Documentation

| Document | Description |
| --- | --- |
| [Instructions](doc/instructions.md) | Environment setup, Flink/Nexmark configuration, and how to run TEMT tuning. |
| [Experiments](doc/experiments.md) | Additional evaluation results, including DCC analysis, memory tuning, new-job re-tuning, and ARM platform comparison. |
| [Configuration Parameters](doc/configuration_parameters.pdf) | Detailed description of the Flink configuration parameters included in the search space. |

## Repository Structure

| Path | Description |
| --- | --- |
| `src/` | TEMT source code, including the optimizer and Flink integration. |
| `Nexmark/` | Modified Nexmark benchmark suite for multi-job evaluation. See [Nexmark/README.md](Nexmark/README.md) for build and usage. |
| `resources/` | Configuration templates and helper files for TEMT. |
| `main.py` | Entry point to start the tuning process. Configure `tuner_config.py` and related settings before running. |
| `doc/` | Documentation listed above. |

## Quick Start

1. Install dependencies: `pip install -r requirements.txt`
2. Follow [doc/instructions.md](doc/instructions.md) to set up Flink, Nexmark, and TEMT.
3. Run tuning: `python main.py`
