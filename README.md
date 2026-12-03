# Introduction to Water Systems Modelling with EPANET and L-Town
 
Training material of the **SPRING Doctoral Network** (Marie Skłodowska-Curie Actions) for doctoral candidates
starting work on critical-infrastructure resilience. It introduces drinking-water network modelling with
EPANET, then uses the **L-Town** benchmark as a digital twin for experiments: baselines, leaks, datasets,
incidents, cyber-attacks, sensor faults and water–energy dependencies.
 
Everything runs **in a web browser** with [WEPANET](https://kios-research.github.io/WEPANET/) and its built-in
Python Notebook (Python and [EPyT](https://github.com/OpenWaterAnalytics/EPyT) running in the browser).
No installation is needed. No water-engineering background is assumed; basic Python is enough.
 
Prepared by the KIOS Research and Innovation Center of Excellence, University of Cyprus.
 
## Quick start
 
1. Open **WEPANET**: <https://kios-research.github.io/WEPANET/> (Chrome, Edge or Firefox).
2. Open the network the notebook asks for:
   * **L-Town** for the L notebooks: *Benchmarks > Open a Network > L-Town*.
   * One of the **A6\_\*.inp** files of this repository for the N notebooks: *File > Open*.
3. Press **Analyze** to run the simulation.
4. Open the notebook panel: *Plugins > Python Notebook*. Load a notebook with the folder icon, either
   *From This Computer* (after downloading this repository) or from a GitHub link to the `.ipynb` file.
5. Run the cells from top to bottom (*Run All*, or Shift+Enter cell by cell).
The first time you run a cell, the browser downloads Python and installs EPyT. This takes about a minute and
needs internet access. After that, cells run in seconds (a one-week L-Town simulation takes about 7 s).
 
The notebooks never change the project open in WEPANET: L2–L8 work on a copy of the network
(`experiment.inp`).
 
## Contents
 
### Slides
 
[`SPRING-DN-Introduction to Drinking Water Systems Modelling with EPANET and LTOWN.pdf`](SPRING-DN-Introduction%20to%20Drinking%20Water%20Systems%20Modelling%20with%20EPANET%20and%20LTOWN.pdf)
contains the lecture slides that go with this repository.
 
### Part A · EPANET exercises (input files)
 
Small networks used in the introductory exercises. Open them in WEPANET with *File > Open*.
 
| File | Exercise |
|---|---|
| `A6_1_gravity.inp` | A6.1 · Gravity main A–E |
| `A6_2_branch_initial.inp`, `A6_2_branch_redesigned.inp` | A6.2 · Branch to G, before and after redesign |
| `A6_3_timeseries_before.inp`, `A6_3_timeseries_optimized.inp` | A6.3 · 72 h simulation, before and after optimisation |
| `A6_4_factory.inp` | A6.4 · Demand categories (factory at E) |
| `A6_5_chlorine.inp` | A6.5 · Chlorination |
| `A6_6_contamination.inp` | A6.6 · Contamination at C |
 
### N · Python Notebook basics (small networks)
 
| Notebook | Open first | What you do |
|---|---|---|
| [N1 · First steps with the `wepanet` module](N1_wepanet_basics.ipynb) | `A6_3_timeseries_optimized.inp` | Read the open project and its results from Python; plot time series |
| [N2 · Network design with EPyT](N2_design_with_epyt.ipynb) | `A6_3_timeseries_before.inp` | Check a design, test pipe sizes automatically, send the chosen design back to the map |
| [N3 · Chlorine and water age](N3_water_quality.ipynb) | `A6_5_chlorine.inp` | Water-quality simulation: chlorine decay and water age |
| [N4 · Which nodes are the most vulnerable?](N4_contamination_vulnerability.ipynb) | `A6_6_contamination.inp` | Inject a contaminant at every junction in turn and rank them by the demand reached |
 
### L · Experiments on the L-Town digital twin
 
L-Town is a realistic benchmark town network (782 junctions, three pressure zones, one pump and one tank).
Open it from WEPANET's Benchmarks menu before running these notebooks.
 
| Notebook | Question | Main result |
|---|---|---|
| [L1 · Explore the twin](L1_explore_the_twin.ipynb) | What is in the model? | 43 km of pipes, 3 pressure zones, 3 demand patterns |
| [L2 · Baseline and virtual sensors](L2_baseline_and_sensors.ipynb) | What is normal? | One week at 10 virtual pressure sensors, saved as a CSV |
| [L3 · One leak, one experiment](L3_leak_experiment.ipynb) | What does one leak look like? | An 11.5 m³/h leak lowers pressure by only 0.16 m at the best sensor |
| [L4 · A labelled leak dataset](L4_monte_carlo_dataset.ipynb) | Which leaks can 10 sensors detect? | 30 random leaks; 24 detected with a 0.1 m rule |
| [L5 · Incident: the pump stops](L5_incident_pump_outage.ipynb) | How long can the high zone survive a pump failure? | 26 to 41 h, depending on the tank level |
| [L6 · A PLC and a false-data-injection attack](L6_plc_false_data_injection.ipynb) | What can a false sensor value do? | A frozen level reading empties the tank; customers lose pressure 33 h later. A digital twin flags it at once |
| [L7 · Sensor faults](L7_sensor_faults.ipynb) | Is it the network or the sensor? | Comparing each sensor with the others catches bias, drift, stuck and noisy sensors; comparing with the model alone misses two of them |
| [L8 · Water needs energy](L8_water_energy_pump.ipynb) | What does cheap pumping cost in resilience? | Night-only pumping saves about 40% of the cost but loses up to 11 h of service in a 24 h power outage |
 
L1–L5 introduce the experiment loop (baseline, change one thing, rerun, compare, repeat). L6–L8 run the
network one time step at a time with a PLC written in Python, so that attacks, faults and power cuts can be
inserted into the control loop. Each notebook ends with exercises.
 
## Suggested paths
 
* **New to water networks:** slides, then the Part A exercises in WEPANET, then N1–N4.
* **Training-school session (90 min):** L1–L5 in class; L6–L8 as an optional extension or homework.
* **Cyber-physical security and diagnosis:** L2, L6, L7.
* **Incident response and interdependencies:** L5, L8.
## Running the notebooks outside WEPANET
 
The notebooks are written for WEPANET's built-in Python Notebook. They use the `wepanet` module, which only
exists there, to find the open network (`wepanet.inp_file`) and to show tables and selections in the app.
To run them in Jupyter on your own computer:
 
```bash
pip install epyt numpy matplotlib networkx
```
 
Then set the network path yourself (for example `inp = "L-TOWN.inp"` in place of `wepanet.inp_file`) and
replace the `wepanet.table(...)` and `wepanet.select_node(...)` calls with `print(...)` or remove them.
N1 reads results directly from WEPANET and has no offline equivalent.
 
## Tools and data
 
* **WEPANET**, web-based EPANET by KIOS: <https://kios-research.github.io/WEPANET/>
* **EPyT**, the EPANET Python Toolkit: <https://github.com/OpenWaterAnalytics/EPyT>
* **EPANET** (US EPA, Open Water Analytics): <https://github.com/OpenWaterAnalytics/EPANET>
* **L-Town** benchmark network: <https://doi.org/10.5281/zenodo.4017658> (CC BY 4.0)
## Acknowledgement
 
This project has received funding from the European Union's Horizon Europe research and innovation programme
under the Marie Skłodowska-Curie grant agreement No 101227080 (SPRING).
 
