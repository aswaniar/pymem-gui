# PyMem: GUI based Hardware-Software Co-design Tool for Memristor Neural Network Optimisation

## Prerequisites

- **Python** 3.10 or 3.11 (3.12+ may work; TensorFlow/Keras compatibility may vary)
- **pip** (usually included with Python)

## Installation

### 1. Open a terminal in the project folder

```bash
cd path/to/PyMem-main
```

### 2. (Optional) Create a virtual environment

```bash
python -m venv venv
```

- **Windows (PowerShell):** `.\venv\Scripts\Activate.ps1`
- **Windows (Command Prompt):** `venv\Scripts\activate.bat`
- **Linux / macOS:** `source venv/bin/activate`

### 3. Install dependencies

Install all required packages from `requirements.txt`:

```bash
python -m pip install -r requirements.txt
```

If `pip` is not recognized, use:

```bash
python -m pip install -r requirements.txt
```

This installs Streamlit, TensorFlow, Keras, NumPy, Pandas, Matplotlib, OpenCV, and scikit-learn.

### 4. Run the app

From the project folder:

```bash
python -m streamlit run app.py
```

If `streamlit` is on your PATH, you can use:

```bash
streamlit run app.py
```

The app will open in your browser (usually at `http://localhost:8501`).

---

## How to use the app (workflow)

1. **Choose subject / dataset**  
   Select the dataset or task on which the neural network will be built (see Step 1 below).

2. **Build the model**  
   Add layers, set parameters, and choose Software or Hardware (memristor) mode as needed.

3. **Compile and train**  
   Set optimizer, loss, epochs, and batch size, then click **Submit all** to train.  
   Training saves weights to `Model_Weights.weights.h5` in the project folder.

4. **View results**  
   After training, loss/accuracy curves and test metrics are shown. You can download weights as CSV.

5. **Restore weights (optional)**  
   Click **Restore trained weights** to load `Model_Weights.weights.h5` into the **current** model.  
   The model architecture must match the one used when the weights were saved; otherwise you will see an error.

6. **Evaluate**  
   Use **Evaluate** to recompute test metrics on the current model.

---

# Website User Manual

### Step 1

First, the user can make the decision regarding the desired subject on 
which the neural network will be constructed.

![Screenshot (91)](https://github.com/sreejacb/PyMem/assets/101924446/ef57eb35-2e58-4a4e-95ae-c5472268e04f)



