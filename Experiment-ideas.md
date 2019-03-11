# Experiment ideas for the calculator

## Status

* Done: Effect of workload heterogeneity on TTX
* Done: Effect of resource heterogeneity on TTX
* Done: Effect of resource dynmism on TTX
* Ongoing: Plots and formulating equations

Experiments and their configurations are described in detail below.

We have the following free variables in the calculator:

* Order of primitive operations (Task Selection (TSe), Resource Selection (RSe), Task Scheduling (TSc), Spatial Binding (SBi))
* Invocation time of operations: Early, Late
* Task Selection criteria (based on task property, i.e., ops)
* Resource Selection criteria (based on core property, i.e., perf)
* Task Scheduling criteria ('longest first','random')
* Spatial Binding criteria ('longest to fastest', 'random')
* Distribution of task operations ('uniform', 'normal')
* Distribution of core performance ('uniform', 'normal')
* Number of tasks (>0)
* Number of cores (>0)

We fix the order of primitive operations to TSe->RSe->TSc->SBi.
We combine the variables 2-6 to create four different cases that
we will compare under different workload and resource configurations 
and characterize the resulting time to execute the workload.

* Case 1: Early invocation with random criteria (TSe: all, RSe: all, TSc: random, SBi: random)
* Case 2: Late invocation with random criteria (TSe: all, RSe: all, TSc: random, SBi: random)
* Case 3: Early invocation with L2F criteria (TSe: all, RSe: all, TSc: longest first, SBi: longest to fastest)
* Case 4: Late invocation with L2F criteria (TSe: all, RSe: all, TSc: longest first, SBi: longest to fastest)

We will next characterize the TTX of these four cases under three experiment
sets: (1) heterogeneous workload, (2) heterogeneous resource, and (3) dynamic 
resource.

### Effect of workload heterogeneity on TTX

* Resource distribution: Uniform (low=32, high=32)
  * No heterogeneity and dynamism in resource

1. Varying distribution spread

<table>
  <tr>
    <td> Workload distribution mean ((low+high)/2) </td>
    <td> Workload distribution spread (high-low)</td>
    <td> Number of generations </td>
    <td> Number of concurrent tasks per generation </td>
  </tr>
  <tr>
    <td> 1024 </td>
    <td> 0 </td>
    <td> 8 </td>
    <td> 128 </td>
  </tr>
  <tr>
    <td> 1024 </td>
    <td> 6.25% </td>
    <td> 8 </td>
    <td> 128 </td>
  </tr>
  <tr>
    <td> 1024 </td>
    <td> 12.5% </td>
    <td> 8 </td>
    <td> 128 </td>
  </tr>
  <tr>
    <td> 1024 </td>
    <td> 25% </td>
    <td> 8 </td>
    <td> 128 </td>
  </tr>
</table>

<table>
  <tr>
    <td> Workload distribution mean ((low+high)/2) </td>
    <td> Workload distribution spread (high-low)</td>
    <td> Number of generations </td>
    <td> Number of concurrent tasks per generation </td>
  </tr>
  <tr>
    <td> 512 </td>
    <td> 0 </td>
    <td> 8 </td>
    <td> 128 </td>
  </tr>
  <tr>
    <td> 512 </td>
    <td> 6.25% </td>
    <td> 8 </td>
    <td> 128 </td>
  </tr>
  <tr>
    <td> 512 </td>
    <td> 12.5% </td>
    <td> 8 </td>
    <td> 128 </td>
  </tr>
  <tr>
    <td> 512 </td>
    <td> 25% </td>
    <td> 8 </td>
    <td> 128 </td>
  </tr>
</table>

<table>
  <tr>
    <td> Workload distribution mean ((low+high)/2) </td>
    <td> Workload distribution spread (high-low)</td>
    <td> Number of generations </td>
    <td> Number of concurrent tasks per generation </td>
  </tr>
  <tr>
    <td> 2048 </td>
    <td> 0 </td>
    <td> 8 </td>
    <td> 128 </td>
  </tr>
  <tr>
    <td> 2048 </td>
    <td> 6.25% </td>
    <td> 8 </td>
    <td> 128 </td>
  </tr>
  <tr>
    <td> 2048 </td>
    <td> 12.5% </td>
    <td> 8 </td>
    <td> 128 </td>
  </tr>
  <tr>
    <td> 2048 </td>
    <td> 25% </td>
    <td> 8 </td>
    <td> 128 </td>
  </tr>
</table>

Plot: Link

2. Varying number of generations

<table>
  <tr>
    <td> Workload distribution mean ((low+high)/2) </td>
    <td> Workload distribution spread (high-low)</td>
    <td> Number of generations </td>
    <td> Number of concurrent tasks per generation </td>
  </tr>
  <tr>
    <td> 1024 </td>
    <td> 25% </td>
    <td> 1 </td>
    <td> 128 </td>
  </tr>
  <tr>
    <td> 1024 </td>
    <td> 25% </td>
    <td> 2 </td>
    <td> 128 </td>
  </tr>
  <tr>
    <td> 1024 </td>
    <td> 25% </td>
    <td> 4 </td>
    <td> 128 </td>
  </tr>
  <tr>
    <td> 1024 </td>
    <td> 25% </td>
    <td> 8 </td>
    <td> 128 </td>
  </tr>
