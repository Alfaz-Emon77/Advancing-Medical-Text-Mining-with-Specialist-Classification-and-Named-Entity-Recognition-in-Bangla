# 🩺 BanglaBioCorpus: An NLP-driven
**Framework for Medical Named Entity
Recognition and Specialist Recommendation**

## 📌 Project Overview  
**ArogyaNER** is a research-driven project that introduces a **Bangla Medical NLP framework** for healthcare text analysis. While English dominates biomedical NLP resources, Bangla, spoken by over 230 million people, remains underrepresented.  

This project aims to bridge that gap by developing two essential tasks for Bangla medical text processing:  

1. **Medical Specialist Classification** – Identifying the correct medical specialist for a given disease or symptom.  
2. **Named Entity Recognition (NER)** – Extracting key entities from Bangla medical text, such as diseases, drugs, doctors, and departments.  

By combining traditional machine learning and deep learning methods, ArogyaNER provides a benchmark framework that can be extended for future Bangla biomedical NLP research.  

---

## ⚙️ Key Features  
- **Datasets**:  
  - *Specialist Classification.xlsx* → A curated dataset mapping diseases and symptoms to their respective specialists.  
  - *Bangla Medical Named Entity Recognition.xlsx* → A gold-standard corpus for medical NER in Bangla.  

- **Techniques Used**:  
  - Feature extraction using **TF-IDF**.  
  - Classical ML models: **Logistic Regression** and **Naive Bayes** for specialist classification.  
  - Deep Learning with **LSTM + Embedding layers** for medical NER.  

- **Tasks Covered**:  
  - Disease → Specialist mapping.  
  - Automatic recognition of medical entities in Bangla text.  

---

## 🧪 Results  
The experiments show promising outcomes:  
- Logistic Regression achieved strong accuracy in predicting the correct specialist categories.  
- Naive Bayes provided a lightweight yet effective alternative.  
- For the NER task, the LSTM-based sequence model performed well in recognizing domain-specific Bangla medical entities.  

These results provide a baseline for future Bangla biomedical NLP research.  

---

## 🚀 Future Directions  
ArogyaNER is just the beginning. Future improvements may include:  
- Expanding the dataset with more annotated Bangla medical texts.  
- Adopting transformer-based models such as **mBERT, BanglaBERT, and BioBERT** to further improve accuracy.  
- Developing a deployable **Bangla medical assistant tool** that integrates classification and NER for real-world healthcare applications.  

---

## 👨‍💻 Author  
Developed by **Alfaz Emon (RS)**  
*Intermediate CSE Researcher in NLP & Medical AI*  

---
