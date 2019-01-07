# Experiment ideas for the calculator

We have the following free variables in the calculator:

    * Order of primitive operations (Task selection, Resource selection, Temporal binding, Spatial binding)
    * Task selection criteria (based on task property, i.e., ops)
    * Resource selection criteria (based on core property, i.e., perf)
    * Temporal Binding criteria ('longest first','random')
    * Spatial Binding criteria ('l2f', 'random')
    * Distribution of task operations ('uniform', 'normal')
    * Distribution of core performance ('uniform', 'normal')
    * Number of tasks (>0)
    * Number of cores (>0)

For different workloads and resources, we investigate how we can 
**minimize TTX** by configuring the free variables. 

Initial list of experiments:

* Effect of task selection criteria on the TTX
* Effect of resource selection criteria on the TTX
* Effect of the temporal binding criteria on the TTX
* Effect of the spatial binding criteria on the TTX
* Effect of the order of primitives on the TTX

Each of the five experiments are run with three types of 
workload and resource combinations:

* Homogeneous, static workload and homogeneous, static resource
* Heterogeneous, static workload and heterogeneous, static resource
* Heterogeneous, dynamic workload and heterogeneous, dynamic resource


## Effect of the temporal binding criteria on the TTX

Fixed parameters:
* Order of primitive operations: Task selection, Resource selection, Temporal binding, Spatial binding
* Task selection criteria: all
* Resource selection criteria: all
* Distribution of task operations: 'uniform' (homogeneous), 'normal' (heterogeneous)
* Distribution of core performance: 'uniform' (homogeneous), 'normal' (heterogeneous)
* Temporal Binding criteria: 'random'

Experiment table:
<table>
  <tr>
    <td>Tasks</td>
    <td colspan="4" align="center">Binding Criteria</td>
  </tr>
  <tr>
    <td></td>
    <td colspan="2" align="center">Random</td>
    <td colspan="2" align="center">L2F</td>
  </tr>
  <tr>
    <td></td>
    <td>Strong scaling</td>
    <td>Weak scaling</td>
    <td>Strong scaling</td>
    <td>Weak scaling</td>
  </tr>
  <tr>
    <td align="center">16</td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td align="center">32</td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td align="center">64</td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td align="center">128</td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td align="center">256</td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td align="center">512</td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td align="center">1024</td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td align="center">2048</td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td align="center">4096</td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
</table>