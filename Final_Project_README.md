# License Plate Detection Using YOLO

## ITAI 1378 – Final Project: The Build (Proof of Concept)

**Team Name:** Bounding Box Crew  
**Project:** License Plate Detection Using YOLO  
**Tier:** Tier 1 – Core Computer Vision Project  
**Task:** Object Detection

## Team Members

- Sandhya Chamakuri
- Keichara Opara

---

## 1. Project Overview

This project implements a working computer vision system that automatically detects vehicle license plates in images using a trained YOLOv8n object detection model.

The system identifies the location of a license plate and displays a bounding box with a confidence score.

The project focuses on license plate detection rather than license plate text recognition or OCR.

---

## 2. Problem Statement

Manually identifying license plates in large numbers of vehicle images can be time-consuming.

Automated license plate detection can provide a foundation for applications such as parking management, traffic monitoring, and vehicle identification systems.

---

## 3. Implemented Solution

The trained YOLOv8n model processes vehicle images and predicts the location of license plates.

### System Workflow

Vehicle Image → Trained YOLOv8n Model → License Plate Detection → Bounding Box and Confidence Score

### Technologies Used

- Python
- Google Colab
- Ultralytics YOLO
- YOLOv8n
- OpenCV
- NVIDIA T4 GPU
- GitHub

---

## 4. Dataset Information

### Dataset Source

- Source: Kaggle
- Dataset Name: License Plate Dataset
- Dataset Identifier: ronakgohil/license-plate-dataset
- Download Method: KaggleHub
- Dataset Link: https://www.kaggle.com/datasets/ronakgohil/license-plate-dataset

The dataset contains vehicle images with existing license plate annotations in YOLO bounding-box format.

### Dataset Summary



| Dataset Property | Details |
|---|---|
| Total images | 1,695 |
| Training images | 1,526 |
| Validation images | 169 |
| Number of classes | 1 |
| Class name | license_plate |
| Annotation format | YOLO bounding boxes |

The dataset structure, image-label pairs, and sample annotations were inspected before model training.

Additional information is available in [Dataset Documentation](data/README.md).

---

## 5. Model Training

A pretrained YOLOv8n model was customized using the labeled license plate dataset.

### Training Configuration

| Parameter | Configuration |
|---|---|
| Model | YOLOv8n |
| Epochs | 20 |
| Image size | 640 × 640 |
| Batch size | 16 |
| GPU | NVIDIA T4 |

The trained model was saved for future inference and testing without repeating the training process.

---

## 6. How to Run the Project

1. Open the project notebook from the notebooks folder in Google Colab.
2. Install the required Python libraries.
3. Download the trained model from the models folder.
4. Upload the trained model and a vehicle image to Google Colab.
5. Load the trained YOLO model.
6. Run the prediction.
7. View the detected license plate bounding box and confidence score.

### Install Ultralytics in Google Colab

```python
!pip install ultralytics
```

### Example Inference Code

```python
from ultralytics import YOLO

model = YOLO("best (1).pt")

results = model.predict(
    source="test_image.jpg",
    save=True
)

results[0].show()
```

The trained model and test image must be available at the specified paths. Replace the example image filename with the actual uploaded image filename.

---

## 7. Model Evaluation

The trained YOLOv8n model was evaluated using 169 validation images containing 169 labeled license plate instances.

### Final Model Evaluation Results

| Metric | Value | Percentage |
|---|---|---|
| Precision | 0.9873 | 98.73% |
| Recall | 0.9882 | 98.82% |
| mAP50 | 0.9939 | 99.39% |
| mAP50-95 | 0.8674 | 86.74% |

### Processing Speed

- Preprocessing: 1.5 ms per image
- Inference: 5.5 ms per image
- Postprocessing: 2.2 ms per image
- GPU: NVIDIA Tesla T4

### Results Analysis

The evaluation results demonstrate strong license plate detection performance on the validation dataset.

The high precision and recall indicate that most predicted detections were correct and most labeled license plates were successfully detected.

The mAP50 score of 99.39% demonstrates strong detection performance, while the mAP50-95 score of 86.74% indicates room for improvement in precise bounding-box localization.

