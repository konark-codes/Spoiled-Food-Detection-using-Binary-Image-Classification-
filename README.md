Fresh vs. Spoiled Fruits and Vegetables Classification

This project trains a binary image classification model that detects whether a fruit or vegetable is fresh or spoiled using deep learning (TensorFlow + Keras).

Features: 
1) Custom CNN architecture with 3 convolutional blocks
2) Batch Normalization and Dropout for regularization
3) Rescaling & Data Augmentation for improved generalization
4) EarlyStopping and ReduceLROnPlateau callbacks for optimized training
5) Training/validation accuracy & loss plots
6) Fully reproducible end-to-end pipeline

Model Architecture:
1) Conv → BatchNorm → ReLU → MaxPool → Dropout (×3)
2) Dense layers with BatchNorm + Dropout
3) Sigmoid output for binary classification

Tech Stack:
1) TensorFlow / Keras
2) ConvNet for image classification
3) Matplotlib + Pandas for visualization
4) Kaggle dataset integration

Training:
1) The model is trained for up to 500 epochs with:
2) EarlyStopping (patience=20)
3) Learning rate scheduling (ReduceLROnPlateau)
4) Validation performance monitoring

Results:
1) The final output includes:
2) Loss curves
3) Accuracy curves
4) Model.summary()
5) Best weights restored automatically
