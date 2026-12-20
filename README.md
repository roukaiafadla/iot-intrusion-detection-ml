# Network Intrusion Detection with Supervised and Unsupervised Learning

A machine learning project exploring network intrusion detection through two complementary approaches: supervised classification of network traffic and unsupervised clustering of IoT botnet traffic.

**Course:** Machine Learning and Data Mining  
**Institution:** ESI-SBA — Higher School of Computer Science 08 May 1945, Sidi Bel Abbès, Algeria  
**Academic year:** 2026–2027  
**Supervisor:** Dr. H. Naoum

## Overview

This project investigates how machine learning techniques can support network intrusion detection using two public datasets:

- **UNSW-NB15:** binary classification of normal versus attack traffic using K-Nearest Neighbors (KNN) and a decision tree.
- **N-BaIoT:** unsupervised exploration of benign and botnet traffic using K-means and DBSCAN.

The workflow covers data inspection, cleaning, preprocessing, dimensionality reduction, model training, evaluation, and an interactive R Shiny application.

## Results

| Approach | Dataset | Method | Reported test F1-score |
|---|---|---|---:|
| Supervised | UNSW-NB15 | KNN | 0.879 |
| Supervised | UNSW-NB15 | Pruned decision tree | 0.886 |
| Unsupervised | N-BaIoT | K-means | 0.999 |
| Unsupervised | N-BaIoT | DBSCAN | 0.995 |

### Main findings

- The pruned decision tree achieved a slightly higher F1-score than KNN. It was selected for the application because it is interpretable and computationally efficient.
- Both clustering methods obtained high reported F1-scores when their clusters were evaluated against benign-versus-botnet labels.
- The experiments illustrate the potential of different learning approaches, while also highlighting the importance of preprocessing and evaluation design.

**Evaluation note:** The supervised and unsupervised results come from different datasets and tasks and should not be compared directly. In the clustering experiment, labels were not used to fit the clustering algorithms; they were used afterward for evaluation. The reported clustering F1-scores should therefore be interpreted in the context of the cluster-to-label evaluation procedure, not as evidence of perfect detection or real-world generalization.

## Datasets

### UNSW-NB15

UNSW-NB15 contains normal network traffic and multiple categories of attack traffic.

