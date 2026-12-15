# Traffic Sign Recognition for Autonomous Vehicles

## Project Overview

A machine learning project designed to classify traffic signs using Python, computer vision, and classical machine learning algorithms.

This project compares K-Nearest Neighbors (KNN), Random Forest, and Support Vector Machine (SVM) using the German Traffic Sign Recognition Benchmark (GTSRB).

The best-performing model, SVM, achieved 82.2% accuracy on the independent test dataset.

## Technologies Used

- Python
- Jupyter Notebook
- Scikit-learn
- NumPy
- Pandas
- Matplotlib
- Pillow
- Scikit-image

## Dataset

German Traffic Sign Recognition Benchmark (GTSRB):

- 43 traffic sign classes
- 39,209 original training images
- 10,456 selected training images
- 12,630 independent test images
- 1,307 training tracks

Dataset source:
https://zenodo.org/records/13741936

Official benchmark:
https://benchmark.ini.rub.de/

## Machine Learning Models

### K-Nearest Neighbors (KNN)

- 5 nearest neighbors
- Distance-weighted voting
- Euclidean distance

### Random Forest

- 100 decision trees
- Random seed of 42

### Support Vector Machine (SVM)

- Radial Basis Function (RBF) kernel
- C = 10
- Standardized input features

## Methodology

- Data cleaning and exploratory data analysis
- Image resizing to 32 x 32 pixels
- Histogram of Oriented Gradients (HOG) feature extraction
- RGB color feature extraction
- 372 extracted features per image
- Five-fold track-stratified cross-validation
- Independent test set evaluation
- Confusion matrix and ROC curve analysis

## Cross-Validation Results

| Model | Accuracy | Precision | Recall | F1 Score | ROC AUC |
| --- | --- | --- | --- | --- | --- |
| KNN | 65.6% | 66.2% | 57.7% | 59.7% | 88.1% |
| Random Forest | 76.5% | 79.9% | 67.9% | 70.6% | 98.4% |
| SVM | 80.3% | 81.9% | 72.5% | 74.7% | 98.1% |

## Independent Test Results

| Model | Accuracy | Precision | Recall | F1 Score | ROC AUC |
| --- | --- | --- | --- | --- | --- |
| KNN | 66.1% | 67.8% | 59.5% | 62.1% | 88.3% |
| Random Forest | 77.4% | 81.2% | 69.2% | 72.7% | 98.2% |
| **SVM** | **82.2%** | **83.5%** | **76.9%** | **79.2%** | **98.5%** |

Precision, recall, F1 score, and one-vs-rest ROC AUC are macro-averaged.

## Key Findings

- SVM achieved the highest independent test accuracy of 82.2%.
- SVM achieved a macro ROC AUC of 0.985.
- Random Forest demonstrated competitive classification performance.
- Similar-looking speed limit signs were a major source of classification errors.
- Track-level cross-validation helped prevent data leakage between related images.
- Model selection was based on cross-validation macro F1 rather than test accuracy.

## Repository Structure

- `FinalProject.ipynb` - Machine learning implementation
- `FinalReport.pdf` - Final research report and experimental results
- `results/` - Performance graphs and evaluation results
- `README.md` - Project documentation

## Installation and Usage

Clone the repository:

```bash
git clone https://github.com/mohammedizaan1216-blip/traffic-sign-recognition.git
cd traffic-sign-recognition
```

Install the required Python libraries:

```bash
pip install numpy pandas matplotlib pillow scikit-image scikit-learn python-pptx notebook
```

Download the GTSRB dataset using the dataset link provided above.

Extract the dataset into the `dataset/` directory with the required annotation files and corresponding images.

Open `FinalProject.ipynb` using Jupyter Notebook or JupyterLab.

Run the preprocessing, training, and evaluation cells to reproduce the experiment.

## Future Improvements

- Implement convolutional neural networks (CNNs).
- Perform hyperparameter optimization.
- Improve recognition of visually similar traffic signs.
- Evaluate performance under different lighting and weather conditions.
- Explore full-scene traffic sign detection.

## Limitations

This project is an academic machine learning experiment focused on classifying cropped traffic sign images. It is not a production-ready autonomous driving system.

## Contributors

- Mohammed Izaan
- Caleb Shelton

## Academic Information

- University: Middle Tennessee State University
- Course: CSCI 3350 - Machine Learning
- Instructor: Dr. Xin Yang
- Semester: Fall 2026
