# Detecting AI-Generated Images Using Deep Learning Models and Human Evaluation

## Research Overview

This research investigates the effectiveness of deep learning models and human judgment in distinguishing real images from AI-generated images.

The study addresses challenges related to deepfake detection, misinformation, cybersecurity, digital fraud, and visual authenticity.

## Research Objectives

- Evaluate the generalization of existing deepfake detection architectures on a different dataset.
- Compare three neural network architectures under limited computational resources.
- Investigate human awareness, confidence, and accuracy in detecting AI-generated images.
- Identify limitations and propose recommendations for more reliable detection systems.

## Research Methodology

The study combines two quantitative research components:

### Experimental Research

- Dataset: 200K Real vs AI Visuals
- Balanced subset of 10,000 images
- Image resolution: 160 × 160 pixels
- Training, validation, and testing split: 70%, 20%, and 10%
- Image normalization and data augmentation
- Comparative deep learning model evaluation

### Human Perception Research

- Structured survey involving 31 participants
- Assessment of AI-generated image awareness
- Self-reported detection confidence
- Image-based classification questions
- Analysis of human detection limitations

## Models Evaluated

- Multilayer Perceptron (MLP)
- Patel Dense Convolutional Neural Network
- MobileNetV2 with pretrained features

## Experimental Results

| Model | Accuracy | Precision | Recall | F1-score |
|---|---:|---:|---:|---:|
| MobileNetV2 | 64.6% | 65.5% | 67.1% | 66.3% |
| Patel Dense CNN | 60.2% | 59.7% | 71.7% | 65.2% |
| MLP Baseline | 48.1% | 0% | 0% | 0% |

MobileNetV2 achieved the highest overall accuracy and F1-score, while the Patel Dense CNN achieved the highest reported recall.

## Human Evaluation Results

- 42% of participants reported being extremely confident in their detection ability.
- 52% reported neutral confidence.
- 61% correctly classified the first test image.
- 48% correctly classified the second test image.

The findings suggest that awareness and confidence do not necessarily translate into accurate detection.

## Key Research Findings

- Pretrained convolutional architectures demonstrated stronger overall performance under constrained conditions.
- Model architecture alone does not guarantee reliable detection.
- Both automated detection and human judgment demonstrated significant limitations.
- Larger and more diverse datasets are needed to improve model generalization.
- Human judgment should be complemented by verification tools and media literacy education.

## Tools and Technologies

- Python
- TensorFlow
- Keras
- NumPy
- Pandas
- JupyterLab
- Kaggle
- Deep Learning
- Transfer Learning
- Statistical Survey Analysis

## Research Limitations

- Limited computational resources
- Reduced training dataset size
- Restricted hyperparameter optimization
- Small survey sample
- Limited number of human image-classification questions
- Evaluation restricted to static images

The human and model evaluations were conducted using different test tasks and should not be interpreted as a directly comparable benchmark.

## Research Paper

[Read the Full Research Paper](./AI_Generated_Image_Detection_Research.pdf)

## Dataset

[200K Real vs AI Visuals - Kaggle](https://www.kaggle.com/datasets/muhammadbilal6305/200k-real-vs-ai-visuals-by-mbilal)

## Authors

- Masa Saddouq
- Ghosoun Al Hindi

Al Hussein Technical University (HTU), Jordan

## Project Status

Academic research project exploring deepfake detection, model generalization, human perception, and digital trust.

The reported findings are experimental and do not establish production-ready detection capabilities.