These results were obtained from Step 18 of the completed project notebook. Performance on completely unseen real-world datasets has not yet been established.### Blueprint Targets vs. Final Results

### Blueprint Targets vs. Final Results

| Metric | Blueprint Target | Final Result | Status |
|---|---|---|---|
| Precision | >= 90% | 98.73% | Achieved |
| Recall | >= 90% | 98.82% | Achieved |
| mAP50 | >= 90% | 99.39% | Achieved |
| mAP50-95 | Not specified | 86.74% | Measured |

The final trained YOLOv8n model exceeded all three numerical success targets established in the original Midterm Blueprint.

Precision exceeded the target by 8.73 percentage points, recall by 8.82 percentage points, and mAP50 by 9.39 percentage points.

Although all three numerical targets were achieved, missed detections remain possible under challenging conditions. Additional testing on unseen images is recommended.



## 8. Successful and Unsuccessful Detections

The model successfully detected license plates in multiple vehicle images.

### Successful Detection

![License Plate Detection](results/license_plate_detection_result.jpg)

### Multiple Detection Examples

![Multiple Results](results/license_plate_six_results.png)

### Success and Failure Cases

![Success and Failure Cases](results/license_plate_success_failure_cases.png)

The sample results include both successful detections and a missed detection.

Small license plates, difficult viewing angles, poor lighting, and low image quality are potential limitations that require further testing.

---

## 9. Challenges and Solutions

### Dataset Configuration

The dataset paths needed to be configured for Google Colab.

**Solution:** Created a compatible YAML configuration file.

### Google Colab Runtime

Runtime restarts could cause temporary files to be lost.

**Solution:** Saved important files and trained model weights in persistent storage.

### Detection Limitations

The model did not successfully detect every license plate in the reviewed examples.

Future improvements could include more diverse training images and additional testing under challenging conditions.

---

## 10. Progress from Blueprint to Final Build

The project progressed from an initial computer vision proposal to a working license plate detection prototype.

Completed technical milestones include:

- Dataset preparation and verification
- YOLO environment setup
- Pretrained model testing
- Custom model training
- Model evaluation
- Successful and unsuccessful detection analysis
- Saving trained model weights
- Organizing project files in GitHub

The project maintained its original Tier 1 scope by focusing on a single computer vision task using one object detection model.

---

## 11. Lessons Learned

This project provided practical experience with:

- Computer vision and object detection
- YOLO dataset preparation
- GPU-based model training
- Model evaluation metrics
- Testing and troubleshooting
- Understanding model limitations
- GitHub project documentation

The project also demonstrated the importance of evaluating both successful and unsuccessful predictions instead of relying only on numerical performance metrics.

---

## 12. Future Improvements

- Include more challenging license plate images.
- Improve detection under low-light conditions.
- Test the model on additional unseen images.
- Explore real-time video detection.
- Explore OCR for license plate text recognition as a future extension.

---

## 13. Project Files

- [Project Notebooks](notebooks/)
- [Trained Model](models/)
- [Dataset Documentation](data/)
- [Detection Results](results/)
- [AI Usage Log](docs/AI_usage_log.md)
- [Original Midterm Documentation](README.md)

---

## 14. AI Usage

ChatGPT was used as a learning and development support tool for understanding requirements, troubleshooting, interpreting results, and organizing documentation.

Detailed AI usage information is available in the [AI Usage Log](docs/AI_usage_log.md).

---

## 15. Demo Video and Presentation

- Working demo video: Pending recording and upload.
- Final presentation: Pending completion and upload.

---

## 16. Project Status

The technical implementation of the license plate detection proof of concept is complete.

The model training, evaluation, and working demo video
have been completed. The final presentation and submission
are pending.

## 17. Working Demo Video

https://drive.google.com/file/d/1NqIu98LjqKcnVqo9FNlVC7AfIGayO2lh/view?usp=drivesdk

## 18. GitHub Repository

https://github.com/sanhyachamakuri/License-Plate-Detection-YOLO

## 19. Final Presentation Video

https://drive.google.com/file/d/1EStEVoCRmcRIQgAfg_QAD2duITDut_b3/view?ts=6b12289b

---
