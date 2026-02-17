Following the details of the scRNA-seq data simulation within the [Generating Ground Truth](https://github.com/Kingteena/scRNA-data-sim/wiki/Ground-Truth-Generation) page and the phylogeny inference detailed in the [Recreating Analysis](https://github.com/Kingteena/scRNA-data-sim/wiki/Recreating-Analysis) page, the following is an analysis of the results derived from the 8 runs simulated in the project. 

&nbsp;

## **MRE Ratio (Mutation Signal to Sequencing Error) comparison**

The "Signal-to-Noise" Threshold held the most informative observations, highlighting major jumps in phylogeny reconstruction accuracy between the simulated runs.  
 
&nbsp;

<ins>**High MRE ratio:**</ins>

_This aligns to the even runs simulated within the project (2, 4, 6, 8)_ 

From Table 1 below, it was evident that the normalized RF metric values gradually decreased across the high-mutation signal runs simulated within the project. Reinforcing that the somatic mutation rate signal is a crucial factor in the accuracy of the phylogeny reconstruction, as a higher proportion of exact partitions were inferred with a high mutation signal. 

A similar trend was also seen for the **additional similarity metrics** calculated, for both BEAST2 and CellPhy inference tools. However, the datasets within Run_8 simulated an extremely High MRE ratio, and represented the best possible data conditions, leading to the p-values became non-significant (p > 0.05) due to hitting the convergence zone. Thus indicating that the null hypothesis was retained, as both inference tools performed well, with no significant difference between them. 

Thus with further innovation and improvement within sequencing technology, the choice of statistical model might becomes less important due to the somatic mutation signal being easily deviated from any noise present within the dataset.

&nbsp;


**_Table 1_: Normalized RF metric summary table for each Even Run, derived from respective** `statistical_summary.txt` **files for each run**
| Simulated Scenario | BEAST2 RF (Average)| CellPhy RF (Average) |Best Performing Model | Key Takeaways|
| :---: | :---: |:---: | :---: | :--- |
| run_2| 0.10| 0.08| CellPhy | Even with the greatest amount of SNVs across the simulation project, The high MRE ratio led to high accuracy of the original partitions| 
| run_4 | 0.09| 0.07| CellPhy | With a slightly higher mutation signal, Cellphy's Maximum Liklihood model inferred tip labels (taxa) more accurately than Bayesian|
| run_6 | 0.07 | 0.86 | BEAST2 | Outlier result for CellPhy, BEAST2 continued to improve with higher mutation signal ratio |
| run_8 | 0.07  | 0.07| TIE | Both models converged and performed very well |

&nbsp;

<ins>**Low MRE ratios:**</ins>

_This aligns to the odd runs simulated within the project (1, 3, 5, 7)_ 

Within Run_1, the only significant differences identified between BEAST2 and CellPhy are metrics 'PathDist' and 'Quartet', with BEAST2 attaining a lower average value. 

This indicated that regardless of a high noise level or high sequencing error, BEAST2 was slightly better than CellPhy at estimating tree topology across time (branch distances) and tip label clusters. Values for all the metrics were seen to improve (closer to zero) from run_1 to run_3, as the sequencing error rate was reduced. However, only **RF and Quartet metrics** were deemed statistically significant (p < 0.05). 

The **lack** of major improvement within the accuracy metrics from run_3 onwards, as seen within table 2, indicates that even with lower sequencing error rates, a somatic mutation signal of **2e-08** was too low, regardless of how 'clean' the datasets were, to infer an accurate cancer cell phylogeny. This is also regardless of which statistical model was employed for the inference, Bayesian (BEAST2) or Maximum Likelihood (CellPhy). 

&nbsp;

**_Table 2_: Quartet Divergence metric summary table for each Odd Run, derived from respective** `statistical_summary.txt` **files for each run**
| Simulated Scenario | BEAST2 Quartet (Average)| CellPhy Quartet (Average) | _p_ value | Key Takeaways|
| :---: | :---: |:---: | :----: | :--- |
| run_1|  0.2529| 0.2640| 0.0389| BEAST2 was slightly more accurate in inferring tip label clusters over CellPhy |
| run_3 | 0.1049| 0.1170| 0.0365| Significant improvement in accuracy due to the lower sequencing error rate, BEAST2 continues to be slightly more accurate|
| run_5 | 0.1097| 0.1157| 0.3906| No significant improvement seen for either inference model |
| run_7 | 0.1050| 0.1127| 0.2081| No significant improvement seen for either inference model |

&nbsp;

## **Outlier Result : Run 6**

In Run 6, we observed a significant performance divergence where BEAST2 maintained high accuracy (RF = 0.07) while CellPhy exhibited a near-total loss of topological resolution (RF = 0.85), especially when compared to the trend of increasing accuracy from the previous 5 runs. 

Detailed below, an analysis of the CellPhy RaxML logs revealed that multiple independent tree searches converged on almost identical log-likelihoods, indicating a **highly 'flat' likelihood surface**. This suggests that for the specific parameter combination of Run 6 , Somatic mutation rate of **2e-07**, and sequencing error rate of **2e-04**, the high percentage of gaps within the dataset resulted in a lack of discriminative phylogenetic mutation signal.
 
BEAST2 (Bayesian) was able to overcome this high level of noise within the dataset by leveraging **Bayesian priors**, whilst CellPhy (Maximum Likelihood) lacked the external constraints necessary to distinguish the true tree topology from the alternative high-likelihood tree candidates. 

&nbsp;

**_This is seen further below within the VCF raxml.log generated for Dataset 2 from Run_6_**

```
[00:00:00] Loaded alignment with 20 taxa and 39098 sites

Alignment comprises 1 partitions and 39098 sites

Partition 0: noname
Model: GT16+FO
Alignment sites: 39098
Gaps: 86.90 %
Invariant sites: 55.34 %


[00:00:00] Generating 10 random starting tree(s) with 20 taxa
[00:00:00] Generating 10 parsimony starting tree(s) with 20 taxa
[00:00:01] Data distribution: max. partitions/sites/weight per thread: 1 / 3259 / 52144

Starting ML tree search with 20 distinct starting trees

[00:00:37] ML tree search #1, logLikelihood: -83735.390598
[00:01:06] ML tree search #2, logLikelihood: -83727.005493
[00:01:33] ML tree search #3, logLikelihood: -83735.382173
[00:02:02] ML tree search #4, logLikelihood: -83735.381920
[00:02:35] ML tree search #5, logLikelihood: -83727.006441
[00:03:06] ML tree search #6, logLikelihood: -83735.385664
[00:03:38] ML tree search #7, logLikelihood: -83735.382695
[00:04:08] ML tree search #8, logLikelihood: -83735.382865
[00:04:33] ML tree search #9, logLikelihood: -83727.872552
[00:05:01] ML tree search #10, logLikelihood: -83735.383240
[00:05:19] ML tree search #11, logLikelihood: -83735.383573
[00:05:39] ML tree search #12, logLikelihood: -83735.383484
[00:06:02] ML tree search #13, logLikelihood: -83735.383311
[00:06:22] ML tree search #14, logLikelihood: -83735.386929
[00:06:40] ML tree search #15, logLikelihood: -83735.383632
[00:06:59] ML tree search #16, logLikelihood: -83735.383710
[00:07:17] ML tree search #17, logLikelihood: -83735.383635
[00:07:36] ML tree search #18, logLikelihood: -83735.383624
[00:07:58] ML tree search #19, logLikelihood: -83735.385960
[00:08:17] ML tree search #20, logLikelihood: -83735.383598

[00:08:17] ML tree search completed, best tree logLH: -83727.005493

```
&nbsp; 

## **Final overview of Project's Result Analysis**
_Key Takeaways between CellPhy and BEAST2 inference models_

&nbsp; 

CellPhy attained slightly greater phylogenetic reconstruction accuracy within the high-signal runs (Runs 2, 4, 8), consistently having lower average metric distances than BEAST2. The high statistical significance seen within Run 4, further adds to this, indicating that when a high enough somatic mutation signal is present, CellPhy's (Maximum Liklihood) single-cell error model infers with greater accuracy than BEAST2. 
 
In comparison, within run_1 and run_3 , the **lowest MRE ratios** (high sequencing error and low somatic mutation rate), BEAST2 performed slightly better within PathDist and Quartet metrics. This highlights that from the simulated runs, BEAST2 was more robust at "scaling" the phylogenetic tree (estimating time/distance) when mutation signal was less discriminative and sequencing errors were frequent. 


&nbsp;

<ins>**Overall**</ins>, through these findings it is evident that, **to a high extent**, sequencing noise directly impacts the accuracy of the reconstructed phylogeny when using Maximum Likelihood (CellPhy) and Bayesian Models (BEAST2). The analysis of the limited simulated data, showcased CellPhy to infer phylogenies more accurately for datasets with a _conspicuous_ somatic mutation rate signal. Whereas BEAST2 was _superior_ in datasets of almost pure noise (high sequencing error rates). 

The project was , however, **limited** in the time and computational resources allocated for the six week summer research, and to back up these primary results found, the analysis should be repeated for a larger dataset _(500 - 1000)_ for each simulated run, alongside a greater range of MRE ratios, to identify whether the concluding statements still stand. Further simulating higher cell populations and genome sites would also be crucial to replicate **practical scRNA-seq data effectively**. 

&nbsp; 

