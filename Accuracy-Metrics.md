
In order to assess and quantify the **accuracy** of the phylogenetic inferences made by **_CellPhy_** (Maximum Likelihood) and **_BEAST_** (Bayesian) respectively, **<ins>5 key similarity metrics</ins>** were calculated between each CellCoal origin tree and its respective inferred trees. These include; 

* Normalized Robinson Foulds Distance **(RF)**
* Normalized Jaccard–Robinson–Foulds Distance **(JRF)**
* Normalized Clustering Information Distance **(CID)**
* Quartet Divergence **(Quartet)** 
* Normalized Path Distance **(PathDist)** 
 
Additionally, **_Wilcoxon's signed-rank test_** was also employed to determine the statistical significance of the calculated metrics for each simulated run. 

All of these parameters and statitical tests are completed within the `boxplot_draw.R` script, which is called by a bash caller `boxplot_caller.sh` script, please refer to the two scripts for the entire workflow of the metric calculations. 

&nbsp;

  ## 1. Normalized Robinson Foulds Distance
Industry standard metric for determining accuracy in topology. It measures the symmetric differences between splits and is highly effective for a broad overview of accuracy. 
Though it can be highly sensitive to the displacement of a single tip, indicating only the number of **exact partitions** that were inferred.

The `TreeDist::RobinsonFoulds` package allows for normalization of Robinson Foulds, as seen below. 

```R
  RF_value  <- TreeDist::RobinsonFoulds(current_true, current_inferred, normalize = TRUE)
```
&nbsp;

  ## 2. Normalized Jaccard–Robinson–Foulds Distance
 This metric is a variation of generalized RF distance, using the Jaccard index to apply "weight" to similar clusters. It is a robust metric that provides partial credit if the majority of the clade has overlapped. Thus, indicating how close the partitions inferred by BEAST and/or Cellphy were to that of the origin tree. 

The `Treedist::JaccardRobinsonFoulds` package further allows for normalization of Jaccard Robinson foulds, as seen below. 

```R
  JRF_value <- TreeDist::JaccardRobinsonFoulds(current_true, current_inferred, k = 1.1, normalize = TRUE)
```
&nbsp;

  ## 3. Normalized Clustering Information Distance
  This metric compares the amount of shared information content of splits and clusters found between the true and inferred trees. It is both robust and better than RF and JRF at recognizing when the phylogenetic tree is "mostly correct" within its deep internal structure, as it is less sensitive to "wild" taxa (cells that jump around the tree). 

The `Treedist::ClusteringInfoDistance` package further allows for normalization of CID, and was called as seen below. 

```R 
 CID_value <- TreeDist::ClusteringInfoDistance(current_true, current_inferred, normalize = TRUE)
```
 
&nbsp;

  ## 4. Quartet Divergence 
The metric counts the number of leaf quartets (taxa) that are identical, differ, or are unresolved between the inferred and true trees. The quartet distance is highly sensitive to local inaccuracies, and is ideal when evaluating single-cell phylogenies where leaf placements can be unstable due to dropouts or sequencing noise. Divergence represents the normalized percentage of cells that are surrounded by the correct "neighbor" cells/tips between the two trees.

 The `Quartet::QuartetDivergence` package was used for the metric, as seen below. 

```R  
status_value <- Quartet::QuartetStatus(current_true, current_inferred)
QD_value     <- Quartet::QuartetDivergence(status_value, similarity = FALSE)
 ```

&nbsp;

  ## 5. Normalized Path Distance
This metric looks at the overall phylogenetic map, and assess the Branch length accuracy between the two phylogenetic trees. It specifically calculates the differences in the number of branch lengths between each pair of tips in the tree. 

The `TreeDist::PathDist` package does not support `normalize = TRUE` as an argument, thus Manual Normalization using the Steel and Penny distance (1993) is completed within the script, as seen below 
 
```R
  base_path <- TreeDist::PathDist(current_true, current_inferred)

  # Normalization for Path Distance : Error is relative to the size of the tree 
  n_tips <- length(common)  # total number of taxa (tips) in the tree
  max_path_possible <- sqrt(choose(n_tips, 2) * (n_tips - 1)^2)  #Root mean squared error of path lengths (Steel and Penny Distance)
  Path_dist_norm <- base_path / max_path_possible  # Standardisation 

```

&nbsp;

## Statistical Test - Wilcoxon Signed Rank Test

It is  a non-parametric test that is used to determine whether two dependent (paired) samples differ significantly from each other, employing a ranking comparison of the paired differences. 

The Test was employed within the script to analyze whether the metric values calculated were **statistically significant**, with the p value being assigned at **p < 0.05**. However, there were instances of the p-values being skewed by the _'ceiling effect'_ due to great convergence and optimal metric values from both Cellphy and BEAST models. 


<ins>**Its main assumptions include;**</ins> 

**1. Repeated measurements for the same variables under two different conditions or before and after a treatment:**

  The 5 key metric values calculated to assess the accuracy of inferred phylogeny from both BEAST and Cellphy for the same respective CellCoal Origin tree 


**2. The data being compared should be Metric or Ordinal:** 

The metric values are all quantitative measurements and can thus be used within the statistical test 


**3. No Extreme Outliers in the differences:**

Since the metric values have already been normalized whilst being calculated, there will not be any extreme outliers that could impact the ranking process

&nbsp;

<ins>**Hypotheses:**</ins>

The Wilcoxon test has hypotheses based upon whether there is a major differences within the central tendency, in regards to this project; 

**Null Hypothesis or H₀**: There is no difference (in terms of central tendency) between the CellPhy and BEAST metric values calculated for a respective CellCoal origin tree 

**Alternate Hypothesis or Hₐ**: There is a difference (respect to central tendency) between the CellPhy and BEAST metric values calculated for a respective CellCoal origin tree 

&nbsp;
***
