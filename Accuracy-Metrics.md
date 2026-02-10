
In order to assess and quantify the **accuracy** of the phylogenetic inferences made by **_CellPhy_** (Maximum Likelihood) and **_BEAST_** (Bayesian) respectively, **<ins>5 key similarity metrics</ins>** were calculated between each CellCoal origin tree and its respective inferred trees. These include; 

* Normalized Robinson Foulds Distance **(RF)**
* Normalized Jaccard–Robinson–Foulds Distance **(JRF)**
* Normalized Clustering Information Distance **(CID)**
* Quartet Divergence **(Quartet)** 
* Normalized Path Distance **(PathDist)** 
 
Additionally, **_Wilcoxon's signed-rank test_** was also employed to determine the statistical significance of the calculated metrics for each simulated run. 

All of these parameters and statitical tests are completed within the `boxplot_draw.R` script, which is called by a bash caller `boxplot_caller.sh`, please refer to the script for the entire workflow of the calculations. 

&nbsp;

  ## 1. Normalized Robinson Foulds Distance
This metric is the industry standard for determining accuracy in topology. It measures the symmetric differences between bipartitions or splits and is highly effective for a broad overview of accuracy, though it can be highly sensitive to the displacement of even a single leaf, indicating only the number of exact partitions that were inferred. The TreeDist package allows for normalization of Robinson Foulds, and was called as seen below. 

```R
  RF_value  <- TreeDist::RobinsonFoulds(current_true, current_inferred, normalize = TRUE)
```
&nbsp;

  ## 2. Normalized Jaccard–Robinson–Foulds Distance
 This metric is a variation of the RF distances, which uses the Jaccard index to apply "weight" to similar clusters. It is a robust metric that provides  
 partial credit if the majority of the clade has overlapped, indicating how close the partitions inferred by BEAST and/or Cellphy were to that of the
 origin tree. The Treedist package further allows for normalization of Jaccard Robinson foulds, and was called as seen below. 

```R
  JRF_value <- TreeDist::JaccardRobinsonFoulds(current_true, current_inferred, k = 1.1, normalize = TRUE)
```
&nbsp;

  ## 3. Normalized Clustering Information Distance
  This metric focuses on the amount of shared information content of splits and clusters found between the true and inferred trees. It is quite robust 
  and is better than RF and JRF at recognizing when the phylogenetic tree is "mostly correct" within its deep internal structure, as it is less sensitive to "wild" taxa (cells that jump around the tree). The Treedist package further allows for normalization of CID, and was called as seen below. 

```R 
 CID_value <- TreeDist::ClusteringInfoDistance(current_true, current_inferred, normalize = TRUE)
```
 
&nbsp;

  ## 4. Quartet Divergence 
The metric counts the number of leaf quartets (taxa) are identical, differ, or are unresolved between the inferred and true trees. The quartet distance is highly sensitive to local inaccuracies, thus it is ideal when evaluating single-cell phylogenies where leaf placements can be unstable due to dropouts or sequencing noise. The symmetric divergence is then calculated, representing the normalized percentage of cells that are surrounded by the correct "neighbor" cells/tips between the trees. The Quartet package was used for the metric, as seen below. 

```R  
status_value <- Quartet::QuartetStatus(current_true, current_inferred)
QD_value     <- Quartet::QuartetDivergence(status_value, similarity = FALSE)
 ```

&nbsp;

  ## 5. Normalized Path Distance
  PathDist does not support normalize = TRUE as an argument, Manual Normalization is needed,  Is the overall 'global phylogenetic map' or distance                    
  between taxa correct between the trees?
: Unlike the first four metrics (which only care about the shape), Path Distance measures Branch Length Accuracy.
 The difference in the number of "steps" (or branch lengths) between every pair of tips in the tree.
```R
  base_path <- TreeDist::PathDist(current_true, current_inferred)

  # Normalization for Path Distance : Error is relative to the size of the tree 
  n_tips <- length(common)  # total number of taxa (tips) in the tree
  max_path_possible <- sqrt(choose(n_tips, 2) * (n_tips - 1)^2)  #Root mean squared error of path lengths (Steel and Penny Distance)
  Path_dist_norm <- base_path / max_path_possible  # Standardisation 

```

&nbsp;

## Wilcoxon Signed Rank Test
non-parametric test that does not assume normal distribution of data. It is ideal for paired, often skewed accuracy data, providing robust, rank-based comparisons. 