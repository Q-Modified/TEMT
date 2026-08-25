## Experiments

In this section, we present further experimental results, including the average number of constraints, tuning different kinds of resources, handling new jobs, and comparison on Kunpeng ARM CPU.

### The Average Number of Constraints in DCC

Figure 1 shows the average number of constraints under various workloads. As can be seen, Dynamic Constraint Compression (DCC) is able to reduce the average number of constraints from 8 to 3.54, a decrease of 55.75% at least, and from 16 to 2.14, a decrease of 86.6% at most, which significantly reduces the black-box functions that need to be modeled by MTGP.

![The average number of compressed constraints. (a) and (b) represent the scenario for 8 and 16 jobs.](images/DCCAverageGraph.png)

*Figure 1: The average number of compressed constraints. (a) and (b) represent the scenario for 8 and 16 jobs.*

### Tuning Memory

![Tuning Flink's total physical memory utilization when running 16 jobs. The Y-axis represents the memory utilization (GB), and each data point in this figure is the optimal configuration found by a tuning method. The red color indicates an infeasible point.](images/MemoryTuning.png)

*Figure 2: Tuning Flink's total physical memory utilization when running 16 jobs. The Y-axis represents the memory utilization (GB), and each data point in this figure is the optimal configuration found by a tuning method. The red color indicates an infeasible point.*

We evaluate the performance of TEMT in optimizing Flink's memory resource. The workloads in experiments are 16 jobs and 4 different data rates. We monitor the total physical memory usage of the JobManager and all the TaskManagers of the Flink cluster. All the tuning methods are set up similarly to the CPU experiments, with the only difference being the change of objective from reducing CPU utilization to reducing memory usage. Figure 2 illustrates the results. TEMT outperforms other methods in all cases. Compared to DAC, TEMT can reduce physical memory usage by up to 16.64%. This demonstrates that TEMT is not only effective in optimizing CPU resources but also is capable of tuning other types of cluster resources, showcasing its high versatility.

### Handling New Jobs

In the use of Flink, new jobs can be submitted. Suppose there are *k* jobs on the cluster that are already tuned. When a new job *J*<sub>new</sub> is submitted, since *J*<sub>new</sub> is not one of the target jobs during TEMT tuning, the SLA of the jobs may be violated. At this point, it is necessary to re-tune these *k*+1 jobs. For re-tuning, TEMT can effectively leverage existing historical data, improving tuning performance. We conduct re-tuning experiments using the setting of 8 jobs and data rate T3. After completing the tuning for 8 jobs, we introduce a new job q10 and then perform 50 rounds of re-tuning. Figure 3 shows the result across different tuning methods. TEMT-w/o-H shows the performance of TEMT without historical data, while all other methods utilize historical data in the modeling phase.

As TEMT uses Gaussian Process to model the performance of jobs, when the performance of a job changes, the change is modeled by the confidence interval of the predicted performance. This allows effective utilization of the historical data of existing jobs when adding a new job. TEMT outperforms all the baselines and saves up to 2.41 CPU cores compared to DAC. Compared to TEMT-w/o-H, TEMT saves 4.59 CPU cores. When re-tuning after the change of jobs, TEMT can select optimal configuration according to the new jobs and reduce the resource usage.

![Tuning Flink's CPU utilization for 8 tuned jobs and a new job q10. The Y-axis represents the CPU utilization (Cores), and each data point in this figure is the optimal configuration found by a tuning method. The red color indicates an infeasible point.](images/HandlingNewJob.png)

*Figure 3: Tuning Flink's CPU utilization for 8 tuned jobs and a new job q10. The Y-axis represents the CPU utilization (Cores), and each data point in this figure is the optimal configuration found by a tuning method. The red color indicates an infeasible point.*

### Comparison on ARM

To evaluate whether TEMT generalizes across hardware platforms, we repeat the CPU tuning experiments on a Kunpeng server with an ARM-based CPU. The experimental setting follows the 8-job scenario used in the main evaluation. Figure 4 compares the CPU utilization achieved by each tuning method under this setting.

![Comparison of tuning methods on ARM CPU under the 8-job scenario.](images/KunpengComparison.png)

*Figure 4: Comparison of tuning methods on ARM CPU under the 8-job scenario.*

On the ARM-based Kunpeng CPU, TEMT still achieves the best performance and outperforms all baseline methods. This result shows that TEMT is not limited to a specific hardware architecture and remains effective when transferred to ARM platforms, demonstrating strong generality.
