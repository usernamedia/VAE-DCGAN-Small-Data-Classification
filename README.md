# VAE-DCGAN-Small-Data-Classification

## Research project comparing VAE and DGAN augmentation for small-sample image classification

The aim of this project is to investigates whether synthetic image augmentation using Variational Autoencoders (VAE) and Deep Convolutional Generative Adversarial Networks (DCGAN) can improve image classification performance when only 10% of labelled training data is available.

## Research Question

Does adding VAE-generated or DCGAN-generated synthetic images improve CNN classification accurancy on a small training dataset?

## Dataset 

Fashion-MNIST:
-60,000 training images.
-10.000 test images 
- 10 clothing categories 
- Image resolution: 28 x 28 pixels.
Training subset: 10% of the original training dataset.

## Experimental Methods 

1. Baseline CNN
2. CNN with VAE-generated images 
3. CNN with DCGAN-generated images 

## Evalution Metrics 

Classification accuracy 
Precision 
Recall
F1-score 
Confusion matrix 
Generated image quality 

Technologies 

Pthon 
PyTorch 
torchvision 
NumPy 
Matplotlib 
Scikit-learn 
Google Colab

Project Structure 

noteboooks/ - Research experiments 
src/ - Mode; implementation 
results/ - Generated plots and visualisation 
figures 
papers 
report 

Project Status 
Research setup and implementation in progress.

Author

Research Internship Project - Generatiove Models for Images.

