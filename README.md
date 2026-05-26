# DL-PROJECT

# YOLOv11 AI Image Search System

An advanced Deep Learning based Image Search and Object Detection System developed using YOLOv11, PyTorch, and Computer Vision techniques.

This project enables users to upload images, detect objects in real time, and perform intelligent image-based search operations using AI models.

---

# Project Overview

The main objective of this project is to build an intelligent image search platform capable of:

- Detecting objects accurately using YOLOv11
- Processing images in real time
- Performing similarity-based image retrieval
- Supporting GPU acceleration for faster inference
- Providing efficient and scalable AI search capabilities

The system combines Deep Learning, Object Detection, and Computer Vision technologies to improve image analysis and retrieval performance.

---

# Key Features

## AI-Powered Object Detection
- Detects multiple objects from images
- High accuracy using YOLOv11 architecture
- Real-time prediction support

## Intelligent Image Search
- Search visually similar images
- Fast image retrieval mechanism
- Feature extraction based matching

## GPU Acceleration
- CUDA-enabled GPU support
- Faster training and inference
- Optimized PyTorch execution

## User-Friendly Workflow
- Easy image upload
- Clean prediction results
- Simple execution process

## Scalable Architecture
- Modular code structure
- Easy to extend and customize
- Suitable for research and deployment

---

# Technologies Used

| Technology | Purpose |
|------------|----------|
| Python | Core programming language |
| PyTorch | Deep Learning framework |
| YOLOv11 | Object Detection model |
| OpenCV | Image processing |
| NumPy | Numerical computations |
| CUDA | GPU acceleration |
| VS Code | Development environment |
| Git & GitHub | Version control |

---

# Deep Learning Concepts Used

- Convolutional Neural Networks (CNN)
- Transfer Learning
- Feature Extraction
- Object Detection
- Bounding Box Prediction
- Similarity Matching
- GPU Parallel Computing

---

# System Requirements

## Hardware Requirements
- Intel i5/i7 Processor or higher
- Minimum 8GB RAM
- NVIDIA GPU recommended
- 10GB free storage

## Software Requirements
- Python 3.10+
- CUDA 12.x
- PyTorch
- Git
- VS Code

---

# Installation Guide

## Step 1: Clone Repository

```bash
git clone https://github.com/velupradeep/DL-PROJECT.git
```

## Step 2: Navigate to Project Folder

```bash
cd DL-PROJECT
```

## Step 3: Create Virtual Environment

```bash
conda create -n yolo_image_search_gpu python=3.10
```

## Step 4: Activate Environment

```bash
conda activate yolo_image_search_gpu
```

## Step 5: Install Dependencies

```bash
pip install -r requirements.txt
```

---

# PyTorch GPU Installation

```bash
conda install pytorch==2.5.1 torchvision==0.20.1 pytorch-cuda=12.4 -c pytorch -c nvidia
```

---

# Run the Project

```bash
python app.py
```

or

```bash
streamlit run app.py
```

---

# Project Workflow

1. User uploads image
2. Image preprocessing is performed
3. YOLOv11 detects objects
4. Features are extracted
5. Similar images are searched
6. Results are displayed to the user

---

# Advantages of the Project

- Fast and efficient object detection
- Accurate image retrieval
- GPU optimized performance
- Real-time processing
- Scalable AI architecture
- Easy deployment

---

# Applications

- Smart surveillance systems
- E-commerce image search
- Medical image analysis
- Autonomous vehicles
- Security monitoring
- Industrial automation
- AI research projects

---

# Future Enhancements

- Web deployment using Flask/Django
- Mobile application integration
- Video object tracking
- Cloud deployment
- Multi-model support
- Face recognition integration

---

# Folder Structure

```bash
DL-PROJECT/
│
├── datasets/
├── models/
├── outputs/
├── static/
├── templates/
├── app.py
├── requirements.txt
├── README.md
└── weights/
```

---

# Performance Optimization

- GPU acceleration enabled
- Efficient tensor processing
- Optimized image preprocessing
- Reduced inference latency

---

# Project Screenshots

## Home Interface

<img width="1918" height="1083" alt="image" src="https://github.com/user-attachments/assets/4b1b2c3a-d01d-4aa9-b736-ea32f2a2c092" />

---

## Detection Output

<img width="1918" height="1083" alt="image" src="https://github.com/user-attachments/assets/60fec853-bc47-439e-b514-4df79858ff88" />

---

## Search Result

<img width="1913" height="1083" alt="image" src="https://github.com/user-attachments/assets/c0b50cbd-d889-4353-8778-25626e39f371" />

---

# Learning Outcomes

Through this project, the following concepts were implemented and explored:

- Deep Learning model deployment
- YOLO object detection workflow
- GPU computing using CUDA
- Computer Vision pipelines
- AI model optimization
- GitHub project management

---

# Author

## Pradeep V

Deep Learning and Computer Vision Enthusiast

GitHub:
https://github.com/velupradeep

---

# License

This project is developed for educational and research purposes.
