# Dogs vs Cats Image Classification

An end-to-end image classification application that identifies whether an uploaded image contains a cat or a dog. The project combines a deep learning model trained with TensorFlow/Keras, a serverless Node.js backend for inference using TensorFlow.js, and a React frontend for user interaction.

## Table of Contents

- [Overview](#overview)
- [Tech Stack](#tech-stack)
- [Model Architecture](#model-architecture)
- [Project Structure](#project-structure)
- [Prerequisites](#prerequisites)
- [Setup and Installation](#setup-and-installation)
  - [Running with Docker Compose](#running-with-docker-compose)
  - [Running Manually](#running-manually)
- [Usage](#usage)
- [Model Training](#model-training)
- [API Endpoints](#api-endpoints)
- [License](#license)

## Overview

This project demonstrates a complete machine learning workflow from model training to deployment:

1. **Training**: A Convolutional Neural Network (CNN) is trained on the [Dogs vs. Cats](https://www.kaggle.com/c/dogs-vs-cats/data) dataset using TensorFlow/Keras with data augmentation techniques to combat overfitting.
2. **Export**: The trained Keras model is converted to TensorFlow.js Layers format for use in a Node.js environment.
3. **Backend**: A Serverless Framework application serves the model, accepting image uploads and returning predictions via a REST API.
4. **Frontend**: A React application provides a simple UI for uploading images and displaying classification results.

## Tech Stack

### Machine Learning / Model Training
- **TensorFlow / Keras** (v2.15) -- model definition and training
- **TensorFlow.js Converter** -- exporting the model to TF.js format
- **NumPy, Matplotlib, SciPy** -- data manipulation and visualization

### Backend
- **Node.js 18**
- **TensorFlow.js** (`@tensorflow/tfjs` and `@tensorflow/tfjs-node` v4.17) -- model loading and inference
- **Serverless Framework** (v3.38) with **serverless-offline** -- local API development and AWS Lambda compatibility
- **Sharp** (v0.33) -- image resizing and preprocessing
- **lambda-multipart-parser** -- parsing multipart form data

### Frontend
- **React 18** (bootstrapped with Create React App)
- **Axios** -- HTTP requests to the backend API

### Infrastructure
- **Docker / Docker Compose** -- containerized development environment
- **AWS Lambda** (via Serverless Framework) -- production deployment target

## Model Architecture

The CNN is a Sequential model with the following layers:

| Layer | Details |
|-------|---------|
| Conv2D | 32 filters, 3x3 kernel, ReLU activation |
| MaxPooling2D | 2x2 pool size |
| Conv2D | 64 filters, 3x3 kernel, ReLU activation |
| MaxPooling2D | 2x2 pool size |
| Conv2D | 128 filters, 3x3 kernel, ReLU activation |
| MaxPooling2D | 2x2 pool size |
| Conv2D | 128 filters, 3x3 kernel, ReLU activation |
| MaxPooling2D | 2x2 pool size |
| Dropout | 50% dropout rate |
| Flatten | -- |
| Dense | 512 units, ReLU activation |
| Dense | 2 units (output: cat or dog) |

- **Input shape**: 150x150x3 (RGB images)
- **Optimizer**: Adam
- **Loss function**: Sparse Categorical Crossentropy (from logits)
- **Training**: 100 epochs with data augmentation (rotation, shift, shear, zoom, horizontal flip)

## Project Structure

```
dogs-vs-cats-with-data-augmentation/
├── docker-compose.yaml                 # Docker Compose config for backend & frontend
├── Dockerfile                          # Base Docker image (Ubuntu 20.04)
├── LICENSE                             # MIT License
├── backend/
│   ├── handler.js                      # Serverless handler (health check & predict endpoints)
│   ├── package.json                    # Backend dependencies
│   ├── serverless.yml                  # Serverless Framework configuration
│   ├── nn_model.png                    # Visualization of the model architecture
│   ├── [EXERCISE]dogs_vs_cats_with_data_augmentation.ipynb
│   │                                   # Jupyter notebook for training the model
│   └── catsAndDogsClassificationModel/ # Pre-trained TF.js model
│       ├── model.json                  # Model topology and weights manifest
│       ├── group1-shard1of4.bin        # Model weights (shard 1)
│       ├── group1-shard2of4.bin        # Model weights (shard 2)
│       ├── group1-shard3of4.bin        # Model weights (shard 3)
│       └── group1-shard4of4.bin        # Model weights (shard 4)
└── frontend/
    ├── package.json                    # Frontend dependencies
    ├── public/                         # Static assets (index.html, icons, manifest)
    └── src/
        ├── App.js                      # Main React component (image upload & classification)
        ├── App.css                     # Application styles
        ├── index.js                    # React entry point
        └── ...                         # Other CRA boilerplate files
```

## Prerequisites

- **Docker** and **Docker Compose** (recommended), or
- **Node.js 18+** and **npm** for running services manually

## Setup and Installation

### Running with Docker Compose

This is the simplest way to get both the backend and frontend running:

```bash
docker compose up
```

This will:
- Start the **backend** on port **3000** (API) and **3002**
- Start the **frontend** on port **4000**

### Running Manually

#### Backend

```bash
cd backend
npm install
npm run start
```

The backend starts using `serverless offline` and exposes the API at `http://localhost:3000`.

#### Frontend

```bash
cd frontend
npm install
npm run start
```

The frontend starts on `http://localhost:4000`.

## Usage

1. Open the frontend in your browser at `http://localhost:4000`.
2. Click the file upload button and select an image of a cat or a dog.
3. The image is sent to the backend API, which preprocesses it (resizes to 150x150, normalizes pixel values) and runs inference using the pre-trained TensorFlow.js model.
4. The classification result ("Cat" or "Dog") is displayed on the page.

## Model Training

The Jupyter notebook (`backend/[EXERCISE]dogs_vs_cats_with_data_augmentation.ipynb`) contains the full training pipeline:

1. **Data loading**: Downloads the filtered Dogs vs. Cats dataset from Google Storage.
2. **Data augmentation**: Applies random transformations (rotation, shifts, shear, zoom, flips) to training images using `ImageDataGenerator`.
3. **Model definition**: Builds the CNN architecture described above.
4. **Training**: Trains for 100 epochs with training and validation data generators.
5. **Evaluation**: Visualizes training/validation accuracy and loss curves.
6. **Export**: Converts the trained Keras model to TensorFlow.js format for deployment.

To retrain the model, open the notebook in Google Colab or a local Jupyter environment and run all cells. The exported model will be saved to the `catsAndDogsClassificationModel/` directory.

## API Endpoints

| Method | Path | Description |
|--------|------|-------------|
| GET | `/dev/health` | Health check -- returns server status |
| POST | `/dev/predict` | Accepts a multipart form with an image file and returns `{"message": "Cat"}` or `{"message": "Dog"}` |

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.
