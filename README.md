# CPU Scheduling Under Quantum Gap Preemption

A simulation-based research project that compares four CPU scheduling algorithms when the scheduler's desired time slice is shorter than the system's enforceable preemption interval. The project studies how this **quantum gap** affects responsiveness, turnaround time, slowdown, and fairness.

The repository contains the Python simulation and visualizations in a Jupyter notebook, together with the complete research paper describing the model, related work, results, and limitations.

## Table of contents

- [Research question](#research-question)
- [Schedulers](#schedulers)
- [Simulation model](#simulation-model)
- [Evaluation metrics](#evaluation-metrics)
- [Reported findings](#reported-findings)
- [Getting started](#getting-started)
- [Running the experiments](#running-the-experiments)
- [Notebook organization](#notebook-organization)
- [Output data](#output-data)
- [Configuration](#configuration)
- [Project structure](#project-structure)
- [Limitations](#limitations)
- [Contributors](#contributors)
- [References](#references)
- [License](#license)

## Research question

Textbook scheduling models commonly assume that a scheduler can preempt a process at exactly the interval it chooses. Real systems may impose a coarser boundary because of hardware timer resolution, operating-system tick rates, synchronous embedded clocks, or virtualization.

This project calls the difference between those intervals the **quantum gap**:

- **Enforced quantum:** the interval at which the system can force a running process to yield.
- **Desired quantum:** the shorter interval at which the scheduling policy would prefer to make a new decision.
- **Quantum gap:** the mismatch between the enforced and desired quanta.

When a gap exists, a process that runs until the enforced boundary may receive more CPU time per scheduling event than a process that voluntarily yields early. The simulation investigates whether schedulers can discourage that behavior without sacrificing too much conventional scheduling performance.

## Schedulers

| Scheduler | Selection policy | Quantum-gap treatment |
| --- | --- | --- |
| **Round Robin (RR)** | Runs ready tasks in FIFO order and returns unfinished tasks to the back of the queue. | Gap-naive baseline; the desired and enforced quanta are identical in the implementation. |
| **Shortest Remaining Time First (SRTF)** | Uses a min-heap to select the task with the shortest remaining length. | Gap-naive baseline; it does not compensate for extra time received at an enforced boundary. |
| **Stride** | Selects the task with the lowest accumulated pass value. Execution cost increases the task's pass value. | Gap-aware; a cost function penalizes execution beyond the desired quantum. |
| **Multilevel Feedback Queue (MLFQ)** | Selects from the highest-priority nonempty queue and moves tasks among five queues. | Gap-aware; penalties demote long-running tasks and decay while tasks wait, allowing promotion. |

The Stride and MLFQ experiments use a steep piecewise cost function. For execution ratio `x = actual_time / desired_quantum`, the selected function is:

```text
f(x) = x                         when x <= 1
       10000 * (x - 1) + 1      when x > 1
```

This makes execution beyond the desired quantum substantially more expensive in the two gap-aware schedulers.

## Simulation model

The simulator generates a stochastic stream of tasks competing for one CPU.

### Workload

- Task arrivals follow a Poisson process with a default rate of `2` arrivals per simulated second.
- Interarrival time is sampled from an exponential distribution.
- Task lengths use a Lomax distribution with shape `1.89` and scale `7.98` seconds.
- Burst lengths use a Lomax distribution with shape `1.0712248844` and simulation scale `0.054949998343` seconds.
- Each task stores its original length, remaining length, burst length, maximum burst ratio, arrival time, first start time, and completion time.
- Context-switch overhead is configurable and defaults to `0` in the included evaluations.

The research paper explains the empirical basis for the distributions. Its initial burst-length fit uses a scale near `0.00549` seconds; the notebook increases that scale by a factor of ten to make the effect of maximum burst length easier to observe.

### Quantum settings

The default evaluation functions use the following values:

| Setting | RR | SRTF | Stride | MLFQ |
| --- | ---: | ---: | ---: | ---: |
| Simulation steps | 100,000 | 100,000 | 100,000 | 100,000 |
| Arrival rate | 2 | 2 | 2 | 2 |
| Enforced quantum | 0.03 s | 0.03 s | 0.03 s | 0.03 s |
| Desired quantum | 0.03 s | 0.03 s | 0.001 s | 0.001 s |
| Overhead | 0 | 0 | 0 | 0 |

RR and SRTF therefore operate without a modeled gap, while Stride and MLFQ compare a desired `1 ms` scheduling interval against a `30 ms` enforced interval.

## Evaluation metrics

For every completed task, the notebook calculates:

| Metric | Definition | Interpretation |
| --- | --- | --- |
| **Initial wait time** | `start_time - arrival_time` | Time from arrival until the task first receives the CPU. |
| **Turnaround time** | `end_time - arrival_time` | Total elapsed time from arrival to completion. |
| **Response time** | Same as initial wait time in this model | Delay before the task's first CPU access. |
| **Slowdown** | `turnaround_time / task_length` | Completion delay normalized by the task's intrinsic length. |

Each scheduler produces four visual analyses:

1. A histogram of initial wait times and the median wait time.
2. Turnaround time versus task length with a linear regression.
3. Slowdown versus task length on logarithmic axes with a log-log regression.
4. Slowdown versus realized burst ratio with a linear regression.

The study treats the relationship between slowdown and burst length as its primary fairness signal. A negative relationship can indicate that tasks benefit from consuming longer bursts, while a positive relationship suggests that longer bursts carry a scheduling cost.

## Reported findings

The research paper reports these median initial wait times for its analyzed run:

| Scheduler | Median wait time |
| --- | ---: |
| SRTF | 0.3 s |
| Round Robin | 5.2 s |
| Stride | 15.8 s |
| MLFQ | 30.0 s |

The broader conclusions were:

- **Round Robin** performed well on several conventional metrics but poorly on slowdown versus burst length.
- **SRTF** produced the shortest reported wait time and relatively low average slowdown, but strongly favored short tasks as task length increased.
- **Stride** showed more consistent turnaround growth and the strongest fairness behavior with respect to burst length among the tested schedulers.
- **MLFQ** improved burst-length fairness relative to the gap-naive behavior but performed poorly on wait time and other conventional metrics in this configuration.
- The gap-aware schedulers reduced the advantage associated with long bursts, but the fairness improvement came with responsiveness and turnaround-time costs.

These values are results from the paper's simulation run, not deterministic guarantees. The notebook uses random sampling and does not set a seed, so rerunning it will produce different values. The notebook's saved output is one such separate run.

For the full analysis, figures, discussion, and bibliography, read [OS CPU Research Project.docx](OS%20CPU%20Research%20Project.docx).

## Getting started

### Prerequisites

- Python 3.10 or newer is recommended. The notebook uses modern built-in generic type annotations such as `list[list[float]]`.
- Jupyter Notebook or JupyterLab.
- NumPy, Matplotlib, and SciPy.

### Local setup

Clone the repository and enter the project directory:

```bash
git clone https://github.com/addisontdobbs/OS-CPU-Scheduling-Project.git
cd OS-CPU-Scheduling-Project
```

Create and activate a virtual environment:

```bash
python3 -m venv .venv
source .venv/bin/activate
```

On Windows PowerShell, activate it with:

```powershell
.venv\Scripts\Activate.ps1
```

Install the notebook dependencies:

```bash
python -m pip install --upgrade pip
python -m pip install jupyter numpy matplotlib scipy
```

Launch Jupyter:

```bash
jupyter notebook OS_CPU_Research.ipynb
```

You can also upload `OS_CPU_Research.ipynb` to [Google Colab](https://colab.research.google.com/) and run it there.

## Running the experiments

Run the notebook cells from top to bottom. The cells are order-dependent: the metric helpers, probability distributions, and base task class must be defined before any scheduler is evaluated.

The final four cells run:

```python
eval_RoundRobin()
eval_SRTF()
eval_Stride()
eval_MLFQ()
```

Each call prints:

- the number of completed jobs;
- the number of jobs left in the scheduler;
- total simulated time; and
- median initial wait time.

It then renders the four metric plots described above.

The default `100000`-step experiments can take time and generate many queued tasks. For a quick smoke test, temporarily reduce `n` inside each `eval_*` function, for example:

```python
def eval_RoundRobin():
    n = 1_000
    # Remaining configuration is unchanged.
```

Because the notebook has no fixed random seed, compare trends across repeated runs rather than expecting identical numbers.

## Notebook organization

The notebook is organized into these sections:

1. **Metrics visualization** — regression helpers and `plot_scheduler_metrics`.
2. **Task modelling** — Lomax workload distributions and the `BaseTask` data class.
3. **Round Robin** — FIFO ready-queue simulation and evaluation wrapper.
4. **Stride** — pass-value heap, cost functions, and evaluation wrapper.
5. **MLFQ** — five feedback queues, penalty decay, promotions, demotions, and evaluation wrapper.
6. **Shortest Remaining Time First** — remaining-length min-heap and evaluation wrapper.
7. **Evaluation** — one execution cell per scheduler with saved plots and console output.

## Output data

Each `test_*` function returns a NumPy array with one row per completed task and eight columns:

| Index | Field | Description |
| ---: | --- | --- |
| 0 | `start_len` | Task's original required CPU time. |
| 1 | `arrival_time` | Simulated time at which the task entered the system. |
| 2 | `start_time` | Simulated time of the task's first CPU access. |
| 3 | `end_time` | Simulated completion time. |
| 4 | `burst_len` | Sampled burst length. |
| 5 | `max_burst_len` | Maximum burst ratio multiplied by the desired quantum. |
| 6 | `burst_ratio` | Burst length divided by the desired quantum. |
| 7 | `max_burst_ratio` | Sampled cap on a task's burst ratio. |

You can call a `test_*` function directly to retain the returned data for additional analysis instead of relying only on the plots.

## Configuration

The experiment wrappers expose the main parameters near the bottom of each scheduler section:

- `n`: number of scheduler-loop steps;
- `rate`: Poisson arrival rate;
- `quantum`: enforced preemption quantum;
- `desired_quantum`: target scheduling interval for Stride and MLFQ;
- `job_len_distribution`: distribution used for total task lengths;
- `job_burst_distribution`: distribution used for burst lengths;
- `overhead`: added time per scheduling event; and
- `cost`: penalty function used by Stride or MLFQ.

Several alternative cost functions are defined in the notebook, including linear, power-law, linear-exponential, cubic, extreme piecewise, and negative variants. The included evaluations select `costfunctions[4]`, the extreme piecewise function shown above.

When changing parameters, use the same workload and quantum settings across schedulers if the goal is a controlled comparison.

## Project structure

```text
OS-CPU-Scheduling-Project/
├── OS_CPU_Research.ipynb        # Simulation, evaluations, plots, and saved output
├── OS CPU Research Project.docx # Research paper and detailed analysis
└── README.md                    # Project overview and usage guide
```

## Limitations

- The simulation is stochastic and does not currently provide a reproducible seed.
- A task receives one burst-length value for its entire lifetime; real processes often change behavior between CPU and I/O bursts.
- The workload distributions are approximations of empirical data. The paper notes that fitting task lengths to a Lomax distribution changes the shape of the original heavy-tailed data.
- The burst-length distribution is based on limited summary statistics and is deliberately rescaled in the notebook.
- The simulator models a single CPU and does not include multicore effects, cache behavior, scheduler locking, or real context-switch costs by default.
- Initial wait time is measured only until first execution; it is not the cumulative time a task later spends waiting in ready queues.
- The aggressive cost function improves the visibility of the quantum-gap penalty but is not presented as an optimal production policy.

## Contributors

- **Addison Dobbs** — SRTF implementation, scheduling performance metrics, and report presentation.
- **Christopher Romberg** — simulation distributions, quantum-gap model, Stride, and MLFQ.
- **Amine Benarroudj** — introduction, background and related work, Round Robin discussion, and part of the conclusion.

This project was produced in the Department of Computer Science and Engineering at the University of Alaska Anchorage.

## References

The research paper contains the complete bibliography. Foundational sources used by the project include:

- M. Harchol-Balter, “The Effect of Heavy-Tailed Job Size Distributions on Computer System Design,” 1999.
- S. Sherman, F. Baskett III, and J. C. Browne, “Trace-driven modeling and analysis of CPU scheduling in a multiprogramming system,” *Communications of the ACM*, 1972. [DOI](https://doi.org/10.1145/361598.361626)
- C. A. Waldspurger, *Lottery and Stride Scheduling: Flexible Proportional-Share Resource Management*, MIT, 1995.
- R. H. Arpaci-Dusseau and A. C. Arpaci-Dusseau, *Operating Systems: Three Easy Pieces*, 2018. [OSTEP](https://pages.cs.wisc.edu/~remzi/OSTEP/)

## License

No license file is currently included. Unless the authors add a license, the source and research materials remain under default copyright and should not be assumed to permit reuse, modification, or redistribution.
