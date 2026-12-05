# 🎓 Student Performance Indicator

[![Python](https://img.shields.io/badge/Python-3.8%2B-blue?logo=python&logoColor=white)](https://www.python.org/)
[![Flask](https://img.shields.io/badge/Flask-Web%20App-black?logo=flask&logoColor=white)](https://flask.palletsprojects.com/)
[![scikit-learn](https://img.shields.io/badge/scikit--learn-ML-orange?logo=scikitlearn&logoColor=white)](https://scikit-learn.org/)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebooks-F37626?logo=jupyter&logoColor=white)](https://jupyter.org/)

An end-to-end machine learning project that explores student performance data, compares regression models, trains a prediction pipeline, and exposes it through a Flask web application.

> Enter demographic and academic inputs, and the app estimates a student's expected math score.

## ✨ Features

- **Exploratory Data Analysis** — visualize relationships across student demographics and exam scores
- **Model Experimentation** — train and compare multiple regression algorithms
- **Reusable ML Pipeline** — preprocessing, model loading, and prediction modules
- **Custom Exception & Logging** — clearer debugging and execution traceability
- **Flask Interface** — submit student details and receive predictions from a browser
- **Packaged Source Code** — project modules organized under `src/`

## 🧠 Machine Learning Workflow

```text
Student Information
        ↓
Flask Input Form
        ↓
CustomData DataFrame
        ↓
Preprocessing Pipeline
        ↓
Trained Regression Model
        ↓
Predicted Math Score
```

## 🛠️ Tech Stack

| Category | Tools |
|---|---|
| Language | Python |
| Web Framework | Flask |
| Data Processing | pandas, NumPy |
| Visualization | Matplotlib, Seaborn |
| Machine Learning | scikit-learn, CatBoost, XGBoost |
| Environment | Jupyter Notebook |
| Serialization | dill |

## 📁 Project Structure

```text
ML_Project/
├── Notebook/
│   ├── 1 . EDA STUDENT PERFORMANCE .ipynb
│   └── 2. MODEL TRAINING.ipynb
├── src/
│   ├── components/       # Data ingestion, transformation, and model training
│   ├── pipeline/          # Training and prediction pipelines
│   ├── exception.py       # Custom exception handling
│   ├── logger.py          # Logging configuration
│   └── utils.py           # Reusable utilities
├── templates/             # Flask HTML templates
├── artifacts/             # Generated datasets and trained models
├── app.py                 # Flask application entry point
├── requirements.txt       # Python dependencies
└── setup.py               # Package configuration
```

## 🚀 Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/usman-infinity/ML_Project.git
cd ML_Project
```

### 2. Create a virtual environment

```bash
python -m venv .venv
```

Activate it:

**Windows**

```bash
.venv\Scripts\activate
```

**macOS / Linux**

```bash
source .venv/bin/activate
```

### 3. Install dependencies

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

The project package is also editable through `setup.py`:

```bash
pip install -e .
```

### 4. Run the web application

```bash
python app.py
```

Open `http://localhost:5000` in your browser.

## 📓 Notebooks

| Notebook | Purpose |
|---|---|
| [`EDA Student Performance`](Notebook/1%20.%20EDA%20STUDENT%20PERFORMANCE%20.ipynb) | Dataset exploration and visualization |
| [`Model Training`](Notebook/2.%20MODEL%20TRAINING.ipynb) | Model comparison and training experiments |

## 🔮 Prediction Inputs

The web interface collects the following information:

- Gender
- Race / ethnicity
- Parental level of education
- Lunch type
- Test preparation course status
- Reading score
- Writing score

## 🤝 Contributing

Contributions are welcome.

1. Fork the repository
2. Create a feature branch
3. Commit your changes
4. Open a pull request

## 📄 License

This project does not currently include a license file.

## 👤 Author

**Usman**  
GitHub: [@usman-infinity](https://github.com/usman-infinity)
