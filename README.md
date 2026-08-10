# Indian Bovine Breeds Classification 🐄

This project implements a **deep learning model** to classify different **Indian bovine breeds** using the [Kaggle Indian Bovine Breeds dataset](https://www.kaggle.com/datasets/lukex9442/indian-bovine-breeds). The notebook contains the complete pipeline — from dataset download to model training, evaluation, and saving.

---

## 📂 Dataset
- Source: [Kaggle – Indian Bovine Breeds](https://www.kaggle.com/datasets/lukex9442/indian-bovine-breeds)  
- The dataset contains images of multiple bovine breeds of India.  
- Images are preprocessed with:
  - Resize (224x224)  
  - Random horizontal flip  
  - Random rotation  
  - Random resized crop  
  - Normalization  

---

## ⚙️ Installation
Clone the repository and install the dependencies:

```bash
git clone https://github.com/your-username/indian-bovine-breeds-classification.git
cd indian-bovine-breeds-classification

pip install -r requirements.txt
```

**Requirements:**
- Python 3.8+  
- PyTorch  
- Torchvision  
- Matplotlib  
- Pandas, NumPy  
- tqdm  
- opendatasets  

---

## 🚀 Usage

1. Download the dataset:
   ```python
   import opendatasets as od
   od.download("https://www.kaggle.com/datasets/lukex9442/indian-bovine-breeds")
   ```

2. Train the model:
   ```bash
   jupyter notebook "Indian Bovine breeds Classification.ipynb"
   ```

3. Model checkpoints are saved using `torch.save()` and can be reloaded with:
   ```python
   model.load_state_dict(torch.load("MODEL_PATH"))
   ```

---

## 🧠 Model
- Implemented using **PyTorch**.  
- Uses pretrained CNN backbone (e.g., ResNet/AlexNet) with modifications for multi-class classification.  
- Optimizer: **Adam / SGD**  
- Loss: **CrossEntropyLoss**  

---

## 📊 Results
- Achieved good classification accuracy on validation set.  
- Metrics such as accuracy and loss curves are plotted in the notebook.  
- Misclassified examples are also visualized for analysis.  

---

## 🔮 Future Work
- Improve accuracy with data augmentation.  
- Experiment with different pretrained architectures (VGG, EfficientNet, ViT).  
- Deploy the model as a web app.  

---

## ✍️ Author

Created by **Sujay Roy**
