
Single-cell RNA sequencing (scRNA-seq) data can be used to identify Single Nucleotide Variants (SNVs) to infer cancer cell phylogenies (clonal evolution), however, there are several key setbacks that limit the accuracy of its inference; 

### 1. High Sparsity and Technical Dropouts
The presence of high sparsity and technical dropouts within scRNA-seq data leads to many expressed genes not being detected in individual cells and thus creating missing data. Therefore when inferring phylogenies, it will lead to poorly resolved tree and inaccurate branch lengths as tree reconstruction models used can become **trapped** in the 'local optimal' tree.  

### 2. Low Sequencing Coverage
scRNA-seq only captures actively transcribed genes, thus many somatic mutations that drive cancer evolution but reside in non-coding regions or in genes that are not expressed are missed. This low coverage makes it hard to distinguish between true mutations and sequencing/technical errors when constructing the phylogenetic trees.

### 3. Impact of Variable cell states and expression levels
Expression levels can also waiver due to cell state, cell cycle stage, or environmental factors, and this noise could be mistaken for actual genetic evolutionary shifts which can mask any underlying clonal evolution. 


***

### _Through this project, we aimed to incorporate these limiting factors into the simulated cell cancer lineages, in order to replicate practical scRNA-seq as close as possible._ 

&nbsp;

CellCoal was employed to simulate **8** different simulation scenarios; for each scenario 100 datasets were generated with a limited genome length **(500,000 sites)**, number of cells **(20 cells)** and population size **(10,000)** to account of the time period allocated for the research project.
 
Further, as detailed below, within each of the parameter files, the remaining specified parameters were constant to replicate similar standards seen for practical scRNA-seq data, especially a sequencing coverage of **10X** and allelic dropout rate (ADO) of **1e-5**. Refer to `<CellCoal_Sim_script>` for additional information about parameter files 

&nbsp;

```
[PARAMETER FILE for CellCoal] [text in brackets will be ignored]
	
[COALESCENT]
	[number of replicates] n100
	[number of cells] s20
	[number of sites] l500000
	[effective population size] e10000

[GENEALOGY MODIFIERS]
	[root branch length ratio] k0.5

[MUTATION MODEL]
	[germline SNP rate] c2e-10
	[base frequencies]	f0.25 0.25 0.25 0.25
	[mutation matrix ACGT x ACGT] r0 1 1 1
									1 0 1 1
									1 1 0 1
									1 1 1 0

[scWGA PARAMETERS]
	[fixed allelic dropout (ADO)] D1e-5

[NGS PARAMETERS]
	[sequencing coverage; reads simulated] C10

[OUTPUT]
	[print trees] 6
	[print replicates in individual folders] v
	[results folder name] o(specify your output folder)
```


### _Simulating Error Rates_ 
---

In order to count for the 'low coverage' commonly see in scRNA-seq data, a key factor of the project was focusing on the relationship between the  Somatic Mutation Rate (signal defining evolutionary history) and the Sequencing Error Rate (the obscuring noise). The MRE ratio, as seen below, was varied across each of the runs, with Runs 1, 3, 5 and 7 with _Low MRE Ratios_ and Runs 2, 4, 6 and 8 with _High MRE ratios_.  

$$ MRE = \frac{\text{Somatic Mutation Rate}}{\text{Sequencing Error Rate}} $$

<ins>As detailed in Table 1,</ins> this examined the extent to which **varying levels of sequencing noise** impact the accuracy of the reconstructed phylogeny, and whether a high density of **"true"** SNVs could effectively buffer against the noise added by sequencing errors.

&nbsp;

**_Table One_ -> SNR ratios for each respective run simulated and Average SNV's expected**

| **Run Number** | **Somatic Mutation Rate** | **Sequencing Error rate** |   **MRE Ratio Value**      | **Average SNVs Generated** |
|:---------------|:-------------------------:|--------------------------:|---------------------------:|---------------------------:|
|      1         |         2e-08             |          9e-04            |       **2.2e-05**          |           54,000           |  
|      2         |         2e-07             |          5e-04            |       **4.0e-04**          |           53,000           | 
| &nbsp; | &nbsp; |
|      3         |         2e-08             |          7e-04            |       **2.9e-05**          |           50,000           | 
|      4         |         2e-07             |          4e-04            |       **5.0e-04**          |           50,000           |
| &nbsp; | &nbsp; |
|      5         |         2e-08             |          5e-04            |       **4.0e-05**          |           38,000           |  
|      6         |         2e-07             |          2e-04            |       **1.0e-03**          |           36,000           |  
| &nbsp; | &nbsp; |
|      7         |         2e-08             |          3e-04            |       **6.7e-05**          |           27,000           |
|      8         |         2e-07             |          6.5e-05          |       **3.1e-03**          |           23,000           |  

 
### _Incorporating Cell and Gene Expression States_ 
---
Further, in order to capture the variable expression levels seen within scRNA-seq, **cell states and gene expression states** were also incorporated during the processing of the simulated datasets using Python's `<numpy>` package. The following are extracted from the `<new_expression.py>` script; 

&nbsp;

<ins>Firstly,</ins> cells are assigned states using a **_Discrete uniform distribution_**; in which it is maintained that at least 2 of each cell-state is present after the assignment has been completed 

```python
def assign_cells_to_states(cnames, nstates):
    """
    Assigns cells to one of k states using a Uniform distribution.

    Parameters:
    - cnames (list): contains cell names for a tree.
    - alpha (list or array): Dirichlet concentration parameters for the states.

    Returns:
    - cell_states: A list containing the State of each cell.
    """
    # Ensure at least 2 distinct states are chosen (matching original logic)
    while True:
        # Uniform distiribution: Just pick a random integer for each cell
        cell_assignments = np.random.randint(0, nstates, size=len(cnames))
        
        if len(set(cell_assignments)) >= 2:
            break # Typically this will always succeed on the first try, but we keep the safety check just in case.
            
    return cell_assignments
```

&nbsp;

<ins>Gene expression states</ins> are then further assigned using a **_Dirichlet distribution_** and its key concentration parameter 

``` python
def simulate_state_ges(nstates, ngenes, alpha_ges):
    """
    Simulate Gene Expression States (GES) for each state.
    
    Parameters:
        nstates: int, number of cell states (k)
        ngenes: int, number of genes (m)
        alpha_ges: float, concentration parameter for the Dirichlet distribution
        
    Returns:
        ges: array of shape (nstates, ngenes), GES for each state
    """
    ges = np.random.dirichlet([alpha_ges] * ngenes, nstates)
    return ges
```
&nbsp;

<ins>The cell counts</ins> are also within a **_Discrete uniform distribution_**, with specified library sizes of `<MAXLIB = 5000>` and `<MINLIB = 1000>` which are derived from other simulation studies previously completed. As seen below, the expression matrix is ,however, based on a **_Poisson distribution._** 

```python 
    # 4. Generate Poisson Counts for the WHOLE matrix at once
    expression_matrix = np.random.poisson(means)
```
&nbsp;
