# CAD/CAM Part Recognition Engine

## 1. Project Title

**CAD/CAM Part Recognition Engine**

A web-based intelligent system that automatically identifies and classifies CAD/CAM components from uploaded design files using machine learning and computer vision techniques. The application streamlines manufacturing workflows by enabling fast and accurate part recognition.

---

## 2. Problem Statement

In modern manufacturing industries, engineers and designers work with a large number of CAD/CAM models. Manually identifying, classifying, and managing these parts is time-consuming and prone to errors. Traditional methods require significant human effort and often lead to inconsistencies in part categorization.

The proposed **CAD/CAM Part Recognition Engine** aims to automate the recognition process by analyzing CAD/CAM part features and classifying them into predefined categories. This reduces manual workload, improves accuracy, and enhances productivity in design and manufacturing environments.

---

## 3. Project Objectives

### Primary Objectives

* Develop an intelligent system for automatic CAD/CAM part recognition.
* Reduce manual effort involved in part identification and classification.
* Improve accuracy and consistency in part categorization.
* Provide a user-friendly web interface for uploading and analyzing CAD models.
* Store and manage recognized part information efficiently.

### Secondary Objectives

* Enable faster retrieval of part information.
* Support scalable integration with manufacturing workflows.
* Generate structured data for future analytics and optimization.
* Improve overall productivity in CAD/CAM environments.

---

## 4. Model List

The following machine learning and deep learning models can be utilized for part recognition:

| Model                              | Purpose                                                |
| ---------------------------------- | ------------------------------------------------------ |
| Convolutional Neural Network (CNN) | Feature extraction and image-based part classification |
| ResNet-50                          | Deep feature learning for complex CAD components       |
| MobileNetV2                        | Lightweight and efficient recognition model            |
| Random Forest                      | Classification based on extracted geometric features   |
| Support Vector Machine (SVM)       | Accurate classification of CAD part categories         |
| K-Nearest Neighbors (KNN)          | Similarity-based part recognition                      |

### Selected Technology Stack

* **Frontend:** React.js
* **Backend:** FastAPI
* **Database:** MongoDB
* **Programming Language:** Python
* **Machine Learning Framework:** TensorFlow / PyTorch

---

## 5. Table List

### Table 1: Software Requirements

| Component            | Technology   |
| -------------------- | ------------ |
| Frontend             | React.js     |
| Backend              | FastAPI      |
| Database             | MongoDB      |
| Programming Language | Python       |
| Version Control      | Git & GitHub |

### Table 2: System Modules

| Module                     | Description                               |
| -------------------------- | ----------------------------------------- |
| User Authentication        | User login and access management          |
| File Upload Module         | Upload CAD/CAM files                      |
| Feature Extraction Module  | Extract geometric and visual features     |
| Part Recognition Module    | Predict and classify parts                |
| Database Management Module | Store part information and results        |
| Dashboard Module           | Display recognition results and analytics |

### Table 3: Database Collections

| Collection Name    | Description                    |
| ------------------ | ------------------------------ |
| users              | Stores user information        |
| uploaded_parts     | Stores uploaded CAD/CAM files  |
| extracted_features | Stores extracted feature data  |
| predictions        | Stores recognition results     |
| logs               | Stores system activity records |

### Table 4: API Endpoints

| Endpoint  | Method | Description                  |
| --------- | ------ | ---------------------------- |
| /register | POST   | Register a new user          |
| /login    | POST   | Authenticate user            |
| /upload   | POST   | Upload CAD/CAM file          |
| /predict  | POST   | Perform part recognition     |
| /results  | GET    | Retrieve recognition results |
| /history  | GET    | View prediction history      |

---

## Project Architecture

```text
React.js Frontend
        │
        ▼
     FastAPI
        │
        ▼
Machine Learning Model
        │
        ▼
     MongoDB
```

## Expected Outcome

The CAD/CAM Part Recognition Engine will provide an automated platform for recognizing and classifying CAD/CAM components with high accuracy. The system will reduce manual effort, improve efficiency, and support intelligent manufacturing processes.
