# Encoding and Decoding of Visual Neural Signals

This project is my undergraduate thesis on biologically inspired visual neural coding and reconstruction. The goal is to simulate how retinal neural networks encode external visual information into spike trains, and how downstream neural systems decode these spike signals to reconstruct visual perception.

The framework consists of three main parts:

---

# 1. Encoding Module

The encoding module simulates a one-layer spiking neuronal network using the Brian2 simulator.

## Neural Dynamics

We use the Leaky Integrate-and-Fire (LIF) model to describe single-neuron membrane dynamics. External visual stimuli are converted into spike-based neural representations through Poisson spike generation.

## Receptive Field Simulation

Before entering the neuronal network, input images pass through a linear receptive-field transformation implemented via matrix multiplication. This step mimics the receptive-field structure in biological visual systems.

## Spike Train Generation

The transformed signals are then processed by the Brian2 spiking neural network, producing spike trains over a specified time interval.

Pipeline:

Image → Receptive Field Transformation → Poisson Encoding → LIF Neural Network → Spike Trains

---

# 2. Decoding Module

The decoding module aims to simulate how the brain reconstructs visual information from neural spike signals.

The spike train vector is first processed by a two-layer fully connected neural network, which maps the spike representation into the same dimensional space as the flattened image.

The resulting representation is then passed into a U-Net architecture for image reconstruction.

Pipeline:

Spike Trains → Fully Connected Decoder → U-Net Reconstruction → Reconstructed Image

The overall decoding framework follows the methodology proposed in Liu et al.

---

# 3. Demo System

This part of the project was mainly completed by my senior collaborator, Ming Zhang.

Using a computer camera, the system can:

* Capture real-world images in real time
* Resize and preprocess the captured frame
* Generate corresponding spike train representations
* Reconstruct the image using the decoding framework

This provides an interactive demonstration of biologically inspired visual encoding and decoding.

---

# Research Goal

The primary goal of this project is to study how network balance and neural dynamics affect the quality of visual encoding and decoding. In particular, we investigate how excitation–inhibition balance influences spike representations and reconstruction performance in biologically inspired neural systems.

---

# Technologies

* Python
* Brian2
* PyTorch
* U-Net
* Spiking Neural Networks (SNN)
* Leaky Integrate-and-Fire (LIF) Models

---
Note: Due to ongoing project organization and cleanup, part of the codebase and additional experimental scripts will be uploaded in future updates.
