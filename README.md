# Machine Learning Lifecycle

### AUTHORS
* Deren Ozen
* Nang Cherry Naw
* Viktória Dobišová

### PROBLEM STATEMENT

The goal of this project is to predict the quality category of white wine based on its physicochemical properties such as acidity, sugar content, pH, alcohol concentration and more.

### APPROACH

We have chosen to approach this as a classification problem rather than regression.

The original datasets provide wine quality scores as integers between 0 and 10 assigned by sensory experts.

This scale, however, overrepresents subtle differences in scoring such as score 6 and score 7, which may not be very meaningful. Therefore, we decided to transform the numeric scale into categories:

* 0-2 -> Very Low Quality
* 3-4 -> Low Quality
* 5-6 -> Medium Quality
* 7-8 -> High Quality
* 9-10 -> Very High Quality

### WHY CLASSIFICATION

Wine quality scores are subjective and with very subtle differences. Experts may rate similar wine quality differently by +/- 1 point.
Categories add meaningful distinction among the scoring.
Evaluation and interpretation are simpler and feel more natural. It is instinctually easier to work with categories such as low and high instead of a numbered scale.

### DATASET

The original Wine Quality dataset consists of two subsets: red wine and white wine, each with similar features but different sample sizes and distributions.

After exploring both datasets, we decided not to combine them, as the red wine subset is considerably smaller and could introduce class imbalance issues that would complicate preprocessing and reduce model performance.

We selected the white wine dataset, as its larger sample size provides:

* More stable training and better generalization
* A wider range of examples, making it more suitable for a classification task

### MISSING VALUES

As the wine datasets did not contain any missing values, they were introduced by us in the exploratory data analysis stage. Since the white wine dataset was chosen for the project, the missing values are exclusively introduced for this dataset before preprocessing.

**Note:** All the information about design choices regarding EDA, preprocessing, model selecton, training and evaluation can be found directly in the Jupyter Notebooks.