- **Task:** binary classification — normal versus attack.
- **Models:** KNN and a pruned decision tree.
- **Source:** [UNSW-NB15 dataset](https://research.unsw.edu.au/projects/unsw-nb15-dataset)

The official training and testing files were combined for data preparation. After duplicate and conflicting-record handling, the dataset was reduced from 257,673 to 151,239 rows. A new stratified 70/30 train-test split was then created.

### N-BaIoT

N-BaIoT contains network traffic associated with benign IoT behavior and botnet infections, including Mirai and Gafgyt.

- **Device:** Danmini Doorbell.
- **Task:** unsupervised clustering and subsequent evaluation against benign-versus-botnet labels.
- **Models:** K-means and DBSCAN.
- **Source:** [N-BaIoT — UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/442/detection+of+iot+botnet+attacks+n+baiot)

The experiment used a balanced sample and reduced the feature space from 115 features to 13 principal components before clustering.

## Methodology

### 1. Data preparation

- Inspected data types, class distributions, duplicates, conflicting records, and missing values.
- Prepared each dataset according to its learning task.
- Created a stratified 70/30 split for the supervised experiment.
- Applied transformations and learned preprocessing steps within the relevant training pipeline.

### 2. Supervised learning

**K-Nearest Neighbors (KNN)**

The KNN pipeline included:

- Log transformations for selected features.
- IQR-based outlier capping.
- Min-max scaling and one-hot encoding.
- Feature reduction from 62 to 32 attributes.
- Hyperparameter selection through five-fold cross-validation, resulting in \(k = 11\).

**Decision tree**

- Engineered ratio-based features.
- Trained and pruned a decision tree using the one-standard-error rule.
- Obtained a pruned tree with 42 leaves.
- Compared predictive performance and interpretability with KNN.

The decision tree was selected for the application because its performance was comparable to KNN while offering greater interpretability and lower computational cost.

### 3. Unsupervised learning

The N-BaIoT pipeline included:

- Data inspection, preparation, and sampling.
- Signed-log transformation and z-score standardization.
- Principal Component Analysis (PCA), reducing 115 features to 13 components.
- K-means with \(k = 14\).
- DBSCAN with \(\varepsilon = 1.135\) and `minPts = 26`.

The clustering algorithms were fitted without class labels. Reference labels were used afterward to evaluate the correspondence between clusters and benign-versus-botnet traffic.

### 4. Evaluation

The project explored multiple evaluation procedures, including:

- Holdout evaluation.
- Random-sampling experiments and cross-validation.
- Leave-one-out evaluation.
- Training-versus-test error comparisons.
- Comparisons with and without selected preprocessing steps.
- Clustering evaluation using centroid-distance and cluster-quality measures.

Fixed random seeds were used in the scripts to support reproducibility.

## Interactive Shiny Application

The repository includes an R Shiny application for interacting with the implemented detection methods.

Its functionality includes detector selection, batch analysis, and evaluation-related features.

To launch the application after completing the setup and running the required scripts:

```r
shiny::runApp("app")
```

## Repository Structure

```text
.
├── 01_unsw_inspect.R
├── 02_unsw_clean.R
├── 03_unsw_split.R
├── 04_unsw_transform_knn.R
├── 05_unsw_reduce_knn.R
├── 06_unsw_knn.R
├── 07_unsw_tree.R
├── 08_nb_prepare.R
├── 09_nb_transform.R
├── 10_nb_cluster.R
├── 11_unsw_evaluation.R
├── 12_nb_evaluation.R
├── app/
├── docs/
├── models/
├── results/
└── Projet_final.Rproj
```

- `01`–`07`: UNSW-NB15 inspection, cleaning, splitting, preprocessing, and supervised models.
- `08`–`10`: N-BaIoT preparation, transformation, and clustering.
- `11`–`12`: evaluation experiments.
- `app/`: Shiny application.
- `docs/`: project documentation.
- `models/`: fitted models and associated preprocessing artifacts.
- `results/`: generated tables and figures.

## Getting Started

### Requirements

- R
- The following R packages:

```r
install.packages(c(
  "tidyverse",
  "caret",
  "class",
  "rpart",
  "rpart.plot",
  "cluster",
  "clusterSim",
  "dbscan",
  "FSelectorRcpp",
  "corrplot",
  "gridExtra",
  "shiny",
  "bslib"
))
```

### 1. Download the datasets

The datasets are not included in the repository because of their size.

- Download [UNSW-NB15](https://research.unsw.edu.au/projects/unsw-nb15-dataset) and place the training and testing CSV files in `data/unsw/`, named `unsw_train.csv` and `unsw_test.csv`.
- Download [N-BaIoT](https://archive.ics.uci.edu/dataset/442/detection+of+iot+botnet+attacks+n+baiot) and place the 11 CSV files for device 1 (Danmini Doorbell) in `data/nbaiot/`.

Use the file names and directory structure expected by the scripts.

### 2. Run the pipeline

From the project root directory, run the numbered scripts in order, from `01` through `12`, using an R environment with the required packages and datasets available.

### 3. Launch the application

```r
shiny::runApp("app")
```

## Limitations

- Experiments were conducted on public datasets; performance on live network traffic has not been evaluated.
- Clustering results depend on preprocessing, hyperparameters, and the evaluation procedure.
- Generalization to unseen devices and attack scenarios remains to be investigated.

## Team and Acknowledgements

**Team members**

- Khiter Sara Nadjet
- Fadla Rekia
- Adjeneg Nour Elhouda

**Academic supervisor:** Dr. H. Naoum

This project was developed collaboratively as part of the Machine Learning and Data Mining course at ESI-SBA.

## References

1. Moustafa, N., & Slay, J. (2015). *UNSW-NB15: A comprehensive data set for network intrusion detection systems.* Military Communications and Information Systems Conference (MilCIS).
2. Meidan, Y., et al. (2018). *N-BaIoT: Network-based detection of IoT botnet attacks using deep autoencoders.* IEEE Pervasive Computing, 17(3).
3. [UNSW-NB15 dataset](https://research.unsw.edu.au/projects/unsw-nb15-dataset).
4. [N-BaIoT dataset — UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/442/detection+of+iot+botnet+attacks+n+baiot).
