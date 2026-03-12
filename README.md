# Deep Convolutional GAN (DCGAN) for Image Generation

This project implements a Deep Convolutional Generative Adversarial Network (DCGAN) for synthetic image generation using deep learning.

Generative Adversarial Networks consist of two neural networks:

1. Generator
2. Discriminator

These networks compete against each other during training to generate realistic images.

---

## Project Objectives

• Understand adversarial training  
• Build Generator and Discriminator networks  
• Train GAN models for image synthesis  
• Visualize generated images during training  
• Explore deep convolutional GAN architectures  

---

## Project Structure

dcgan-image-generation
│
├── docs
├── notebooks
├── src
├── data
│   LICENSE
├── README.md
├── requirements.txt
└── .gitignore




---

## Architecture Overview

Generator:
- Takes random noise vector
- Produces synthetic images

Discriminator:
- Classifies real vs generated images

Training Process:
1. Train discriminator on real images
2. Train discriminator on generated images
3. Train generator to fool discriminator

---

## Tech Stack

Python  
TensorFlow / Keras  
NumPy  
Matplotlib  
Streamlit  

---

## Installation

Clone the repository


---

## Applications

Image generation  
Data augmentation  
Art generation  
Deepfake research  
Synthetic data creation  

---

## Future Improvements

Conditional GAN  
StyleGAN implementation  
GAN evaluation metrics (FID score)  
Interactive GAN generation UI  

---

## Author

Karan Rathod
Machine Learning / AI Portfolio
