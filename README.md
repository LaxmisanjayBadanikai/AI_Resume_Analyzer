# 📄 AI Resume Analyser

A comprehensive Machine Learning-powered resume classification and skill analysis tool built with Python. This application automatically categorizes resumes into 24 job domains and provides detailed skill gap analysis.

## ✨ Features

- **Multi-Class Classification**: Identifies resumes across 24 job categories
- **Skill Matching**: Compares resume content against domain-specific skill dictionaries
- **Confidence Scoring**: Provides confidence levels for predictions
- **Interactive Analysis**: User-friendly widgets for single and batch analysis
- **Model Persistence**: Save trained models for reuse without retraining
- **Visual Analytics**: Category distribution, confusion matrix, and word clouds
- **Batch Processing**: Analyze multiple resumes at once

## 🎯 Supported Categories

| Category | Category | Category | Category |
|----------|----------|----------|----------|
| ACCOUNTANT | ADVOCATE | AGRICULTURE | APPAREL |
| ARTS | AUTOMOBILE | AVIATION | BANKING |
| BPO | BUSINESS-DEVELOPMENT | CHEF | CONSTRUCTION |
| CONSULTANT | DESIGNER | DIGITAL-MEDIA | ENGINEERING |
| FINANCE | FITNESS | HEALTHCARE | HR |
| INFORMATION-TECHNOLOGY | PUBLIC-RELATIONS | SALES | TEACHER |

## 🏗️ Project Structure

```

ResumeAnalyser/
├── ResumeAnalyser.ipynb     # Main notebook with all analysis
├── resume_csv.csv           # Dataset of resumes
├── resume_model.pkl         # Trained classifier model
├── resume_tfidf.pkl         # TF-IDF vectorizer
├── resume_encoder.pkl       # Label encoder for categories
└── README.md               # This file

```

## 🔧 Model Architecture

### Preprocessing Pipeline
1. **Text Cleaning**: Removes HTML tags, URLs, emails, special characters
2. **Tokenization**: Converts text to lowercase, removes stopwords
3. **Feature Extraction**: TF-IDF vectorization with n-gram range (1,2)

### Models Evaluated
- **Random Forest**: Best performer with 74.65% accuracy
- **Logistic Regression**: 66.00% accuracy
- **Linear SVC**: 73.44% accuracy

### Performance Metrics
- **Overall Accuracy**: 74.65% on test set
- **Macro F1-Score**: 0.69
- **Weighted F1-Score**: 0.73

## 📊 Visualizations

The notebook generates several visualizations:

1. **Category Distribution**: Bar chart showing resume counts per category
2. **Model Comparison**: Accuracy comparison across classifiers
3. **Confusion Matrix**: Detailed prediction performance heatmap
4. **Word Clouds**: Top terms for major job categories

## 🚀 Getting Started

### Prerequisites

```bash
python 3.8+
```

### Installation

```
# Clone or download the repository
# Install required packages
pip install pandas numpy scikit-learn matplotlib seaborn wordcloud ipywidgets
```

### Quick Start

1. Open the notebook:

```
jupyter notebook ResumeAnalyser.ipynb
```

2. Run all cells to:

- Load and preprocess data
- Train models
- Generate visualizations
- Save trained models
3. Use interactive widgets for:

- **Text Input Analysis**: Paste any resume text
- **Dataset Testing**: Browse and analyze sample resumes

## 🎮 Interactive Widgets

### Resume Analyser

- Paste any resume text
- Get predicted category with confidence score
- View top 3 alternative categories
- See matched and missing skills
- Receive skill match percentage

### Dataset Browser

- Filter resumes by category
- Select resumes using slider
- Compare predictions against actual labels
- Batch test multiple samples

## 📈 Sample Analysis Output

```
📄 AI RESUME ANALYSER

PREDICTED JOB CATEGORY
INFORMATION-TECHNOLOGY

Confidence: 83.0%  |  Words: 675 — DETAILED

🎯 Skill Match Score for INFORMATION-TECHNOLOGY
[████████████████████░░░░] 78%

✅ Matched Skills: Python, AWS, Docker, Kubernetes
❌ Missing Skills: Java, SQL, Linux

📊 Top 3 Predicted Categories
#1 INFORMATION-TECHNOLOGY  83.0%
#2 BUSINESS-DEVELOPMENT     9.5%
#3 ENGINEERING              3.2%
```

## 🔍 Code Usage Example

```
# Load saved models
import pickle
model = pickle.load(open('resume_model.pkl', 'rb'))
tfidf = pickle.load(open('resume_tfidf.pkl', 'rb'))
encoder = pickle.load(open('resume_encoder.pkl', 'rb'))

# Analyse a resume
def analyze_resume(text):
    cleaned = clean_resume(text)
    vectorized = tfidf.transform([cleaned])
    pred = model.predict(vectorized)[0]
    category = encoder.inverse_transform([pred])[0]
    return category
```

## 🛠️ Customization

### Adding New Categories

1. Update the `category_skills` dictionary in the notebook
2. Add new skill keywords for matching
3. Retrain the model with expanded dataset

### Adjusting TF-IDF Parameters

```
tfidf = TfidfVectorizer(
    max_features=5000,      # Increase for more features
    stop_words='english',
    ngram_range=(1, 3)      # Include tri-grams
)
```

### Model Tuning

```
RandomForestClassifier(
    n_estimators=200,       # More trees for better accuracy
    max_depth=20,           # Limit tree depth
    min_samples_split=5     # Prevent overfitting
)
```

## 📝 Dataset Description

The dataset contains 2,484 resumes across 24 categories:

- **Resume_str**: Raw resume text (plain text format)
- **Resume_html**: HTML formatted version
- **Category**: Job category label

### Category Distribution

Most represented categories (120 resumes each):

- INFORMATION-TECHNOLOGY
- BUSINESS-DEVELOPMENT
- FINANCE
- ADVOCATE
- ACCOUNTANT
- ENGINEERING
- CHEF

## 🤝 Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📜 License

This project is for educational purposes. Feel free to use and modify for personal or commercial projects.

## ⚠️ Disclaimer

This tool uses Machine Learning for category prediction. Results are indicative and should be used as a starting point for resume analysis. Always tailor your resume based on specific job descriptions.

---

**Built with ❤️ using Python, Scikit-learn, and Jupyter Notebooks**

