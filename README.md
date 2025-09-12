# Virtual F1 Wind Tunnel: An AI Surrogate for Aerodynamic Simulation

## 📌 Project Overview
This project addresses a significant challenge in engineering design: the **high computational cost of aerodynamic simulations**.  
Traditional Computational Fluid Dynamics (CFD) analysis of an F1 car's front wing can take **hours or even days** for a single design configuration, making it impractical for rapid prototyping and real-time optimization.

The **Virtual Wind Tunnel** demonstrates an **end-to-end AI surrogate model** using a U-Net CNN that can instantly predict **pressure and velocity airflow fields** around a 2D slice of a multi-element F1 front wing.  

The workflow—data generation, preprocessing, model training, evaluation, and deployment in an interactive dashboard—is encapsulated in a single self-contained **Python notebook**.

---

## 🚀 Key Features
- **Realistic F1 Wing Geometry**: Parametric generator for multi-element 2D wing profiles with adjustable camber, thickness, and angles.
- **Rapid Synthetic Data Generation**: Create plausible aerodynamic simulations in seconds, bypassing slow CFD solvers.
- **U-Net Surrogate Model**: TensorFlow/Keras implementation optimized for image-to-image flow field prediction.
- **End-to-End Pipeline**: One notebook covers data, model training, and deployment.
- **Interactive Wind Tunnel**: Real-time dashboard built with `ipywidgets` for instant aerodynamic predictions.

---

## 📂 Project Structure (Single Notebook)
The notebook is divided into **five logical parts**:

1. **Data Generation** – Functions to create realistic wing geometries & synthetic flow datasets (`.npz` format).  
2. **Data Preprocessing** – Convert wing profiles into binary masks, normalize flow fields, and split datasets.  
3. **Model Building & Training** – U-Net implementation, compilation, and training with checkpoint saving.  
4. **Model Evaluation** – Performance assessment on unseen test data with visualization.  
5. **Interactive Virtual Wind Tunnel** – Deploy trained model in a user-friendly widget.  

---

## ⚙️ How to Run

### Prerequisites
Python environment with **Jupyter Notebook** (Jupyter Lab or Google Colab recommended).  
Install dependencies:

```bash
pip install tensorflow numpy matplotlib scikit-learn shapely ipywidgets
