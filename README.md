# EEG Neural Classification: Meditation vs Mind-Wandering

This project builds a simple computational pipeline to simulate, process, and classify EEG signals. It explores how frequency-based features can distinguish between meditation and mind-wandering.

## Project Idea

Different mental states show different brainwave patterns:

* Theta (4–8 Hz): relaxation, meditation
* Alpha (8–12 Hz): calm state
* Beta (13–30 Hz): active thinking

## Pipeline

### Signal Simulation

* 400 samples (200 per class)
* Mind-wandering: ~20 Hz (Beta)
* Meditation: ~8 Hz (Alpha) + ~5 Hz (Theta)
* Added Gaussian noise

### Feature Extraction

* Used FFT
* Extracted:

  * Theta power
  * Alpha power
  * Beta power

### Models

* Logistic Regression (from scratch)
* Neural Network (PyTorch)

### Training

* Loss: Binary Cross Entropy
* Optimizer: Adam

## Results

Models classify meditation vs mind-wandering based on frequency features.

## Note

This uses simulated EEG data with noise. Real EEG is more complex and includes artifacts.

## Tech Stack

Python, NumPy, Matplotlib, PyTorch

## Author

Tishya K
