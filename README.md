# Fake Account Detection System

This project is designed to classify social media accounts as either real or fake using machine learning techniques. Specifically, it employs Random Forest classification and data augmentation with Generative Adversarial Networks (GANs). By analyzing user-level features such as follower counts, profile biography length, and media activity, the model identifies patterns characteristic of fake accounts.

---

## Objective

As the presence of bots and fake accounts on social media continues to grow, developing automated tools to flag suspicious behavior is essential. This project addresses this challenge using a two-stage approach:
1. Training a robust Random Forest classifier on labeled real and fake account data.
2. Enhancing the dataset with GAN-generated synthetic samples to improve model generalization and performance.

---

## Project Workflow

### Step 1 – Data Import and Conversion
- Loaded JSON datasets: `realAccountData.json` and `fakeAccountData.json`.
- Converted data into a structured CSV format for efficient preprocessing.

### Step 2 – Merging the Datasets
- Combined the datasets into a single unified DataFrame.
- Added a binary label, `isFake`, to differentiate between real (0) and fake (1) accounts.

### Step 3 – Correlation Analysis
- Performed correlation analysis on numerical and binary features.
- Identified variables that most significantly influence the classification results.

### Step 4 – Data Visualization
- Utilized various visualization tools:
  - Heatmaps for correlation patterns.
  - Histograms and boxplots for feature distribution analysis.
  - Scatter plots for pairwise relationship mapping.

### Step 5 – Train/Test Split
- Split the dataset into training and testing subsets (80:20 ratio).
- Ensured balanced classes and randomized sampling for unbiased evaluation.

### Step 6 – Data Augmentation with GANs
- Developed and trained a GAN model to generate realistic synthetic account data.
- Augmented both classes to address potential data imbalance and enrich the training set.
- Merged synthetic data with the original dataset to create a more comprehensive training foundation.

### Step 7 – Random Forest Classification
- Implemented the Random Forest algorithm using scikit-learn.
- Trained the model on the augmented dataset and generated predictions on the test set.

### Step 8 – Model Evaluation
- Assessed performance using key metrics:
  - Confusion Matrix to identify false positives and negatives.
  - Classification Report including precision, recall, and F1-score.
  - Overall accuracy to gauge general effectiveness.

---

## Features Used

The dataset utilizes several key features for moderation:
- follower count
- following count
- biography length
- media count
- profile picture presence (binary)
- account privacy status (binary)
- numeric characters in username
- username length

---

## Conclusion

This implementation demonstrates that integrating traditional machine learning with synthetic data generation provides a powerful system for detecting fake accounts. The model provides high accuracy in classification and offers path for further enhancement using additional ensemble methods or deep learning architectures.

