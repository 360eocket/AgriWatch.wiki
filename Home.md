Welcome to the AgriWatch wiki!

---

### **Home**

#### **Introduction**
Welcome to the Sugar Beet Leaf Damage Regression Model for Smart Plant Monitoring project. This project aims to develop a computer vision and deep learning-based method for detecting sugar beet leaf damage rates using a convolutional neural network. The model is designed for integration into a smartphone application, providing an automated and efficient crop damage detection system that can benefit both farmers and agriculture insurers.

#### **Key Features**
- **Deep Learning Model:** Utilizes a convolutional neural network for accurate leaf damage detection.
- **Transfer Learning:** Pre-trained on plant-related images to enhance performance.
- **Smartphone Integration:** Designed for potential use in mobile applications.
- **Feature Visualization:** Visualizes learned features to understand how the model identifies damage patterns.
- **High Accuracy:** Achieves a Root Mean Squared Error (RMSE) of 1.71 on the test set.

---

### **Installation**

#### **Setup**
To get started, you'll need to set up your development environment. Follow these steps to install the necessary packages:

1. **Create a Conda Environment:**
   ```bash
   conda create --name crop_damage_detection python=3.8
   conda activate crop_damage_detection
   ```

2. **Install Dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

---

### **Usage**

#### **Running the Model**
To train and test the model, follow these steps:

1. **Pretrain the Model:**
   ```bash
   python pretrain_plant.py
   ```

2. **Train the Regression Model:**
   ```bash
   python train_regression.py
   ```

3. **Test the Model:**
   ```bash
   python test_linear.py
   ```

#### **Visualizing Features**
The learned features can be visualized using the following command:

```bash
python featurevisualizer.py
```

This will generate visualizations that show how the model identifies patterns in the damaged sugar beet leaves.

---

### **Model Details**

#### **Architecture**
The model uses a convolutional neural network (CNN) pre-trained on plant-related images. The transfer learning approach enhances the model's ability to generalize and improve performance on the leaf damage regression task.

#### **Performance Metrics**
- **RMSE:** The model achieves a Root Mean Squared Error (RMSE) of 1.71 on the held-out test set, indicating strong performance in predicting leaf damage rates.

---

### **Contributing**

#### **Contribution Guidelines**
We welcome contributions to improve this project. To contribute, please follow these steps:

1. Fork the repository.
2. Create a new branch for your feature or bug fix.
3. Commit your changes and push them to your branch.
4. Submit a pull request detailing your changes.

Please ensure that your code adheres to our coding standards and includes appropriate tests.

---



