# 🌙 AI Low-Light Image Enhancement Using Zero-DCE

Enhance dark photographs and improve image visibility using Artificial Intelligence!

This project uses Zero-DCE (Zero-Reference Deep Curve Estimation), PyTorch, and OpenCV to build an AI-powered Low-Light Image Enhancement system that transforms dark photographs into brighter and more visible images.

Zero-DCE is a lightweight deep-learning approach that predicts pixel-wise adjustment curves and applies them iteratively to improve image brightness and tonal details.

The project uses a pretrained Zero-DCE model, so there is no need to train the network from scratch. You can run the entire implementation using Google Colab with either a CPU or GPU.

## 🎥 YouTube Tutorial

Watch the complete step-by-step implementation:

👉 [Watch the YouTube Tutorial](https://youtu.be/S-LFyCN7Wow)

## ✨ Features

- 🌙 Enhance dark and low-light photographs using AI.
- 🤖 Use a pretrained Zero-DCE deep-learning model.
- ⚡ Perform image enhancement using PyTorch.
- 🖼️ Visualize original and enhanced images side by side.
- 💻 Support CPU and GPU inference.
- 🚀 Run the project easily using Google Colab.

## 🖼️ Example Results

Here are three examples demonstrating how Zero-DCE enhances dark photographs using AI.

### Example 1

| Original Image | Enhanced Image |
|---|---|
| ![Original Image 1](input/01.jpg) | ![Enhanced Image 1](output/enhanced_image_01.jpg) |

### Example 2

| Original Image | Enhanced Image |
|---|---|
| ![Original Image 2](input/02.jpg) | ![Enhanced Image 2](output/enhanced_image_02.jpg)) |

### Example 3

| Original Image | Enhanced Image |
|---|---|
| ![Original Image 3](input/03.jpg) | ![Enhanced Image 3](output/enhanced_image_03.jpg)) |

### Example 4

| Original Image | Enhanced Image |
|---|---|
| ![Original Image 4](input/04.jpg) | ![Enhanced Image 4](output/enhanced_image_04.jpg)) |

## 🧠 How Does Zero-DCE Work?

Zero-DCE predicts pixel-wise curve parameters using a neural network. These adjustment curves are repeatedly applied to the input image to improve brightness and visibility while aiming to preserve local details and contrast.

The simplified adjustment equation is:

```text
LE(I; α) = I + α × I × (1 - I)
```

Where:

- `I` represents the current normalized pixel value.
- `α` represents the curve parameter predicted by the network.
- The adjustment is applied repeatedly to enhance the image.

Unlike traditional image enhancement techniques, Zero-DCE uses a neural network to estimate image-specific enhancement curves.

## 🛠️ Technologies Used

- Python
- Zero-DCE
- OpenCV
- NumPy
- Matplotlib
- Google Colab

## ⚠️ Important Note

Zero-DCE primarily focuses on low-light image enhancement, not noise removal. Increasing image brightness can also make existing image noise more visible.

An optional OpenCV denoising step can help reduce visible noise.

## 🎯 Learning Outcomes

By completing this project, you will learn:

- How Zero-DCE works for low-light image enhancement.
- How to load pretrained deep-learning models using PyTorch.
- How to preprocess images for neural network inference.
- How to convert images between NumPy arrays and PyTorch tensors.
- How to perform AI-based image enhancement.
- How to visualize image enhancement results using Matplotlib.

## ⭐ Support

If you find this project helpful, don't forget to give this repository a ⭐ star!

Subscribe to CV Orbit for more exciting Computer Vision, Deep Learning, and Artificial Intelligence projects.

Happy Learning! 🚀
