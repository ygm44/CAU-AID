
# KNN Iris Classifier

This project demonstrates a K-Nearest Neighbors (KNN) classifier for the Iris dataset. The application allows users to:
1. Tune the hyperparameter `k` (number of neighbors).
2. Evaluate the model's performance (accuracy and balanced accuracy).
3. Predict the iris species based on user-provided input.

## Features
- Hyperparameter tuning for KNN (`k` selection).
- Model training and evaluation.
- Console-based user input for custom predictions.
- Performance metrics: Accuracy and Balanced Accuracy.

## Requirements
Ensure you have the following installed:
- Python 3.x
- pandas
- scikit-learn

## Setup
1. Clone the repository:
   ```bash
   git clone https://github.com/yourusername/CAU-AID-Class.git
   ```
2. Navigate to the project directory:
   ```bash
   cd CAU-AID-Class
   ```
3. Install required libraries:
   ```bash
   pip install pandas scikit-learn
   ```
4. Ensure the `iris.csv` dataset is available in the project directory.


## Usage
1. Run the script:
   ```bash
   python knn_iris_classifier.py
   ```
2. Enter the number of neighbors (`k`) when prompted.
3. View the model's accuracy and balanced accuracy in the console.
4. Input `sepal.length` and `petal.length` in the format `value1,value2` to predict the iris species.

## Example
### Console Interaction:

## Note
### The dataset is read from the local iris.csv file.
###The classifier uses sepal.length and petal.length as features.
###Enter both measurements as numbers separated by a comma, for example 5.1,1.8.
###Choose a positive integer k no larger than the number of training samples.

##License
###This project is intended for educational use as part of the Artificial Intelligence Design course. See the MIT License for the referenced license terms; the repository must include an appropriate LICENSE file to formally declare that license.

##Author
###developed by 유경민
```


Enter the number of neighbors (k) for KNN: 3
Model Accuracy: 0.96
Balanced Accuracy: 0.95
Enter the sepal.length and petal.length for the iris in the format 'sepal_length,petal_length': 5.1,1.8
Predicted Label: Virginica
```


## License
This project is licensed under the [MIT License](LICENSE).

---
