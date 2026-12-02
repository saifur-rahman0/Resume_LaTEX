# Comprehensive Professional Profile & Project Memory
**Candidate:** Md. Saifur Rahman  
**Target Roles:** AI Engineer | Machine Learning Engineer | Computer Vision Engineer | Software Engineer (Python / Flutter / Backend)  
**Last Updated:** September 2026  

---

## 1. Contact & Online Profiles

- **Full Name:** Md. Saifur Rahman
- **Title:** Software Engineer | AI & Computer Vision Engineer
- **Location:** Dhaka, Bangladesh
- **Phone:** +880 1793-38550
- **Primary Email:** `rahmansaifur064@gmail.com`
- **Secondary Email:** `saifur.rahman.khokon1@gmail.com`
- **Portfolio:** [https://saifur-rahman0.github.io/Saifur-Protfolio/](https://saifur-rahman0.github.io/Saifur-Protfolio/)
- **GitHub:** [https://github.com/saifur-rahman0](https://github.com/saifur-rahman0) (27+ Repositories)
- **LinkedIn:** [https://linkedin.com/in/saifur-rahman-207617304](https://linkedin.com/in/saifur-rahman-207617304)
- **Codeforces:** [https://codeforces.com/profile/saifur_r](https://codeforces.com/profile/saifur_r) (Peak Rating: 1080)
- **Kaggle:** [https://kaggle.com/saifurrahman19](https://kaggle.com/saifurrahman19)
- **Hugging Face:** [https://huggingface.co/spaces/saifur2025/BdSLW](https://huggingface.co/spaces/saifur2025/BdSLW)

---

## 2. Professional Experience

### **Betopia Group (Scale Up Ads Agency)** — Dhaka, Bangladesh
**Role:** Junior AI Developer  
**Tenure:** July 2025 – March 2026 (6 months)  
**Tech Stack:** Python, FastAPI, Flask, PyTorch, Scikit-learn, REST APIs, Docker, Data Pipelines

**Key Achievements & Impact:**
- **ML-Driven Automation:** Architected and deployed scalable ML backend services and REST APIs in Python (FastAPI/Flask) to automate digital advertising and marketing workflows.
- **Data Pipelines & Feature Engineering:** Engineered high-throughput data pipelines for large-scale advertising datasets, executing automated data ingestion, cleaning, transformation, and custom feature extraction.
- **Model Scalability & Latency Optimization:** Benchmarked, containerized, and optimized inference latency and memory footprints of deep learning and predictive models for real-time production deployment.

---

## 3. Education

### **Shyamoli Engineering College (ShEC)** — Dhaka, Bangladesh  
*(Constituent of University of Dhaka)*  
**Degree:** Bachelor of Science in Computer Science and Engineering (B.Sc. in CSE)  
**Session / Duration:** 2020 – 2026 | **Graduated:** August 2026  
**Core Coursework:** Data Structures & Algorithms, Object-Oriented Programming, Operating Systems, Database Management Systems, Computer Networks, Software Engineering, Artificial Intelligence, Machine Learning, Computer Vision.  
**Undergraduate Thesis / Capstone Defense:**  
*BdSLW401: A Large-Scale Word-Level Bengali Sign Language Recognition System using RQE-SF Normalization, Temporal Transformers, and Explainable AI.*

---

## 4. Technical Skills Inventory

| Domain | Technologies & Competencies |
| :--- | :--- |
| **Programming Languages** | Python, C, C++, Java, Dart, JavaScript (ES6+), SQL, x86 Assembly |
| **AI & Deep Learning** | PyTorch, TensorFlow, Keras, Timm, Scikit-learn, OpenCV, MediaPipe, ONNX Runtime, Hugging Face |
| **AI Specializations** | Computer Vision (CNNs, ViT, EfficientNet, MobileNetV2), Sequence Modeling (Transformers, BiLSTM with Attention), Explainable AI (Grad-CAM), NLP (Tokenization, TF-IDF, Embeddings, Sentiment Analysis), Quantization (INT8, FP16) |
| **Mobile Development** | Flutter (Android & iOS), Dart, BLoC Pattern, Riverpod, Google ML Kit, On-Device ONNX Inference, Flutter TTS, Neumorphic UI, Material 3 |
| **Backend & APIs** | FastAPI, Flask, Node.js, Express, RESTful APIs, WebSockets, JSON, Microservices Architecture |
| **Databases & Cloud** | PostgreSQL, MySQL, SQLite, Supabase (Realtime, Edge Functions), Firebase (Auth, Firestore), Cloudflare R2 (S3 API) |
| **Software Engineering** | Object-Oriented Programming (OOP), Data Structures & Algorithms (DSA), System Design, Design Patterns, Database Normalization (3NF/BCNF), Role-Based Access Control (RBAC) |
| **DevOps & Tools** | Git, GitHub, Docker, Linux (Ubuntu/Debian), VS Code, IntelliJ IDEA, Jupyter Notebook, Postman, Vercel |

---

## 5. Flagship Projects (Tier 1)

### 1. **BdSLW401 — Large-Scale Word-Level Bengali Sign Language Recognition**
- **Repository:** `saifur-rahman0/Bangla-Sign-Language-Word-Recognition`
- **Tech Stack:** Python, PyTorch, MediaPipe Holistic, ONNX Runtime, Transformers, CNN-BiLSTM, Grad-CAM, FastAPI
- **Cloud Demo:** Hugging Face Spaces (`saifur2025/BdSLW`)
- **Key Details:**
  - Built an end-to-end framework recognizing **401 isolated Bengali Sign Language word classes** (`W001` to `W401`).
  - Extracted **129 keypoints (387 dimensions per frame)**: 54 facial landmarks, 42 hand joints (21 per hand), and 33 body pose joints using MediaPipe Holistic.
  - Invented **RQE-SF (Relative Quantization Encoding with Shoulder Fixing)** normalization, establishing invariance to subject distance, user height, and camera angles by fixing Pose 0 and normalizing via bi-acromial distance.
  - Trained dual architectures: **Temporal Self-Attention Transformer** achieving **99.64% Top-1 Accuracy** (0.36% Word Error Rate, ~12.4 ms CPU latency, 2.60M parameters) and **CNN-BiLSTM with Attention** achieving **98.85% Accuracy** (~8.1 ms latency).
  - Implemented **Explainable AI (Grad-CAM)** spatial heatmaps and temporal saliency curves to diagnose anatomical feature contributions.
  - Primary final-year thesis defense project at Shyamoli Engineering College (University of Dhaka).

### 2. **BdSL Mobile — Intelligent Sign Language Mobile App**
- **Repository:** `saifur-rahman0/Sign-Language-App`
- **Tech Stack:** Flutter, Dart, ONNX Runtime, Google ML Kit, Bangla TTS (`flutter_tts`), Neumorphism UI
- **Key Details:**
  - Designed a production-grade cross-platform mobile app providing real-time gesture recognition directly on edge smartphones.
  - Features **Hybrid Dual-Engine AI**: **100% Offline On-Device Inference** via ONNX Runtime (~35ms latency) and a Cloud REST API fallback via Hugging Face Spaces (~300ms latency).
  - Integrated **Bangla Text-to-Speech (TTS)** voice synthesis and a **Sentence Builder** to accumulate, reorder, and vocalize multi-word phrases.
  - Implemented real-time **Explainable AI anatomical breakdown**, dynamically calculating percentage contributions across Left Hand, Right Hand, Pose, and Facial cues.
  - Built a 3-step visual rhythm guided recording studio with auto-capping at 3.0s and background request safety cancellation tokens.

### 3. **Guava Fruit & Leaf Disease Detection AI Suite**
- **Repository:** `saifur-rahman0/Guava-Fruit-diseases-using-machine-learning`
- **Mobile Client:** `saifur-rahman0/Guava_Dieses_Recognition_app`
- **Tech Stack:** Python, PyTorch, TensorFlow, EfficientNet-B3/V2, MobileNetV2, Vision Transformer (ViT), Mixture of Experts (MoE), Grad-CAM, FastAPI, Flask, Streamlit, Docker, Flutter
- **Key Details:**
  - Dual classification pipeline identifying **9 pathological conditions**: 4 fruit classes (*Anthracnose, Healthy, Scab, Stylar End Rot*) and 5 leaf classes (*Anthracnose, Canker, Dot/Algal Leaf Spot, Healthy, Rust*).
  - Achieved **>96.8% accuracy on fruits** and **>97.5% accuracy on leaves** using fine-tuned `EfficientNet-B3` transfer learning.
  - Integrated Grad-CAM feature attribution heatmaps confirming model focus on actual pathological lesions rather than background foliage.
  - Delivered via an interactive Streamlit UI, a Dockerized FastAPI REST service, and a connected Flutter mobile app.

### 4. **ShEC CSE — Departmental Management & Community App**
- **Repository:** `saifur-rahman0/ShEC-CSE`
- **Tech Stack:** Flutter, Dart, Supabase Realtime, PostgreSQL, Firebase Auth, Cloudflare R2 (S3 API), BLoC
- **Key Details:**
  - Cross-platform academic & departmental management application built with BLoC state architecture (`AuthBloc`, `NoticeBloc`, `AccountingBloc`, `ChatBloc`).
  - Resilient storage architecture: Media upload to **Cloudflare R2** with automatic fallback to **Supabase Storage**, featuring on-the-fly WebP image compression.
  - Live Dhaka University Affiliated Colleges (DUCMC) semester result integration powered by a custom hosted scraper API (`saifur2025-ducmc-info-scrapper.hf.space`).
  - Implemented real-time peer-to-peer and group messaging over Supabase Realtime websockets, club accounting ledger, CGPA calculator, and role-based permissions (Student vs. Committee).

### 5. **ETC Apperial Ltd — Enterprise Management Web**
- **Repository:** `saifur-rahman0/ETC_Apperial_LTD_v2`
- **Live Deployment:** [https://etc-apperial-ltd-client.vercel.app/](https://etc-apperial-ltd-client.vercel.app/)
- **Tech Stack:** Node.js, Express, MySQL, JavaScript, HTML5/CSS3, Vercel
- **Key Details:**
  - Full-stack enterprise web application designed for apparel manufacturing workflow and order lifecycle tracking.
  - Client-server architecture with REST API endpoints, relational database schemas, and live production deployment on Vercel.

### 6. **University Management System**
- **Repository:** `saifur-rahman0/University-Management-System`
- **Tech Stack:** Java, Java Swing/AWT, MySQL, JDBC, iText PDF
- **Key Details:**
  - Multi-tier desktop platform featuring discrete portals for Admin, Faculty, and Students.
  - Architected a normalized relational database with referential integrity and RBAC.
  - Built student registration, attendance tracking, grade calculation, and automatic PDF marksheet generation.

---

## 6. Additional Projects (Tier 2 & Tier 3)

| Project Name | Domain & Language | Description & Key Tech |
| :--- | :--- | :--- |
| **Video Classification** | AI / Video (Python) | Action recognition benchmark on UCF101 dataset with spatial-temporal deep learning pipelines in PyTorch. |
| **IMDB Sentiment Analysis** | NLP (Python) | Sentiment classification comparing Logistic Regression, Naive Bayes, and LSTM networks with TF-IDF and word embeddings. |
| **Fashion Recommendation** | Multimodal AI (Python) | Multimodal recommendation system fusing Computer Vision feature embeddings with LLMs for apparel recommendations. |
| **Real-Time Face Recognition** | Computer Vision (Python) | Live webcam face detection, landmark alignment, and recognition using OpenCV Haar Cascades and CNN feature extractors. |
| **Bangla Handwritten Recognition** | OCR / ML (Python) | Supervised machine learning and CNN classification system for handwritten Bengali characters and alphabets. |
| **MNIST Digit Recognition** | Deep Learning (Python) | Deep neural network classifier evaluated on the standard MNIST benchmark with performance visualization. |
| **House Value Prediction** | Machine Learning (Python) | Supervised regression modeling with data cleaning, exploratory data analysis, and feature scaling using Scikit-learn. |
| **To-Do Flutter App** | Mobile (Dart) | Responsive task management app built with the BLoC pattern, SQLite offline persistence, and dynamic dark/light themes. |
| **BMI Calculator Flutter** | Mobile (Dart) | Metric and imperial BMI calculator with visual classification gauges and responsive UI components. |
| **Competitive Problem Solving** | Algorithms (C++) | Extensive repository of competitive programming problem solutions demonstrating advanced data structures and algorithms. |
| **Movie Ticket Booking** | Systems / DB (C++) | Transactional console booking system with seat availability management and MySQL database integration. |
| **Arduino Hardware Programs** | Embedded Systems (C++) | Embedded microcontroller programs, sensor interfacing, and hardware automation logic. |
| **H-Care Hospital System** | Desktop / DB (Java) | JavaFX healthcare management application managing doctors, patients, appointments, and billing with MySQL. |
| **College Management System** | Systems (C) | Structured C console application for student records and departmental data administration. |

---

## 7. Leadership, Competitions & Honors

- **President** — *ShEC Computer Programming Club (CPC)*  
  Directing algorithmic training programs, organizing collegiate competitive programming bootcamps and mock contests, and mentoring junior engineers.
- **Former Treasurer** — *ShEC Computer Programming Club (CPC)*  
  Managed club treasury, event budgets, sponsorships, and transparent financial reporting.
- **ICPC 2023 Regionalist** — *International Collegiate Programming Contest (ICPC)*  
  Competed in the prestigious ICPC regional competition, tackling complex algorithmic and mathematical challenges under strict time pressure.
- **Codeforces Contestant** — Handle: [`saifur_r`](https://codeforces.com/profile/saifur_r)  
  Active competitive programmer with a peak rating of **1080**.
- **Kaggle Contributor** — Profile: [`saifurrahman19`](https://kaggle.com/saifurrahman19)  
  Authored and explored open machine learning notebooks and agricultural/CV datasets.

---

## 8. Summary of Resume Upgrade Opportunities

1. **Header & Contact Info:**
   - Add portfolio link (`https://saifur-rahman0.github.io/Saifur-Protfolio/`), Kaggle handle, and keep clean formatting.
2. **Experience Section:**
   - Elevate **Betopia Group** (Jr. AI Developer) with high-impact quantifiable bullet points (FastAPI REST APIs, data pipelines, model inference optimization).
3. **Projects Section (High Priority):**
   - **BdSLW401** should be the flagship AI research project with exact metrics (**99.64% accuracy, 401 classes, RQE-SF normalization, Transformer & CNN-BiLSTM, Grad-CAM**).
   - **BdSL Mobile App** should showcase edge mobile AI (**Flutter, ONNX Runtime, offline inference, Bangla TTS, Neumorphic UI**).
   - **Guava Disease Detection AI** should feature the dual fruit & leaf pipeline (**9 classes, >97% accuracy, EfficientNet, ViT, Grad-CAM, Docker/FastAPI**).
   - **ShEC CSE** should represent enterprise cross-platform engineering (**BLoC, Supabase Realtime, Cloudflare R2, WebP compression, DU result scraper**).
   - Optional software/systems projects (**University Management System, ETC Apperial Ltd**).
4. **Skills Section:**
   - Modernize with PyTorch, ONNX Runtime, MediaPipe, Timm, Transformers, Grad-CAM, FastAPI, Docker, Supabase, Cloudflare R2, BLoC.
5. **Leadership & Activities:**
   - Highlight **President of ShEC CPC**, **ICPC 2023 Regionalist**, **Codeforces 1080**, and thesis defense.
