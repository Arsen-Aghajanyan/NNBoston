# Boston Housing Price Prediction

## Project Description
This project builds a machine learning model to predict housing prices using the Boston Housing dataset. The model is implemented with a neural network using TensorFlow/Keras.

## Technologies Used
• Python
• NumPy
• Pandas
• Tensorflow/Keras
• Matplotlib
• Scikit-learn

## Dataset
We use the bulit-in boston_housing dataset from TensorFlow.

## Model

The model is built using the Sequential API with fully connected (Dense) layer:
```bash
model = Sequential([
    layers.Dense(64, activation='relu', input_shape=(13,)),

    layers.Dense(64, activation="relu"),

    layers.Dense(1)
])
```

## Model Compilation and training
```bash
model.compile(optimizer='adam', loss='mse', metrics=['mae'])

history = model.fit(
    X_train_scaled, y_train,
    epochs=100,
    batch_size=16,
    validation_split=0.2,
    verbose=0
)
```

## How to Run
1. Install dependencies:
```bash
pip install numpy pandas tensorflow matplotlib scikit-learn
```

2. Run the notebook:
```bash
jupyter notebook
```
