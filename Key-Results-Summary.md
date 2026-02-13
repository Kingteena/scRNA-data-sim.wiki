Following the details of the scRNA-seq data simulation within the [Generating Ground Truth](https://github.com/Kingteena/scRNA-data-sim/wiki/Ground-Truth-Generation) page and the phylogeny inference detailed in the [Recreating Analysis](https://github.com/Kingteena/scRNA-data-sim/wiki/Recreating-Analysis) page, the following is an analysis of the results derived from the 8 runs simulated in the project. 

## **MRE Ratio (Mutation Signal to Noise) comparison**

The "Signal-to-Noise" Threshold The most striking observation is the jump in accuracy between the Odd and Even runs. 
 
<ins>**High MRE ratio simulated scenarios :**</ins>

_This aligns to the even runs simulated within the project (2, 4, 6, 8)_ 

&nbsp;

The Average RF drops to ~0.06–0.10. This proves that the Mutation Rate (Signal) is the most important factor in reconstruction accuracy. 

| Simulated Scenario | BEAST RF (Average)| CellPhy RF (Average) |Best Performing Model | Key Takeaways|
| :---: | :---: |:---: | :---: | :--- |
| run_2| 0.10| 0.08| CellPhy | |
| run_4 | 0.09| 0.07| CellPhy | With a slightly higher mutation signal, Cellphy's Maximum Liklihood model inferred tip labels (taxa) more accurately than Bayesian|
| run_6 | 0.07 | 0.86 | BEAST | Outlier result for CellPhy, BEAST continued to improve with higher mutation signal ratio |
| run_8 | 0.07  | 0.07| TIE | Both models converged and performed very well |

&nbsp;

<ins>**For Odd Runs  (Low MRE ratios):**</ins>

_This aligns to the odd runs simulated within the project (1, 3, 5, 7)_ 

&nbsp;

* Within Run_1, the only significant differences we see between BEAST and CellPhy are metrics 'PathDist' and 'Quartet, with BEAST with a lower average value. 
This indicates that regardless of a high noise level or high sequencing error, BEAST is slightly better than CellPhy at estimating tree topology across time (branch distances) and tip label clusters. 
* Values for all the metrics were seen to improve (closer to zero) from run_1 to run_3, as the sequencing error rate was reduced. However, only RF and Quartet metrics were deemed statistically significant (p < 0.05). 

* The lack of improvement within the accuracy metrics from run_3 onwards, indicates that even with lower sequencing error rates, a somatic mutation signal of 0.2e-08 is too low regardless of how 'clean' the dataset is to infer an accurate cancer cell phylogeny. This is also regardless of which statistical model is employed for the inference, Bayesian (BEAST) or Maximum Likelihood (CellPhy). 
This is seen within the table _ below for the Quartet divergence metric, values are derived from respective `statistical_summary.txt` files for each run

| Simulated Scenario | BEAST Quartet (Average)| CellPhy Quartet (Average) | _p_ value | Key Takeaways|
| :---: | :---: |:---: | :----: | :--- |
| run_1|  0.2529| 0.2640| 0.0389| BEAST was slightly more accurate in inferring tip label clusters over CellPhy |
| run_3 | 0.1049| 0.1170| 0.0365| Significant improvement in accuracy due to the lower sequencing error rate, BEAST continues to be slightly more accurate|
| run_5 | 0.1097| 0.1157| 0.3906| No significant improvement seen for either inference model used |
| run_7 | 0.1050| 0.1127| 0.2081| No significant improvement seen for either inference model used |

&nbsp;

<ins>**Outlier Result : Run_6**</ins>

In Run 6, we observed a significant performance divergence where BEAST maintained high accuracy (RF = 0.07) while CellPhy exhibited a near-total loss of topological resolution (RF = 0.85), especially when compared to the trend of increasing accuracy from the previous 5 runs. 

Detailed below, an analysis of the CellPhy RaxML logs revealed that multiple independent tree searches converged on almost identical log-likelihoods, indicating a highly 'flat' likelihood surface. This suggests that for the specific parameter combination of Run 6 , Somatic mutation rate of **2e-07**, and sequencing error rate of **2e-04**, the high percentage of gaps within the dataset resulted in a lack of discriminative phylogenetic mutation signal.
 
BEAST (Bayesian) was able to overcome this high level of noise within the dataset by leveraging Bayesian priors (**gt16 model and gt16 error model**), whilst CellPhy (Maximum Likelihood) lacked the external constraints necessary to distinguish the true tree topology from the alternative high-likelihood tree candidates. 

This is seen further below within the VCF raxml.log of Dataset 2 from Run_6 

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

## **Final Takeaways from Project's Result Analysis**

Key Takeaways between CellPhy and BEAST inference models
(excluding the Run 6 anomaly)

* CellPhy's Strength was seen within (Runs 2, 4, 8) or the high-signal runs, CellPhy consistently has a lower average distance than BEAST. 
 * In Run 4, the difference is highly significant, list the p value. This confirms that CellPhy's specialized single-cell error model is superior when there is enough signal to work with.
 
* BEAST's Strengths (Run 1): In the "worst-case" scenario (high seq error and low somatic mutation rate) BEAST actually performed slightly better in PathDist and Quartet. This suggests BEAST is more robust when the data is nearly pure noise. 

* You can use Run 8 as your "Control" for perfect conditions. Since the p-values are all high, you can argue that as technology improves (lower sequencing error), the choice of software becomes less important because the mutation signal is easy to deviate from any noise.

| Simulated Scenario | Better Performing Model| Key Statistic (RF) | Key Takeaways|
| :---: | :---: |:---: | :---: |
| run_ | List | 0.03 | testing|
| run_ | Show  | 0.5| blah|

 This proves that BEAST is better at "scaling" the tree (estimating time/distance) when the mutations are rare and errors are frequent.
 Seen with  Run 4:** Note that as the signal increases, **CellPhy** becomes significantly more accurate than BEAST (p<0.001p is less than 0.001𝑝<0.001). This suggests that CellPhy’s Maximum Likelihood approach is more flexible at using a high volume of SNVs once the "noise" is no longer overwhelming.

Run_8 are the best possible conditions, all 𝑝-values become non-significant. This is the most important takeaway: **Data quality matters more than the algorithm.** If your data is as good as Run 8, it doesn't matter which tool you use.



