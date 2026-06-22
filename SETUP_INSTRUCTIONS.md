# 📋 Streamlit App - Complete Project Guide

## Overview

This is a **modular, production-ready Streamlit application** for customer churn prediction using an ANN model. It fulfills all requirements from Mini Project 2:

✅ Explains ANN architecture in detail (layers, neurons, activation functions)  
✅ Compares ANN vs Random Forest (ML) performance  
✅ Provides interactive prediction interface  
✅ Clean, uncluttered UI design  
✅ Well-organized folder structure  

---

## 📁 Complete Directory Structure

```
streamlit_app/
│
├── app.py                              # 🎯 MAIN FILE - Run this!
│
├── pages/                              # 📄 Page modules
│   ├── __init__.py
│   ├── home.py                        # Welcome page
│   ├── data_analysis.py               # Dataset preprocessing explanation
│   ├── model_architecture.py          # ANN architecture details ⭐
│   ├── model_comparison.py            # ANN vs Random Forest ⭐
│   └── prediction.py                  # Interactive predictions ⭐
│
├── utils/                              # 🔧 Utility modules
│   ├── __init__.py
│   └── model_utils.py                 # Model loading & prediction logic
│
├── models/                             # 🧠 Trained models (YOUR FILES GO HERE)
│   ├── ann_model.h5                   # ← Copy from notebook
│   ├── final_pipeline.pkl             # ← Copy from notebook
│   ├── model_config.json              # ← Copy from notebook
│   └── model_config_template.json     # Template/reference
│
├── data/                               # 📊 Data files (optional)
│
├── assets/                             # 🎨 Images, styles (optional)
│
├── requirements.txt                    # Dependencies (pip install -r)
├── .gitignore                         # Git configuration
├── README.md                          # Full documentation
├── QUICKSTART.md                      # 5-minute setup guide
└── SETUP_INSTRUCTIONS.md              # Detailed setup

```

---

## 🎯 Getting Started (3 Steps)

### Step 1️⃣: Install Dependencies
```bash
cd streamlit_app
pip install -r requirements.txt
```

### Step 2️⃣: Add Your Model Files
Save these from your Jupyter notebook and put in `models/` folder:
```
1. ann_model.h5           (from: ann_model.save('ann_model.h5'))
2. final_pipeline.pkl     (from: joblib.dump(final_pipeline, ...))
3. model_config.json      (from: json.dump(model_config, ...))
```

### Step 3️⃣: Run the App
```bash
streamlit run app.py
```

✅ Done! Visit `http://localhost:8501`

---

## 📄 Page Details

### 🏠 **Home** (`pages/home.py`)
**Purpose:** Welcome, project overview, quick stats

**Shows:**
- Project focus and goals
- Model performance metrics
- Navigation guide
- Quick links to each section

**Key Info:**
- 98% accuracy
- 3 hidden layers
- Comparison with Random Forest

---

### 📈 **Data Analysis** (`pages/data_analysis.py`)
**Purpose:** Explain dataset and preprocessing

**Covers:**
- Dataset overview (304K records, 18 features)
- Missing value handling (mode imputation)
- Outlier removal (Z-score, 3-sigma)
- Feature encoding (ordinal, one-hot)
- Scaling strategy (StandardScaler)
- Target distribution (82% no churn, 18% churn)

**Why Important:**
- Shows data cleaning process
- Explains preprocessing pipeline
- Demonstrates handling of imbalanced classes

---

### 🧠 **Model Architecture** (`pages/model_architecture.py`)
**Purpose:** DETAILED explanation of ANN model ⭐⭐⭐

**Explains in Detail:**
1. **Network Structure:**
   - Input: 37 features
   - Hidden 1: 64 neurons, ReLU, Dropout 0.3
   - Hidden 2: 32 neurons, ReLU, Dropout 0.2
   - Hidden 3: 16 neurons, ReLU
   - Output: 1 neuron, Sigmoid

2. **Activation Functions:**
   - ReLU: Why it's used in hidden layers
   - Sigmoid: Why it's used in output layer

3. **Training Configuration:**
   - Optimizer: Adam (adaptive learning rate)
   - Loss: Binary Crossentropy
   - Callbacks: Early Stopping, LR Scheduler

4. **Performance Results:**
   - Train accuracy: 98.00%
   - Test accuracy: 97.98%
   - No overfitting (similar train/test performance)

5. **Design Decisions:**
   - Why 3 layers? Why these neuron counts?
   - Why dropout? Why these percentages?
   - Why class weights?

---

### ⚖️ **ANN vs ML Comparison** (`pages/model_comparison.py`)
**Purpose:** Compare ANN with Random Forest ⭐⭐⭐

**Comparison Covers:**

| Aspect | Content |
|--------|---------|
| **Metrics** | Accuracy, Precision, Recall, F1-Score |
| **Strengths** | What each model does well |
| **Weaknesses** | Limitations of each model |
| **Architecture** | How they work differently |
| **Use Cases** | When to use each model |

**Results Summary:**
- **Random Forest:** 100% accuracy (WINNER)
- **ANN:** 98% accuracy (still excellent)
- **Conclusion:** RF better for interpretability, ANN better for scalability

---

### 🔮 **Make Predictions** (`pages/prediction.py`)
**Purpose:** Interactive predictions ⭐⭐⭐

**Input Form Asks For:**
- Age, Contract, Subscription Type, Gender
- Monthly Charges, Total Charges, Tenure
- Internet Service, Online Security, Tech Support

**Output Provides:**
1. **Churn Probability:** Gauge chart (0-100%)
2. **Risk Level:** HIGH/MEDIUM/LOW with color coding
3. **Customer Profile:** Organized data summary
4. **Recommendations:** 3 actionable business insights
5. **Confidence Score:** 98% (based on model accuracy)

