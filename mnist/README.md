# Handwritten Digit Recognition (MNIST)

A multi-class image classification project developed in **Google Colab** using TensorFlow/Keras and OpenCV to recognize handwritten digits (0–9), with support for predicting custom uploaded images[cite: 3].

**Google Colab Notebook:** [Open in Colab](https://colab.research.google.com/drive/1Dho3bY-YGxdcoo-QreSEbOi9xgqsSdaH)[cite: 3]

---

## 🛠️ Tech Stack
- **Python 3.x**
- **NumPy** — Array reshaping and prediction selection
- **Matplotlib** — Displaying custom digit predictions
- **TensorFlow / Keras** — Dataset loading and Sequential neural network
- **OpenCV (`cv2`)** — Loading, grayscale conversion, and resizing custom images[cite: 3]

---

## 🚀 How to Run in Google Colab
1. Click the **Open in Colab** link above (or upload `mnist_digit_recognition.py` / `.ipynb` to [Google Colab](https://colab.research.google.com/)).
2. Upload your handwritten digit image (e.g., `3.png`) via the **Files** sidebar in Colab so it is located at `/content/3.png`[cite: 3].
3. Click **Runtime → Run all** (or press `Shift + Enter` cell by cell).
4. All required libraries are pre-installed in Google Colab—no local setup is needed.

---

## 📋 Workflow
1. **Data Loading & Scaling:** Loads `keras.datasets.mnist` and normalizes pixel values from `0–255` to `0–1`.
2. **Model Architecture:**
   - `Input(shape=(28, 28))`
   - `Flatten()`
   - `Dense(128, activation='relu')`
   - `Dense(10, activation='softmax')`
3. **Training & Evaluation:** Compiled with `adam` optimizer and `sparse_categorical_crossentropy` loss; trained for `5` epochs and evaluated on the 10,000-image test set.
4. **Custom Image Prediction:** Reads `/content/3.png` with OpenCV, converts it to grayscale, resizes to `28×28`, normalizes pixel values, reshapes to `(1, 28, 28)`, and displays the predicted digit[cite: 3].

---

## 👤 Author
**Patel Yash Vineshkumar**  
BCA (Artificial Intelligence & Data Analysis) — Semester 6  
SDJ International College, Vesu (Affiliated with VNSGU), Surat, Gujarat