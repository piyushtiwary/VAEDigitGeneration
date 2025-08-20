# Variational Autoencoder for Handwritten Digit Generation

This project implements a **Variational Autoencoder (VAE)** using TensorFlow/Keras to generate handwritten digits based on the **MNIST dataset**. The model learns a low-dimensional latent representation of digits and can generate new digit images by sampling from the latent space.

---

## 🚀 Features
- Encoder network to map input digits → latent space  
- Decoder network to reconstruct/generate digits from latent vectors  
- Variational Autoencoder (VAE) with reparameterization trick  
- Training and visualization of generated digits  
- Model saving & loading support (weights and full models)

---

## 📂 Project Structure
- `VAEDigitGeneration.ipynb` – Jupyter/Colab notebook with full implementation  
- `encoder` – maps MNIST digits to latent vectors  
- `decoder` – generates digits from latent vectors  
- `vae` – combined Variational Autoencoder model  

---
