# cyber-attack-detection-ml
Machine Learning project for detecting network intrusion attacks using deep learning and imbalance correction techniques.

Cyber Attack Detection Using Machine Learning

This project focuses on classifying different types of network intrusions using a machine learning approach.  
The dataset contains multiple CSV files, which are combined and cleaned before training the model.

Work included in this project:
- Loaded and merged several network intrusion datasets  
- Checked and removed duplicate rows  
- Encoded categorical columns  
- Scaled numerical features using StandardScaler  
- Handled class imbalance using SMOTETomek  
- Trained a simple Artificial Neural Network (ANN) model using Keras  
- Evaluated the model using accuracy score and classification report  

Model summary:
The ANN consists of a few Dense layers with ReLU activations.  
EarlyStopping was used to avoid overfitting.  
The final performance depends on the number of classes and distribution in the dataset.

Tools used:
Python, Pandas, NumPy, scikit-learn, imbalanced-learn, TensorFlow/Keras

File included:
cyber_new00.ipynb – contains all preprocessing, model training, and evaluation steps.
