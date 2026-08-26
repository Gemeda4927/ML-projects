MACHINE LEARNING – KEY CONCEPTS

1. WHAT IS MACHINE LEARNING?

Machine Learning (ML) is a branch of Artificial Intelligence (AI) where computers learn patterns from data and use those patterns to make predictions or decisions without being explicitly programmed for every situation.

Basic idea:

Data → Learning Algorithm → Model → Prediction


2. DATASET

A dataset is a collection of data used to train or evaluate a machine learning model.

Example:

Size    Bedrooms    Price
80      2           3M
120     3           5M
150     4           7M


3. FEATURES

Features are the input variables used by a machine learning model.

Example:

Size, Bedrooms, Location → Features

Mathematically:

X = [x1, x2, x3, ..., xn]

where X represents the input features.


4. LABEL / TARGET

The label (or target) is the value that the model is trying to predict.

Example:

Features → Price

Size + Bedrooms + Location → Price

Here:
X = Features
Y = Target


5. TYPES OF MACHINE LEARNING

There are three major types:

A. SUPERVISED LEARNING

In supervised learning, the model learns from data that contains both inputs and correct answers.

Input + Correct Output → Model

Example:

Input: 120 m², 3 bedrooms
Output: 5 million birr

Common supervised learning algorithms:

- Linear Regression
- Logistic Regression
- Decision Trees
- Random Forest
- Support Vector Machines
- Neural Networks

Two major supervised learning tasks:

1. Regression
2. Classification


B. UNSUPERVISED LEARNING

In unsupervised learning, the model receives data without labeled answers.

Input Data → Model → Discover Patterns

Example:

A model receives customer information and automatically groups similar customers.

Common techniques:

- K-Means Clustering
- Hierarchical Clustering
- PCA
- Anomaly Detection


C. REINFORCEMENT LEARNING

In reinforcement learning, an agent learns by interacting with an environment.

Agent → Action → Environment → Reward/Penalty → Agent

The goal is to learn actions that maximize the total reward.

Examples:

- Chess AI
- Game-playing AI
- Robot navigation
- Autonomous systems


6. MODEL

A model is a mathematical representation that learns the relationship between inputs and outputs.

For example, in linear regression:

y = wx + b

where:

y = prediction
x = input
w = weight
b = bias

The model learns the values of w and b from the training data.


7. TRAINING

Training is the process of teaching a machine learning model using data.

Basic process:

Training Data
      ↓
Learning Algorithm
      ↓
Model
      ↓
Prediction
      ↓
Calculate Error
      ↓
Update Parameters
      ↓
Repeat


8. LOSS FUNCTION

A loss function measures how different the model's prediction is from the correct answer.

Example:

Actual value = 10
Predicted value = 8

The prediction has an error.

For Mean Squared Error (MSE):

MSE = (1/n) Σ(y - ŷ)²

where:

y = actual value
ŷ = predicted value
n = number of examples

The goal of training is generally:

MINIMIZE LOSS


9. GRADIENT DESCENT

Gradient Descent is an optimization algorithm used to minimize the loss function.

It repeatedly changes the model's parameters in the direction that reduces the loss.

Formula:

w = w - α(∂L/∂w)

where:

w = parameter
α = learning rate
L = loss function

Simple idea:

Calculate Loss
      ↓
Find Direction of Error
      ↓
Change Parameters
      ↓
Calculate Loss Again
      ↓
Repeat


10. LEARNING RATE

The learning rate controls how large the parameter updates are during gradient descent.

Large learning rate:
- Faster learning
- May overshoot the minimum

Small learning rate:
- More precise steps
- Learning may be very slow

Therefore, a suitable learning rate is important.


11. TRAINING DATA AND TEST DATA

A dataset is usually divided into different parts.

Example:

Dataset
   |
   |---- Training Data (80%)
   |
   |---- Test Data (20%)

Training data:
Used to teach the model.

Test data:
Used to evaluate the model on data it has not seen before.


12. OVERFITTING

Overfitting occurs when a model learns the training data too specifically, including noise.

Example:

Training Accuracy = 99%
Test Accuracy = 65%

The model performs very well on training data but poorly on new data.

Main idea:

The model memorized instead of generalizing.


13. UNDERFITTING

Underfitting occurs when a model is too simple to learn the important patterns in the data.

Example:

Training Accuracy = 60%
Test Accuracy = 58%

The model performs poorly on both training and test data.


14. GENERALIZATION

Generalization is the ability of a machine learning model to perform well on new, unseen data.

A good ML model should:

Learn patterns from training data
        ↓
Understand the underlying relationship
        ↓
Perform well on new data


15. PARAMETERS

Parameters are values learned automatically by the model during training.

For:

y = wx + b

w and b are parameters.

The model learns them from the data.


16. HYPERPARAMETERS

Hyperparameters are settings chosen by the developer before or during training.

Examples:

- Learning rate
- Number of epochs
- Batch size
- Number of trees
- Number of neural network layers


17. EPOCH

An epoch means that the model has processed the entire training dataset once.

Example:

Dataset
   ↓
Epoch 1
   ↓
Epoch 2
   ↓
Epoch 3
   ↓
...

More epochs do not always mean a better model because too many epochs can cause overfitting.


18. REGRESSION

Regression is a machine learning task where the model predicts a continuous numerical value.

Examples:

House price → 5,000,000 birr
Temperature → 27.5°C
Salary → 50,000 birr

Example:

Input → House Size
Output → House Price


19. CLASSIFICATION

Classification is a machine learning task where the model predicts a category or class.

Examples:

Email → Spam / Not Spam

Image → Cat / Dog

Student → Pass / Fail

Classification output is usually a discrete category.


20. CLASSIFICATION VS REGRESSION

REGRESSION:
Predicts a number.

Example:

House → 5,000,000 birr

CLASSIFICATION:
Predicts a category.

Example:

Email → Spam


21. INFERENCE

Inference is the process of using a trained model to make predictions on new data.

Training:

Data → Model learns

Inference:

New Data → Trained Model → Prediction


22. MACHINE LEARNING WORKFLOW

A typical ML project follows these steps:

1. Collect Data
2. Clean Data
3. Prepare Data
4. Select Features
5. Split Data
6. Choose a Model
7. Train the Model
8. Calculate Loss
9. Optimize the Model
10. Evaluate the Model
11. Test on New Data
12. Deploy the Model


23. THE BIG PICTURE

                    MACHINE LEARNING
                           |
          +----------------+----------------+
          |                |                |
          ↓                ↓                ↓
    Supervised      Unsupervised     Reinforcement
          |                |                |
     +----+----+           |             Rewards
     |         |            |
     ↓         ↓            ↓
 Regression Classification Clustering
     |         |
     ↓         ↓
 Numerical   Categories
 Prediction  Prediction


24. IMPORTANT FORMULAS

Linear Regression:

ŷ = wx + b

Mean Squared Error:

MSE = (1/n) Σ(y - ŷ)²

Gradient Descent:

w = w - α(∂L/∂w)


25. MOST IMPORTANT CONCEPTS TO LEARN FIRST

Learn these in this order:

1. Dataset
2. Features
3. Labels / Targets
4. Supervised Learning
5. Unsupervised Learning
6. Regression
7. Classification
8. Model
9. Training
10. Loss Function
11. Gradient Descent
12. Learning Rate
13. Parameters
14. Hyperparameters
15. Epochs
16. Training vs Testing
17. Overfitting
18. Underfitting
19. Generalization
20. Inference# ML-projects
