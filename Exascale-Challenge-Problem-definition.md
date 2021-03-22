This page outlines the approach to define exascale Challenge Problems for ExCALIBUR.

## Credits

This approach is based heavily on that taken by [the US ECP](https://www.exascale.org)

## Process overview

The general process is:

1. Identify exascale use cases that will become Challenge Problems
2. Define *Category* for the Challenge Problem based on software maturity for exascale application
3. Complete Challenge Problem template (template is below along with examples)
4. For Category 1 Challenge Problems, define a Figure of Merit (FOM) that will be used to measure the performance improvement from the baseline on current systems (examples of FOM definitions are given below).

## Challenge Problem categories

- **Category 1 problems:** Codebase reasonably well-developed for exascale use cases: For these challenge problems, a key concept is the performance baseline, which is a quantitative measure of an application Figure of Merit (FOM) using the fastest computers available at the inception of ExCALIBUR against which the final FOM improvement is measured. This includes systems such as ARCHER2 (maybe DiRAC Tursa for GPU-enabled codes) - systems in the 10–20 PFLOP/s range.
- **Category 2 problems:** Codebase needs substantial work for exascale use cases: Without a well-defined starting point at the 10–20 PFLOP/s scale, it is unclear what FOM improvement would correspond to a successful outcome. A more appropriate measure of success for these applications is whether the necessary capability to execute their exascale challenge problems is in place at the end of the project, not the relative performance improvement throughout the project.

## Challenge Problem definition template

| Property                                                     | Description |
| ------------------------------------------------------------ | ----------- |
| Working group name                                           |             |
| Problem category                                             | (1 or 2)    |
| Physical phenomena and associated models                     |             |
| Numerical approach, algorithms                               |             |
| Simulation details: problem size, complexity, geometry, etc. |             |
| Demonstration calculation requirements                       |             |
| Resource requirements to run demonstration calculation       |             |

## Figure of Merit (FOM) definition for Category 1 Challenge Problems

The Figure of Merit (FOM) is a quantitative measure of the performance of the proposed
Challenge Problem. It is expected that a Challenge Problem should aim to show an increase
of at least 40x on an exascale system compared to the baseline performance on current
systems in the region of 25 PFLOP/s. This FOM will differ from problem to problem and 
should be defined to capture the key performance metric for the use case. Some example
FOMs from the US ECP are provided below.

## Examples

### Challenge Problem definitions

#### Category 1, Example 1: Lattice QCD DWF

| Property                                                     | Description |
| ------------------------------------------------------------ | ----------- |
| Working group name                                           |             |
| Problem category                                             | 1           |
| Physical phenomena and associated models                     | Study the decays of K, D and B mesons. Examine both simple single-hadron final states and more complex processes involving multi-hadron final states, decay-induced mixing, long-distance effects and E&M processes.           |
| Numerical approach, algorithms                               | Use the methods of lattice QCD and a chiral fermion formulation. E&M effects are treated with infinite-volume methods. Linear and bi-linear combinations of composite operators are renormalized non-perturbatively. Requires Lanzcos eigenvectors, deflation, all-2-all propagators, all-mode-averaging, open boundary conditions and Fourier acceleration.            |
| Simulation details: problem size, complexity, geometry, etc. | The target lattice volume is 963 × 384 with a lattice spacing of a = 0.055 fm. The Wilson gauge action and Mobius DWF would be used.            |
| Demonstration calculation requirements                       | Monte Carlo evolution for 5 time units of the physical mass, 963 × 384, a = 0.55 fm ensemble. Start with a replicated equilibrated configuration constructed from 162 periodic copies of a 323 × 64 configuration. Standard suite of measurements on a single configuration.            |
| Resource requirements to run demonstration calculation       | 25% of the full exascale machine for 6 hours for evolution and for 10 hours for measurements.            |

#### Category 2, Example 1: CFD + Combustion (Combustion-Pele)

| Property                                                     | Description |
| ------------------------------------------------------------ | ----------- |
| Working group name                                           |             |
| Problem category                                             | 2    |
| Physical phenomena and associated models                     | Multiscale CFD with reacting flows in both low-Mach and compressible formulations with DNS+LES turbulence resolution with multispecies chemistry.            |
| Numerical approach, algorithms                               | Time-explicit and deferred correction strategies in a compressible and projection-based low Mach formulation, respectively. Finite volume spatial discretizations on block-structured AMR grids with embedded boundaries. Hybrid DNS/LES to enable fully resolved (DNS) treatment where turbulence-chemistry interaction occurs and modeled (LES) treatment to reduce resolution requirements in low heat release portions of the flow.            |
| Simulation details: problem size, complexity, geometry, etc. | Gas-phase simulation of multiple jets (4) interacting in a 14 scale geometry (2.5 cm diameter) derived from a production engine piston bowl with a flat head and centered fuel injector. Multiple pulses including a low-reactivity and high-reactivity fuel capturing cross-mixing and reactions between fuels using ∼30–35 species; 1.5 ms physical simulation time; four levels of hierarchical mesh refinement; finest grid 1.25 μm; realistic environment: >50 bar.            |
| Demonstration calculation requirements                       | Restart from checkpoint that gives us a realistic development of plume into geometry obtained by running the case with restricted resolution. (two levels of mesh refinement), additional refinement added at restart, for a total of four levels, and run 10–20 time steps to compute a realistic grind time that can be used to estimate the cost of the full time horizon.            |
| Resource requirements to run demonstration calculation       | Estimate to run 20-time steps is 1.5 hours using the anticipated full system.            |

### FOM definitions

Example 1: FOM for molecular dynamics (EXAALT)

FOM = (Natom * Ntimesteps) / walltime



