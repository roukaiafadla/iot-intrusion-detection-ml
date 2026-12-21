# Intrusion detection in network traffic: supervised and unsupervised learning

Final project for the **Machine Learning and Data Mining** course at ESI-SBA (Higher School of Computer Science 08 May 1945, Sidi Bel Abbès), 2026–2027, supervised by Dr. H. Naoum.

**Team:** Khiter Sara Nadjet · Fadla Rekia · Adjeneg Nour Elhouda

**Full report :** [`docs/report.pdf`](docs/report.pdf)

<p align="center">
  <img src="docs/images/app-overview.png" width="600" alt="Shiny application overview">
</p>

## The result in one sentence

**The choices mattered more than the algorithms.** Most of the work went into picking the right data for each method, cleaning it, and preparing it differently for each algorithm. The goal was a score we can trust and explain, not the highest score.

| Family | Dataset | Method | Test F1 | How it was chosen |
|---|---|---|---:|---|
| Supervised | UNSW-NB15 | KNN | 0.879 | k = 11, 5-fold CV |
| Supervised | UNSW-NB15 | Decision tree (deployed) | 0.886 | 302 → 42 leaves, 1-SE pruning |
| Unsupervised | N-BaIoT | K-means | 0.999 | k = 14, best silhouette |
| Unsupervised | N-BaIoT | DBSCAN | 0.995 | eps = 1.135, minPts = 26 |

F1 is for the attack (or botnet) class. The supervised and unsupervised scores come from different datasets and tasks and must not be compared. The clustering algorithms never saw labels; benign-versus-botnet labels were used afterwards only to check what the clusters contain.

## Findings

1. **Each family got its own dataset.** A first iteration showed that TON_IoT was too easy for classifiers (F1 0.996 at k = 1, a flat curve) and that UNSW-NB15 clustered badly (purity 0.67). UNSW-NB15 is used for KNN and the tree, N-BaIoT (Danmini doorbell) for K-means and DBSCAN.
2. **Removing duplicates changed the problem.** 37 % of UNSW-NB15 rows were exact copies, and 88 % of the "Generic" attacks were repeats. After removing duplicates and conflicting records (257,673 → 151,239 rows, 41 % removed), our scores are lower than many published ones, but no flow appears in both training and test.
3. **Preprocessing is method-specific.** Min-max scaling raises KNN from F1 0.814 to 0.873. The same scaling does nothing for the tree, which improved when we stopped binning and scaling its input (0.876 → 0.886).
4. **KNN and the tree tie.** The single holdout favours the tree, but repeated holdouts, 10-fold CV and leave-one-out put them within one standard deviation (10-fold error 9.8 % vs 9.9 %). We deploy the tree because it is about four times faster (2.8 s vs 11.7 s) and its rules can be read.
5. **Clusters follow behaviour, not attack names.** Both clusterings separate botnet from benign traffic almost perfectly. The adjusted Rand index stays near 0.5 because some attack classes produce identical traffic statistics. DBSCAN gives tighter clusters (Davies-Bouldin 0.414 vs 0.611) and leaves 2.6 % of test flows as noise.

<p align="center">
  <img src="docs/images/cleaning.png" width="520" alt="Rows after each cleaning step">
</p>

## Method

- **Split first.** A stratified 70/30 split (30,005 sampled flows → 21,007 train / 8,998 test) is made before any transformation. Scaling, IQR capping, feature selection and PCA are learned on the training set only.
- **KNN preprocessing:** drop random TCP sequence numbers, add 4 ratio attributes, log transform, IQR capping, min-max scaling, one-hot encoding, then 62 → 32 attributes (near-zero variance, correlation above 0.95, information gain below 0.01).
- **Decision tree:** raw values plus constructed ratios only.
- **Clustering:** signed log, z-score, PCA (115 → 13 dimensions) on a balanced N-BaIoT sample.
- **Evaluation:** holdout, repeated random sampling, 10-fold CV, leave-one-out, train versus test error, with and without preprocessing. Fixed seeds (`set.seed(42)`).

## Shiny application

The app deploys all four models, not only the best one, so a user can see how they react to the same flow. It has a detector page and a batch page (CSV of up to 5,000 flows) for each family, plus an evaluation page with the project's tables and figures.

<p align="center">
  <img src="docs/images/app-detector.png" width="520" alt="Supervised detector">
</p>

## Repository structure

```text
01_unsw_inspect.R   02_unsw_clean.R   03_unsw_split.R
04_unsw_transform_knn.R   05_unsw_reduce_knn.R   06_unsw_knn.R   07_unsw_tree.R
08_nb_prepare.R   09_nb_transform.R   10_nb_cluster.R
11_unsw_evaluation.R   12_nb_evaluation.R
app/      Shiny application
docs/     report and figures
models/   fitted models and preprocessing parameters
results/  tables and figures
```

## Run it

1. Install R and the packages: `tidyverse, caret, class, rpart, rpart.plot, cluster, clusterSim, dbscan, FSelectorRcpp, corrplot, gridExtra, shiny, bslib`.
2. Download the data (not included because of its size):
   - [UNSW-NB15](https://research.unsw.edu.au/projects/unsw-nb15-dataset): `data/unsw/unsw_train.csv` and `data/unsw/unsw_test.csv`
   - [N-BaIoT](https://archive.ics.uci.edu/dataset/442/detection+of+iot+botnet+attacks+n+baiot), device 1 (Danmini doorbell): the 11 CSV files in `data/nbaiot/`
3. Run the scripts in order, `01` to `12`, from the project root, then `shiny::runApp("app")`.

## Limitations

- **Testbed data.** UNSW-NB15 attacks were generated on a testbed. The tree relies most on TTL attributes, which may partly identify the attack machines rather than the attacks. Performance on a real network is unknown.
- **Hard classes.** Fuzzers are detected 63 % of the time and Analysis 33 %; 8.2 % of normal flows raise a false alarm, too many for production without a second stage.
- **Not comparable with published scores**, because we merged the official files, removed duplicates and re-split.
- **Clustering.** The N-BaIoT clusters were found on equal class sizes, not realistic proportions, and there is no single right k: the criteria disagree between 7, 10 and 14.

**Next steps:** test the tree on traffic captured outside a testbed, with and without the TTL attributes; add a second-stage model trained on Fuzzers and normal traffic; cluster N-BaIoT with realistic class proportions.

## References

1. Moustafa, N., Slay, J. (2015). *UNSW-NB15: a comprehensive data set for network intrusion detection systems.* MilCIS.
2. Meidan, Y. et al. (2018). *N-BaIoT: network-based detection of IoT botnet attacks using deep autoencoders.* IEEE Pervasive Computing 17(3).
3. Moustafa, N. (2021). *TON_IoT datasets* (network subset, first iteration only).
