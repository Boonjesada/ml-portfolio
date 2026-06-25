# Machine Learning Portfolio

รวบรวม Jupyter notebooks ของโปรเจกต์ Machine Learning / Data Science
ที่ทำในระหว่างศึกษา / ฝึกฝน — ครอบคลุม image classification, tabular
classification, deep learning, และ exploratory data analysis

---

## 📂 Notebooks

### 🖼️ Image Classification

| Notebook | Description | Tech |
|---|---|---|
| [Dogs vs Cats](image-classification/dogs-vs-cats.ipynb) | จำแนกรูปหมาและแมว ด้วย CNN | TensorFlow/Keras |
| [Tom vs Jerry](image-classification/tom-vs-jerry.ipynb) | จำแนกตัวการ์ตูน Tom และ Jerry | TensorFlow/Keras |

### 📊 Tabular Classification

| Notebook | Description | Tech |
|---|---|---|
| [Wine Quality](tabular-classification/wine-quality.ipynb) | จำแนกคุณภาพไวน์จาก chemical properties | scikit-learn |
| [Mushroom Edibility](tabular-classification/mushroom-edibility.ipynb) | ทำนายว่าเห็ดกินได้หรือมีพิษ | scikit-learn |

### 🧠 Deep Learning

| Notebook | Description | Tech |
|---|---|---|
| [CNN Toxic Characters](deep-learning/cnn-toxic-characters.ipynb) | ตรวจจับ toxic characters ด้วย Convolutional Neural Network | PyTorch / TensorFlow |

### 🔍 Exploratory Data Analysis

| Notebook | Description | Tech |
|---|---|---|
| [Gym Dataset](exploratory-analysis/gym-dataset.ipynb) | สำรวจข้อมูล gym (visualization + statistics) | pandas, matplotlib, seaborn |
| [Gym Members](exploratory-analysis/gym-members.ipynb) | วิเคราะห์ behavior ของสมาชิก gym | pandas, matplotlib |

---

## 🛠️ Tech Stack

- **Languages:** Python 3.x
- **ML Frameworks:** scikit-learn, TensorFlow/Keras, PyTorch
- **Data Manipulation:** pandas, NumPy
- **Visualization:** matplotlib, seaborn
- **Environment:** Jupyter Notebook / JupyterLab

---

## 🚀 วิธีรัน

```bash
# Clone repository
git clone https://github.com/<Boonjesada>/ml-portfolio.git
cd ml-portfolio

# สร้าง virtual environment
python3 -m venv .venv
source .venv/bin/activate              # macOS/Linux
# หรือ .venv\Scripts\Activate.ps1      # Windows

# ติดตั้ง dependencies
pip install -r requirements.txt

# เปิด Jupyter
jupyter notebook
```

---

## 📝 หมายเหตุ

- โปรเจกต์เหล่านี้เป็น **learning experiments** ที่เน้นการฝึกใช้ทฤษฎี ML
  และเครื่องมือต่างๆ ไม่ใช่ production-grade applications
- Dataset บางตัวเป็น public dataset (Kaggle, UCI ML Repository) ที่นำมาทดลอง
- แต่ละ notebook สามารถรันได้อิสระ ไม่ต้องพึ่งพา notebook อื่น

---

## 📧 ติดต่อ

[บุญเจษฎา ขาวแดง] — [boonejesada08@gmail.com] — [GitHub: @Boonjesada]
