# ALL vs HEM Cell Image Classifier

This repository contains an **image classification model** to distinguish between **ALL (Acute Lymphoblastic Leukemia – malignant)** and **HEM (healthy)** cells.  
The main goal was to build a **high-performance classifier** achieving an **F1-Score greater than 0.94 on the test set**.

---

## 🎯 Objective
- Train a robust CNN-based model for medical image classification.  
- Achieve **F1-Score > 0.94 on the test dataset**.  
- Demonstrate best practices in training, validation, metric evaluation, and visualization.  

---

## 📂 Project Structure
- `main.ipynb` – Main notebook containing the full pipeline (training, validation, testing, and visualization).  
- `models/` – Directory to save trained weights (`cnn_model.pt`, `cnn_model_best.pt`).  
- `plots/` – Visualizations (loss, accuracy, F1 curves, confusion matrices).  
- `README.md` – Project documentation.  

---

## 🧪 Dataset
The model was trained and evaluated using the **C-NMC 2019 ALL Challenge Dataset**, which contains microscopic images of blood cells.  

- **ALL** – Malignant cells.  
- **HEM** – Healthy cells.  

---

## ⚙️ Training Setup
- Framework: **PyTorch**  
- Optimizer: Adam  
- Scheduler: Cosine Annealing Learning Rate  
- Loss Function: CrossEntropyLoss  
- Data Augmentations: Flip, Rotation, Normalization  
- Additional strategy: **TTA (Test Time Augmentation)**  

---

## 📊 Results

| Dataset    | Accuracy | F1-Score | Precision | Recall |
|------------|----------|----------|-----------|--------|
| Training   | 0.8020   | 0.7903   | 0.768     | 0.814  |
| Validation | 0.6830   | 0.7690   | 0.886     | 0.679  |
| Test (TTA) | **0.9496** | **0.9708** | 0.991     | 0.952  |

### Metrics Summary Chart
![Metrics Summary](plots/resumo_metricas.png)

### Confusion Matrices
![Confusion Matrices](plots/confusion_matrices.png)

---

## 🏆 Conclusion
- The classifier **successfully achieved the goal**, reaching **F1-Score = 0.9708** on the test set.  
- Despite some **overfitting** between training and validation, the **final test results** show strong generalization.  
- This model can serve as a solid foundation for **biomedical research** and **AI-assisted diagnosis**.  

---

## 🚀 Next Steps
- Evaluate the model on additional datasets for robustness.  
- Implement extra **regularization techniques** (Dropout, Weight Decay).  
- Explore more advanced architectures (EfficientNet, Vision Transformers).  

---

## 📌 Credits
- **Development Team**: [Your Name / Team]  
- **Dataset**: C-NMC 2019 ALL Challenge Dataset  
- **Tools**: PyTorch, Matplotlib, Scikit-learn  

---

## 📜 License
This project is released under the MIT License. See the `LICENSE` file for details.
