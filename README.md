# **Project Report: Real-Time Face, Eye & Smile Detection using OpenCV**

## **1. Introduction**

This project aims to develop a real-time computer vision system capable of detecting **faces**, **eyes**, and **smiles**, computing **FPS**, counting the number of detected faces, and enabling image saving using keyboard interaction. The system uses **OpenCV**, an open-source computer vision library widely used for real-time applications.

---

## **2. Objectives**

The main objectives of this project are:

- To implement real-time face detection using Haar Cascade classifiers.
- To detect eye and smile features within the face region.
- To calculate and display FPS (Frame Per Second).
- To count and display the number of faces present in a frame.
- To allow saving cropped face images through keyboard interaction.
- To safely close the application through exit commands.

---

## **3. Methodology**

### **3.1 Tools and Technologies**
- **Python**  
- **OpenCV**  
- **Haar Cascade XML models**

### **3.2 Workflow**

1. Load Haar Cascade models  
2. Start webcam capture  
3. Convert video frames to grayscale  
4. Apply detection models for:
   - Face  
   - Eye  
   - Smile  
5. Draw bounding boxes  
6. Calculate FPS  
7. Save face images using keypress ‘s’  
8. Exit using ‘a’

### **3.3 Haar Cascade Classifiers**
Haar Cascade is a machine-learning-based approach used for object detection. OpenCV provides pre-trained XML models for:
- Face detection  
- Eye detection  
- Smile detection  

---
## **4. Results**

The system successfully detects:
- Single and multiple faces  
- Eyes inside face region  
- Smile detection  
- Displays face count  
- Saves face images in real-time  
- Maintains smooth FPS during detection  

User can interact using:
- **Press 's'** → Save face  
- **Press 'a'** → Exit the application  

---
## **5. Applications**

- Real-time surveillance  
- Attendance systems  
- Emotion detection  
- Dataset creation for machine learning  
- Human–computer interaction projects  

---

## **6. Conclusion**

The project demonstrates the practical use of computer vision for real-time facial feature detection. It integrates detection modules, FPS calculation, image capturing, and user interaction, making it a strong foundational project for beginners in AI/ML, OpenCV, and real-time image processing.

---

## **7. Future Scope**

- Implement deep-learning-based detectors (DNN/Yolo)  
- Add face recognition  
- Improve smile/emotion accuracy  
- Add eye-blink detection  
- Build a GUI interface  

---

## **8. References**

- OpenCV Documentation  
- Haar Cascade Classifier Papers  
- Python Official Documentation  

---
