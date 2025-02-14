# 🧠 Ethical AI and Future Trends Workshop

## 🚀 Introduction
Welcome to the Ethical AI & Future Trends Lab! 🎉 This hands-on guide will introduce you to bias analysis in datasets, ethical considerations in AI, and cutting-edge techniques like federated learning.

Let's dive in! 🚀

### By the end of this section, you will:

✅ Identify and analyze bias in datasets 🔍
   - Bias in AI occurs when models make unfair or skewed predictions due to imbalances in training data. Common types of bias include:
        - Selection Bias – Data isn’t representative of the target population.
        - Label Bias – Incorrect or subjective labeling of data.
        - Algorithmic Bias – The model favors certain groups due to training patterns.

✅ Visualize the effects of bias on model performance 📊
   1. Why Visualize Bias?
      - Helps interpret fairness issues in AI models.
      - Unveils how bias impacts prediction accuracy for different groups.
      - Supports decision-making for bias mitigation strategies.
   
   2. Visualization Techniques
      📌 Confusion Matrix by Demographics – Shows misclassification rates for different groups.
      📌 ROC Curves for Each Group – Highlights performance differences.
      📌 Distribution of Predictions – Compares model output across demographics.

✅ Implement federated learning on simulated data 🖥️
   
   1. What is Federated Learning?
      - Federated Learning (FL) is a decentralized ML approach where models are trained across multiple devices while keeping data private and localized.
      
      📌 Key Benefits:

      - Preserves data privacy 🔒
      - Reduces centralized storage costs 💰
      - Enables collaborative learning 🤝

   2. Federated Learning Process
      - Local devices train models on their data.
      - Each device sends model updates (not raw data) to a central server.
      - The server aggregates updates to improve the global model.
      - The process repeats until convergence.

## Why Learn This? 🤔
Artificial Intelligence plays a crucial role in decision-making across industries such as finance, healthcare, and recruitment. However, bias in AI models can lead to unfair outcomes, reinforcing discrimination and reducing model reliability. Federated Learning (FL) helps mitigate privacy concerns by decentralizing model training.

### By the end of this workshop, you will:
- ✅ **Identify and analyze bias in datasets** 🔍
- ✅ **Visualize the effects of bias on model performance** 📊
- ✅ **Implement federated learning on simulated data** 🖥️

## What You’ll Need 🛠️
- ✅ **Basic knowledge of Python** 🐍 (*Optional but helpful!*)  
- ✅ **A working Jupyter Notebook environment** 📒  
- ✅ **Familiarity with machine learning concepts** 🤖  
- ✅ **Understanding of bias and fairness in AI** ⚖️  
- ✅ **Experience with PyTorch or TensorFlow** 🔥  
- ✅ **Curiosity to explore ethical AI challenges!** 🌟  

## 📌 Table of Contents  

1. **Activity 1: Bias Analysis Using Fairness Metrics (PyTorch & TensorFlow)** 🔍  
   - **Step 1: Load and Preprocess MNIST Dataset** 🧑‍💻   
   - **Step 2: Define & Train a Model on Unbiased Data** 🧠  
   - **Step 3: Introduce Bias by Removing Digit '1'** ⚖️  
   - **Step 4: Compute Fairness Metrics** 📊  
   - **Step 5: Visualize Fairness Analysis** 📉  

2. **Activity 2: Visualization of Bias Effects on Model Performance** 📉  
   - **Step 1: Train a New Model on Biased Data** 🏋️‍♂️  
   - **Step 2: Evaluate the Biased Model** 🧐  
   - **Step 3: Plot Performance Drop Due to Bias** 🔻  

3. **Activity 3: Federated Learning** 🔄  
   - **Step 1: Define PyTorch Federated Learning Client** 🧑‍💻  
   - **Step 2: Configure and Start Federated Learning Server** 🌐  

 
# Activity 1: Bias Analysis Using Fairness Metrics (PyTorch & TensorFlow) 🔍

## Step 1: Load and Preprocess MNIST Dataset 🧑‍💻
### We start by loading and preprocessing the MNIST dataset using Torchvision.
  ```sh
   # Install required libraries
   pip install torch torchvision matplotlib scikit-learn

### In the Python code, we use torchvision.transforms to normalize the MNIST dataset. Then, we split the dataset into training and testing sets:
   ```sh
   import torch
   import torchvision.transforms as transforms
   import torchvision.datasets as datasets
   from torch.utils.data import DataLoader, random_split

   # Load and normalize MNIST dataset
   transform = transforms.Compose([transforms.ToTensor(), transforms.Normalize((0.5,), (0.5,))])
   mnist_dataset = datasets.MNIST(root="./data", train=True, transform=transform, download=True)

   # Split into training and testing sets
   train_size = int(0.8 * len(mnist_dataset))
   test_size = len(mnist_dataset) - train_size
   train_dataset, test_dataset = random_split(mnist_dataset, [train_size, test_size])

   train_loader = DataLoader(train_dataset, batch_size=32, shuffle=True)
   test_loader = DataLoader(test_dataset, batch_size=32, shuffle=False)


333 Here, we normalize the pixel values of the images to range between -1 and 1. The dataset is split into 80% training data and 20% test data.