</table>

2. Varying number of concurrent tasks per generation

<table>
  <tr>
    <td> Workload distribution mean ((low+high)/2) </td>
    <td> Workload distribution spread (high-low)</td>
    <td> Number of generations </td>
    <td> Number of concurrent tasks per generation </td>
  </tr>
  <tr>
    <td> 1024 </td>
    <td> 25% </td>
    <td> 8 </td>
    <td> 16 </td>
  </tr>
  <tr>
    <td> 1024 </td>
    <td> 25% </td>
    <td> 8 </td>
    <td> 32 </td>
  </tr>
  <tr>
    <td> 1024 </td>
    <td> 25% </td>
    <td> 8 </td>
    <td> 64 </td>
  </tr>
  <tr>
    <td> 1024 </td>
    <td> 25% </td>
    <td> 8 </td>
    <td> 128 </td>
  </tr>
</table>

### Effect of resource heterogeneity on TTX

* Workload distribution: Uniform (low=1024, high=1024)
* No dynamism in resource

1. Varying distribution spread

<table>
  <tr>
    <td> Resource distribution mean ((low+high)/2) </td>
    <td> Resource distribution spread (high-low)</td>
    <td> Number of generations </td>
    <td> Number of concurrent tasks per generation </td>
  </tr>
  <tr>
    <td> 1024 </td>
    <td> 0 </td>
    <td> 8 </td>
    <td> 128 </td>
  </tr>
  <tr>
    <td> 1024 </td>
    <td> 6.25% </td>
    <td> 8 </td>
    <td> 128 </td>
  </tr>
  <tr>
    <td> 1024 </td>
    <td> 12.5% </td>
    <td> 8 </td>
    <td> 128 </td>
  </tr>
  <tr>
    <td> 1024 </td>
    <td> 25% </td>
    <td> 8 </td>
    <td> 128 </td>
  </tr>
</table>

<table>
  <tr>
    <td> Resource distribution mean ((low+high)/2) </td>
    <td> Resource distribution spread (high-low)</td>
    <td> Number of generations </td>
    <td> Number of concurrent tasks per generation </td>
  </tr>
  <tr>
    <td> 512 </td>
    <td> 0 </td>
    <td> 8 </td>
    <td> 128 </td>
  </tr>
  <tr>
    <td> 512 </td>
    <td> 6.25% </td>
    <td> 8 </td>
    <td> 128 </td>
  </tr>
  <tr>
    <td> 512 </td>
    <td> 12.5% </td>
    <td> 8 </td>
    <td> 128 </td>
  </tr>
  <tr>
    <td> 512 </td>
    <td> 25% </td>
    <td> 8 </td>
    <td> 128 </td>
  </tr>
</table>

<table>
  <tr>
    <td> Resource distribution mean ((low+high)/2) </td>
    <td> Resource distribution spread (high-low)</td>
    <td> Number of generations </td>
    <td> Number of concurrent tasks per generation </td>
  </tr>
  <tr>
    <td> 2048 </td>
    <td> 0 </td>
    <td> 8 </td>
    <td> 128 </td>
  </tr>
  <tr>
    <td> 2048 </td>
    <td> 6.25% </td>
    <td> 8 </td>
    <td> 128 </td>
  </tr>
  <tr>
    <td> 2048 </td>
    <td> 12.5% </td>
    <td> 8 </td>
    <td> 128 </td>
  </tr>
  <tr>
    <td> 2048 </td>
    <td> 25% </td>
    <td> 8 </td>
    <td> 128 </td>
  </tr>
</table>

Plot: Link

2. Varying number of generations

<table>
  <tr>
    <td> Resource distribution mean ((low+high)/2) </td>
    <td> Resource distribution spread (high-low)</td>
    <td> Number of generations </td>
    <td> Number of concurrent tasks per generation </td>
  </tr>
  <tr>
    <td> 1024 </td>
    <td> 25% </td>
    <td> 1 </td>
    <td> 128 </td>
  </tr>
  <tr>
    <td> 1024 </td>
    <td> 25% </td>
    <td> 2 </td>
    <td> 128 </td>
  </tr>
  <tr>
    <td> 1024 </td>
    <td> 25% </td>
    <td> 4 </td>
    <td> 128 </td>
  </tr>
  <tr>
    <td> 1024 </td>
    <td> 25% </td>
    <td> 8 </td>
    <td> 128 </td>
  </tr>
</table>

2. Varying number of concurrent tasks per generation