**Example:**
```
Input: 35-year-old, Monthly contract, Basic subscription
Output: 65% churn probability → MEDIUM RISK
Recommendation: "Monitor customer engagement and track usage patterns"
```

---

## 🛠️ How to Customize

### Add Your Real Model Files
Replace placeholder files in `models/`:
```bash
# From your Jupyter notebook, after training:
ann_model.save('streamlit_app/models/ann_model.h5')
joblib.dump(final_pipeline, 'streamlit_app/models/final_pipeline.pkl')

# And save config:
with open('streamlit_app/models/model_config.json', 'w') as f:
    json.dump(model_config, f, indent=4)
```

### Change Styling
Edit CSS in `app.py`:
```python
st.markdown("""
    <style>
    .main { padding-top: 2rem; }
    .metric-box { background-color: #f0f2f6; }
    </style>
""", unsafe_allow_html=True)
```

### Add New Pages
1. Create `pages/new_page.py`
2. Add function `def run():`
3. Import in `app.py` and add to sidebar

Example:
```python
# pages/new_page.py
def run():
    st.title("My New Page")
    st.write("Hello!")

# In app.py
elif page == "📊 New Page":
    from pages import new_page
    new_page.run()
```

---

## 📊 Project Checklist

Before running in production, ensure:

- [ ] Model files saved from notebook
- [ ] Files in `models/` folder (ann_model.h5, final_pipeline.pkl, model_config.json)
- [ ] All dependencies installed: `pip install -r requirements.txt`
- [ ] App runs: `streamlit run app.py`
- [ ] Home page loads ✓
- [ ] Data Analysis page shows (no errors) ✓
- [ ] Model Architecture page explains ANN in detail ✓
- [ ] ANN vs ML Comparison shows both models ✓
- [ ] Prediction page accepts input ✓
- [ ] Prediction page shows output ✓

---

## 🚀 Deployment Tips

### Local Development
```bash
streamlit run app.py
```

### Change Port
```bash
streamlit run app.py --server.port 8502
```

### Run in Background (Linux/Mac)
```bash
nohup streamlit run app.py > streamlit.log &
```

### Remote Server (Heroku, AWS, etc.)
1. Create `Procfile`: `web: streamlit run app.py`
2. Commit to Git
3. Deploy using platform's instructions

---

## 📚 File Descriptions

| File | Purpose |
|------|---------|
| `app.py` | Main entry point, navigation, layout |
| `pages/home.py` | Welcome & overview |
| `pages/data_analysis.py` | Dataset explanation |
| `pages/model_architecture.py` | ANN detailed explanation ⭐ |
| `pages/model_comparison.py` | ANN vs RF comparison ⭐ |
| `pages/prediction.py` | Interactive predictions ⭐ |
| `utils/model_utils.py` | Load model, preprocess, predict |
| `requirements.txt` | Python dependencies |
| `README.md` | Full documentation |
| `QUICKSTART.md` | 5-minute setup |

---

## 🔗 How Files Connect

```
app.py (Main)
  └── Imports pages/
      ├── home.py
      ├── data_analysis.py
      ├── model_architecture.py
      ├── model_comparison.py
      └── prediction.py
          └── Uses utils/model_utils.py
              └── Loads from models/
                  ├── ann_model.h5
                  ├── final_pipeline.pkl
                  └── model_config.json
```

---

## ✅ Meeting All Requirements

**Mini Project 2 Requirements:**

✅ **Focus on understanding ANN**
- Model Architecture page explains every layer, neuron, activation function

✅ **Explain architecture explicitly**
- Detailed breakdown with diagram
- Explains ReLU vs Sigmoid
- Explains Dropout, Early Stopping, LR Scheduler

✅ **Compare ANN vs ML (Mini Project 1)**
- Dedicated comparison page
- Metrics, strengths, weaknesses, use cases
- Analysis of which is better and why

✅ **Minimal, functional Streamlit**
- Clean interface (not cluttered)
- User input → Prediction button → Results
- No unnecessary complexity

---

## 💡 Pro Tips

1. **Quick Start?** → Run QUICKSTART.md
2. **Full Docs?** → Read README.md
3. **Can't find files?** → Check models/ folder
4. **Port busy?** → Use --server.port flag
5. **Want to debug?** → Add `st.write()` statements
6. **Deploying?** → Ensure models/ files included in Git

---

## 🎓 Learning Path

**If you're new to Streamlit:**
1. Start with Home page
2. Read Data Analysis page
3. Explore Model Architecture page
4. Check Comparison page
5. Try Prediction page

**If you know Streamlit:**
1. Check folder structure
2. Look at pages/ modules
3. Review utils/model_utils.py
4. Customize as needed

---

## 📞 Common Issues & Solutions

**Issue: "ann_model.h5 not found"**
→ Solution: Ensure file is in `models/` folder

**Issue: "ModuleNotFoundError"**
→ Solution: Run `pip install -r requirements.txt`

**Issue: "Port 8501 already in use"**
→ Solution: Run `streamlit run app.py --server.port 8502`

**Issue: "Prediction not working"**
→ Solution: Check utils/model_utils.py, ensure model loads correctly

---

## 🎯 Next Steps

1. ✅ Download the app folder
2. ✅ Save your model files to `models/`
3. ✅ Run `pip install -r requirements.txt`
4. ✅ Run `streamlit run app.py`
5. ✅ Explore all 5 pages
6. ✅ Test prediction feature
7. ✅ Customize if needed
8. ✅ Deploy or present!

---

**Happy coding! 🚀**

Created with ❤️ for Mini Project 2  
Yonda Eko Dirman
