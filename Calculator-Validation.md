# Validation of the Calculator

## Description of the various entities of the calculator

* **Core:** Abstraction of a CPU that can perform a specific number of
            operations per second.
* **Task:** Abstraction of a computational process that needs to perform a
            specific number of operations during execution. 
  * *Assumption:* All tasks are single-core.
* **Resource:** A set of cores where the number of operations per second that
                can be performed by the task is sampled from a specified
                distribution.
  * *Note:* The performance of cores may vary spatially, i.e., performance of
            different cores of a resource may be different at a given time, and
            temporally, i.e., the performance of a single core may vary over
            time.
  * *Assumption:* We assume that the performance of the cores do not vary
                  during execution but may vary between different workload
                  submissions.
* **Workload:** A set of tasks where the number of operations to be performed
                by a task is sampled from a specified distribution.
  * *Note:* The number of operations of tasks may vary spatially, i.e., number
            of operations to be performed by tasks of the workload may be
            different across different tasks at a given time.
  * *Assumption:* Dynamic workloads, i.e. workloads where the task property
                  varies over time are considered multiple workloads.

Given workloads and resources, as described above, the **Calculator**
determines when, where (on which core), and how long the tasks of the workloads
are executed. Note that the Calculator **does not** simulate the execution but
calculates these quantities (when, where, how long). The Calculator does so by
employing **four primitive operations**: Task Selection, Core Selection,
Temporal Binding, and Spatial Binding. The responsibilities of the primitive
operations are as follows:

* **Task Selection (TS):** Select a subset of tasks from the given workload based
                      on the criteria specified by the user.
  * Example: Select all tasks, Select *N* random tasks
* **Core Selection (CS):** Select a subset of cores from all the given cores based
                      on the criteria specified by the user.
  * Example: Select all cores, Select *N* random cores
* **Temporal Binding (TB):** Bind provided tasks to a specific relative, temporal
                        order.
  * Example: shortest task first, longest task first (where shorted and longest
    are based on the number of operations to be performed by a task).
* **Spatial Binding (SB):**  Bind provided tasks to specific cores where one task
                        occupies one core.
  * Example: longest task to fastest core, longest task to slowest core (where
            fastest and longest are based on the number of operations per second
            that can be performed by a core)

The default order of these primitive operations is TS->CS->TB->SB but there is
flexibility around the ordering of these operations, which we will visit later.
Following figure is a graphical representation of the order of events with this
primitive operations order.