<table>
  <tr>
    <td> Resource distribution mean ((low+high)/2) </td>
    <td> Resource distribution spread (high-low)</td>
    <td> Number of generations </td>
    <td> Number of concurrent tasks per generation </td>
  </tr>
  <tr>
    <td> 1024 </td>
    <td> 25% </td>
    <td> 8 </td>
    <td> 16 </td>
  </tr>
  <tr>
    <td> 1024 </td>
    <td> 25% </td>
    <td> 8 </td>
    <td> 32 </td>
  </tr>
  <tr>
    <td> 1024 </td>
    <td> 25% </td>
    <td> 8 </td>
    <td> 64 </td>
  </tr>
  <tr>
    <td> 1024 </td>
    <td> 25% </td>
    <td> 8 </td>
    <td> 128 </td>
  </tr>
</table>


### Effect of resource dynamism on TTX

* Workload distribution: Uniform (low=1024, high=1024)
* No heterogeneity in resource

1. Varying distribution spread

<table>
  <tr>
    <td> Resource distribution mean ((low+high)/2) </td>
    <td> Resource distribution spread (high-low)</td>
    <td> Number of generations </td>
    <td> Number of concurrent tasks per generation </td>
  </tr>
  <tr>
    <td> 1024 </td>
    <td> 0 </td>
    <td> 8 </td>
    <td> 128 </td>
  </tr>
  <tr>
    <td> 1024 </td>
    <td> 6.25% </td>
    <td> 8 </td>
    <td> 128 </td>
  </tr>
  <tr>
    <td> 1024 </td>
    <td> 12.5% </td>
    <td> 8 </td>
    <td> 128 </td>
  </tr>
  <tr>
    <td> 1024 </td>
    <td> 25% </td>
    <td> 8 </td>
    <td> 128 </td>
  </tr>
</table>

<table>
  <tr>
    <td> Resource distribution mean ((low+high)/2) </td>
    <td> Resource distribution spread (high-low)</td>
    <td> Number of generations </td>
    <td> Number of concurrent tasks per generation </td>
  </tr>
  <tr>
    <td> 512 </td>
    <td> 0 </td>
    <td> 8 </td>
    <td> 128 </td>
  </tr>
  <tr>
    <td> 512 </td>
    <td> 6.25% </td>
    <td> 8 </td>
    <td> 128 </td>
  </tr>
  <tr>
    <td> 512 </td>
    <td> 12.5% </td>
    <td> 8 </td>
    <td> 128 </td>
  </tr>
  <tr>
    <td> 512 </td>
    <td> 25% </td>
    <td> 8 </td>
    <td> 128 </td>
  </tr>
</table>

<table>
  <tr>
    <td> Resource distribution mean ((low+high)/2) </td>
    <td> Resource distribution spread (high-low)</td>
    <td> Number of generations </td>
    <td> Number of concurrent tasks per generation </td>
  </tr>
  <tr>
    <td> 2048 </td>
    <td> 0 </td>
    <td> 8 </td>
    <td> 128 </td>
  </tr>
  <tr>
    <td> 2048 </td>
    <td> 6.25% </td>
    <td> 8 </td>
    <td> 128 </td>
  </tr>
  <tr>
    <td> 2048 </td>
    <td> 12.5% </td>
    <td> 8 </td>
    <td> 128 </td>
  </tr>
  <tr>
    <td> 2048 </td>
    <td> 25% </td>
    <td> 8 </td>
    <td> 128 </td>
  </tr>
</table>

Plot: Link

2. Varying number of generations

<table>
  <tr>
    <td> Resource distribution mean ((low+high)/2) </td>
    <td> Resource distribution spread (high-low)</td>
    <td> Number of generations </td>
    <td> Number of concurrent tasks per generation </td>
  </tr>
  <tr>
    <td> 1024 </td>
    <td> 25% </td>
    <td> 1 </td>
    <td> 128 </td>
  </tr>
  <tr>
    <td> 1024 </td>
    <td> 25% </td>
    <td> 2 </td>
    <td> 128 </td>
  </tr>
  <tr>
    <td> 1024 </td>
    <td> 25% </td>
    <td> 4 </td>
    <td> 128 </td>
  </tr>
  <tr>
    <td> 1024 </td>
    <td> 25% </td>
    <td> 8 </td>
    <td> 128 </td>
  </tr>
</table>

2. Varying number of concurrent tasks per generation

<table>
  <tr>
    <td> Resource distribution mean ((low+high)/2) </td>
    <td> Resource distribution spread (high-low)</td>
    <td> Number of generations </td>
    <td> Number of concurrent tasks per generation </td>
  </tr>
  <tr>
    <td> 1024 </td>
    <td> 25% </td>
    <td> 8 </td>
    <td> 16 </td>
  </tr>
  <tr>
    <td> 1024 </td>
    <td> 25% </td>
    <td> 8 </td>
    <td> 32 </td>
  </tr>
  <tr>
    <td> 1024 </td>
    <td> 25% </td>
    <td> 8 </td>
    <td> 64 </td>
  </tr>
  <tr>
    <td> 1024 </td>
    <td> 25% </td>
    <td> 8 </td>
    <td> 128 </td>
  </tr>
</table>