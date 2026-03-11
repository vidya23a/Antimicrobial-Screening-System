Antimicrobial Screening System - Comparison of Machine Learning and Deep Learning Approaches for MIC Prediction

Project Overview
The Antimicrobial Screening System is a machine learning–based framework developed to predict the Minimum Inhibitory Concentration (MIC) of antimicrobial compounds using molecular descriptors and fingerprint features. The system evaluates both classification and regression approaches using multiple algorithms to determine the most effective method for antimicrobial activity prediction. This project was developed as part of an Honors Project focused on computational antimicrobial screening.

Objectives
The main objectives of this project are:
  Predict antimicrobial activity using machine learning and deep learning models
  Compare classification vs regression approaches
  Evaluate the impact of autoencoder-based dimensionality reduction
  Identify the best performing model for MIC prediction
  
Dataset used
  1. ChEMBL dataset
    Provided antimicrobial compounds with experimentally measured MIC values.
    Used as the primary bioactivity source.
  2. PubChem antimicrobial dataset
    Added additional antimicrobial compounds and descriptors.
    Helped increase dataset diversity.
  3. CO-ADD
    A global initiative that screens compounds for antimicrobial activity.
    Contains MIC data for bacteria and fungi.
    Provides many compounds not available in traditional drug databases.

Example features of dataset generated include:
  Molecular Weight
  LogP
  Hydrogen Bond Donor
  Hydrogen Bond Acceptor
  Polar Surface Area
  Molecular fingerprints

Target variable:
  MIC (Minimum Inhibitory Concentration)

For regression models:
  logMIC = log10(MIC)
  
System Architecture
The pipeline of the antimicrobial screening system is shown below:

    Chemical Dataset
        ↓
   Feature Extraction
        ↓
   Feature Scaling
        ↓
   Autoencoder (optional)
        ↓
   Machine Learning / Deep Learning Models
        ↓
   Prediction
        ↓
   Evaluation Metrics
   
Models Implemented

The project evaluates eight different models.

Machine Learning Models - Classification Models
  XGBoost Classification (Without Autoencoder)
  XGBoost Classification (With Autoencoder)

Machine Learning Models - Regression Models
  XGBoost Regression (Without Autoencoder)
  XGBoost Regression (With Autoencoder)

Deep Learning Models - Classification Models
  Deep Learning Classification (Without Autoencoder)
  Deep Learning Classification (With Autoencoder)

Deep Learning Models - Regression Models
  Deep Learning Regression (Without Autoencoder)
  Deep Learning Regression (With Autoencoder)

Dimensionality Reduction
An Autoencoder Neural Network is used to compress high-dimensional molecular descriptors.

Autoencoder structure:

   Input Layer
    ↓
   Dense Layers
    ↓
   Latent Representation (Compressed Features)
    ↓
   Decoder

The latent representation is used as input for prediction models.

Evaluation Metrics - Classification Metrics
  Accuracy
  Precision
  Recall
  F1 Score
  Confusion Matrix
Classification groups compounds into five MIC classes.

Evaluation Metrics - Regression Metrics
  R² Score
  RMSE (Root Mean Square Error)
  MAE (Mean Absolute Error)
Regression models predict continuous MIC values.

To evaluate antimicrobial activity:

Active      : MIC ≤ 16 µg/mL
Inactive    : MIC > 16 µg/mL

This classification allows generation of a confusion matrix for regression predictions.


Technologies Used
  Programming Language: Python
  Libraries: Scikit-learn, TensorFlow / Keras, XGBoost, Pandas, NumPy, Matplotlib, Seaborn

Development Environment:
  Jupyter Notebook, Google Colab

Version Control:
  Git, GitHub

Key Findings
  The comparative analysis shows:
      Deep Learning models capture complex relationships in molecular descriptors.
      Autoencoders help reduce feature dimensionality and improve performance in some cases.
      Regression models provide detailed MIC predictions, while classification models provide categorical antimicrobial activity prediction.

Future Work
Possible improvements include:
  Graph Neural Networks for molecular representation
  Larger chemical datasets
  Integration with drug discovery pipelines
  Web-based antimicrobial screening interface