![ScreenShot](https://github.com/vivek-bala/wlms_calculator/blob/master/figs/order_of_events.jpg)

The boxes in the order A->B->C->D describe the events according to the
previously mentioned order of primitive operations.

We validate the execution of the calculator by observing the resulting
execution profile under different workloads and resources. The different cases
are tabulated below:


<table>
  <tr>
    <td> ID </td>
    <td colspan=4>Criteria</td>
    <td colspan=4>Workload</td>
    <td colspan=5>Resource</td>
    <td> Validation plot </td>
    <td> Execution profile </td>
  </tr>
  <tr>
    <!-- ID -->
    <td></td>
    <!-- Criteria -->
    <td>TS</td>
    <td>CS</td>
    <td>TB</td>
    <td>SB</td>
    <!-- Workload -->
    <td>Tasks</td>
    <td>Dist</td>
    <td>Mean</td>
    <td>Variation</td>
    <!-- Resource -->
    <td>Cores</td>
    <td>Dist</td>
    <td>Mean</td>
    <td>Spatial Variation</td>
    <td>Temporal Variation</td>
    <!-- Validation plot -->
    <td></td>
    <!-- Execution profile -->
    <td></td>
  </tr>

  <tr>
  <!-- ID -->
    <td>1</td>
    <!-- Criteria -->
    <td>all</td>
    <td>all</td>
    <td>Largest first</td>
    <td>Largest to fastest</td>
    <!-- Workload -->
    <td>4(2)</td>
    <td>Uniform</td>
    <td>1024</td>
    <td>0</td>
    <!-- Resource -->
    <td>4</td>
    <td>Uniform</td>
    <td>32</td>
    <td>0</td>
    <td>0</td>
    <td><a href="https://github.com/vivek-bala/wlms_calculator/blob/master/exps/notebook/validation/plots/hom_wl_hom_res_1.png">Plot</a></td>
    <td><a href="https://github.com/vivek-bala/wlms_calculator/blob/master/exps/notebook/validation/plots/hom_wl_hom_res_3d_1.png">Plot</a></td>
  </tr>

  <tr>
  <!-- ID -->
    <td>2</td>
    <!-- Criteria -->
    <td>all</td>
    <td>all</td>
    <td>Largest first</td>
    <td>Largest to fastest</td>
    <!-- Workload -->
    <td>8</td>
    <td>Uniform</td>
    <td>1024</td>
    <td>0</td>
    <!-- Resource -->
    <td>4</td>
    <td>Uniform</td>
    <td>32</td>
    <td>0</td>
    <td>0</td>
    <td><a href="https://github.com/vivek-bala/wlms_calculator/blob/master/exps/notebook/validation/plots/hom_wl_hom_res_2.png">Plot</a></td>
    <td><a href="https://github.com/vivek-bala/wlms_calculator/blob/master/exps/notebook/validation/plots/hom_wl_hom_res_3d_2.png">Plot</a></td>
  </tr>

  <tr>
  <!-- ID -->
    <td>3</td>
    <!-- Criteria -->
    <td>all</td>
    <td>all</td>
    <td>Largest first</td>
    <td>Largest to fastest</td>
    <!-- Workload -->
    <td>8</td>
    <td>Uniform</td>
    <td>1024</td>
    <td>0</td>
    <!-- Resource -->
    <td>8</td>
    <td>Uniform</td>
    <td>32</td>
    <td>0</td>
    <td>0</td>
    <td><a href="https://github.com/vivek-bala/wlms_calculator/blob/master/exps/notebook/validation/plots/hom_wl_hom_res_3.png">Plot</a></td>
    <td><a href="https://github.com/vivek-bala/wlms_calculator/blob/master/exps/notebook/validation/plots/hom_wl_hom_res_3d_3.png">Plot</a></td>
  </tr>

  <tr>
  <!-- ID -->
    <td>4</td>
    <!-- Criteria -->
    <td>all</td>
    <td>all</td>
    <td>Largest first</td>
    <td>Largest to fastest</td>
    <!-- Workload -->
    <td>4(2)</td>
    <td>Uniform</td>
    <td>1024</td>
    <td>16</td>
    <!-- Resource -->
    <td>4</td>
    <td>Uniform</td>
    <td>32</td>
    <td>0</td>
    <td>0</td>
    <td><a href="https://github.com/vivek-bala/wlms_calculator/blob/master/exps/notebook/validation/plots/hom_wl_hom_res_4.png">Plot</a></td>
    <td><a href="https://github.com/vivek-bala/wlms_calculator/blob/master/exps/notebook/validation/plots/hom_wl_hom_res_3d_4.png">Plot</a></td>
  </tr>

  <tr>
  <!-- ID -->
    <td>5</td>
    <!-- Criteria -->
    <td>all</td>
    <td>all</td>
    <td>Largest first</td>
    <td>Largest to fastest</td>
    <!-- Workload -->
    <td>8</td>
    <td>Uniform</td>
    <td>1024</td>
    <td>16</td>
    <!-- Resource -->
    <td>4</td>
    <td>Uniform</td>
    <td>32</td>
    <td>0</td>
    <td>0</td>
    <td><a href="https://github.com/vivek-bala/wlms_calculator/blob/master/exps/notebook/validation/plots/hom_wl_hom_res_5.png">Plot</a></td>
    <td><a href="https://github.com/vivek-bala/wlms_calculator/blob/master/exps/notebook/validation/plots/hom_wl_hom_res_3d_5.png">Plot</a></td>
  </tr>

  <tr>
  <!-- ID -->
    <td>6</td>
    <!-- Criteria -->
    <td>all</td>
    <td>all</td>
    <td>Largest first</td>
    <td>Largest to fastest</td>
    <!-- Workload -->
    <td>8</td>
    <td>Uniform</td>
    <td>1024</td>
    <td>16</td>
    <!-- Resource -->
    <td>8</td>
    <td>Uniform</td>
    <td>32</td>
    <td>0</td>
    <td>0</td>
    <td><a href="https://github.com/vivek-bala/wlms_calculator/blob/master/exps/notebook/validation/plots/hom_wl_hom_res_6.png">Plot</a></td>
    <td><a href="https://github.com/vivek-bala/wlms_calculator/blob/master/exps/notebook/validation/plots/hom_wl_hom_res_3d_6.png">Plot</a></td>
  </tr>

  <tr>
  <!-- ID -->
    <td>7</td>
    <!-- Criteria -->
    <td>all</td>
    <td>all</td>
    <td>Largest first</td>
    <td>Largest to fastest</td>
    <!-- Workload -->
    <td>4(2)</td>
    <td>Uniform</td>
    <td>1024</td>
    <td>16</td>
    <!-- Resource -->
    <td>4</td>
    <td>Uniform</td>
    <td>32</td>
    <td>4</td>
    <td>4</td>
    <td><a href="https://github.com/vivek-bala/wlms_calculator/blob/master/exps/notebook/validation/plots/hom_wl_hom_res_7.png">Plot</a></td>
    <td><a href="https://github.com/vivek-bala/wlms_calculator/blob/master/exps/notebook/validation/plots/hom_wl_hom_res_3d_7.png">Plot</a></td>
  </tr>

  <tr>
  <!-- ID -->
    <td>8</td>
    <!-- Criteria -->
    <td>all</td>
    <td>all</td>
    <td>Largest first</td>
    <td>Largest to fastest</td>
    <!-- Workload -->
    <td>8</td>
    <td>Uniform</td>
    <td>1024</td>
    <td>16</td>
    <!-- Resource -->
    <td>4</td>
    <td>Uniform</td>
    <td>32</td>
    <td>4</td>
    <td>4</td>
    <td><a href="https://github.com/vivek-bala/wlms_calculator/blob/master/exps/notebook/validation/plots/hom_wl_hom_res_8.png">Plot</a></td>
    <td><a href="https://github.com/vivek-bala/wlms_calculator/blob/master/exps/notebook/validation/plots/hom_wl_hom_res_3d_8.png">Plot</a></td>
  </tr>

  <tr>
  <!-- ID -->
    <td>9</td>
    <!-- Criteria -->
    <td>all</td>
    <td>all</td>
    <td>Largest first</td>
    <td>Largest to fastest</td>
    <!-- Workload -->
    <td>8</td>
    <td>Uniform</td>
    <td>1024</td>
    <td>16</td>
    <!-- Resource -->
    <td>8</td>
    <td>Uniform</td>
    <td>32</td>
    <td>4</td>
    <td>4</td>
    <td><a href="https://github.com/vivek-bala/wlms_calculator/blob/master/exps/notebook/validation/plots/hom_wl_hom_res_9.png">Plot</a></td>
    <td><a href="https://github.com/vivek-bala/wlms_calculator/blob/master/exps/notebook/validation/plots/hom_wl_hom_res_3d_9.png">Plot</a></td>
  </tr>
</table>

The second last column of the above table shows the input workload
resource, resulting execution profile, and the different between
expected execution profile and resulting execution profile.

The last column shows the actualy execution profile - when a task
starts, where the task executed (or which core), and how long the
task ran for.