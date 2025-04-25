# AI-vs-Human-Images-Detection

This project aims to build a machine learning model that can distinguish between AI-generated and human-generated images. The dataset used for this project is publicly available on Kaggle.

## Dataset Information

The dataset used in this project is the **"Detect AI vs Human Generated Images"** dataset. It contains both human-generated and AI-generated images across various categories.

### Dataset Link
You can access and download the dataset from the following Kaggle link:
[Detect AI vs Human Generated Images Dataset](https://www.kaggle.com/datasets/97c52dbae208af8189b94d549ab0f2dfd90c3f5b14700d8506ba358d1a2d5c6f?_gl=1*1bb090g*_ga*MjA2OTUzNjUzNS4xNzM4MTAwNzc4*_ga_T7QHS60L4Q*MTc0NTQyNDE4NS4xNy4xLjE3NDU0MjQxOTEuMC4wLjA)

## Model Analysis

### CNN
The model training/validation took a total training time of 1787 minutes 41 seconds.
### ViT
The model training/validation for Vit without Dropout took a total training time of 1158 min 53 sec. The model training/validation for Vit with Dropout took a total training time of 725 min 14 sec
### SVM
RandomizedSearch was used to hypertune the parameters of the SVM model. The hyperparameter tuning process required a total training time of 4461.6 minutes. Once the optimal parameters were identified, the final SVM model used for training and evaluation was trained in 468.21 minutes.

## Run models:
The testing dataset did not provide the ground truth label. To determine how well the three models performed, an evaluation was done by comparing the predictions of each model.
To run the model on the testing dataset, 
1) Make sure to download the folder test_data_v2 from the above Kaggle link.
2) Download pretrained SVM components at link: https://drive.google.com/drive/folders/10mvbi4XMnYl5iKk2dmS0fI21Q3EiVVm4?usp=drive_link
3) After downloading, place them in the `SVM/models/` directory
4) Open "test_models.ipynb".
5) Run all the cells to see the prediction from each model and how each model's prediction differs from the other.  
