Welcome to the scRNA-data-sim wiki!

 Cancer Cell Lineage Simulation Project

**TODO: Insert overview of the data simulation project here.**

**NOTE:** This Project was designed to be run on the [Phoenix HPC cluster](https://www.adelaide.edu.au/technology/research/high-performance-computing/phoenix-on-premise-hpc) at the University of Adelaide. Details have been given on how to run on other systems, however adjustments may be necessary. 

## Table of Contents
- [Tools Used](#tools-used)
- [Installation](#installation)
- [Pipeline](#pipeline)
- [Scripts](#scripts)


## Tools Used
- [CellCoal](https://github.com/dapogon/cellcoal/)  
- [CellPhy](https://github.com/amkozlov/cellphy/)
- [BEAST2](http://www.beast2.org/)
    - [beast-phylonco](https://github.com/bioDS/beast-phylonco) - Available as a package in BEAST2
    - [BEAGLE](https://github.com/beagle-dev/beagle-lib) - optional but recommended for better performance
- [Conda](https://docs.conda.io/en/latest/) - Optionally use Mamba on HPC systems for faster package resolution
- [TreeDist](https://github.com/ms609/TreeDist) - R Package to compare similarity between phylogenetic trees

## Pipeline
The simulation pipeline is organized into the following steps:
1. **Simulation of Cancer Cell Lineages**: 

- The cancer cell lineages were simulated using **CellCoal (v1.1.1)**, with a loose control of ~52000 SNVs per replicate generated, as this closely replicates the value of SNVs present in practically found scRNA-seq data. 
- The exact parameters selected for the simulation, were acheived through trial and error and are found within a parameter file **parameters_cellcoal.txt** 
- Within the key control parameters implemented, the SNVs were introduced predominately by somatic mutation rate (u), germline SNP rate (c), fixed allelic dropout (D) and sequencing error (E). 

2. **Data Formatting**: 


Convert CellCoal output into formats compatible with downstream analysis tools

3. **Phylogenetic Inference**: Use CellPhy and BEAST2 with the phylonco package to infer phylogenetic trees from the simulated data.
4. **Analysis and Visualization**: Analyze the inferred trees and visualize the results 

## Scripts
For more details about thes scripts, please refer to the respective [README](scripts/README.md).
For more detailed instructions and examples, please refer to the individual scripts and configuration files included in this repository.

