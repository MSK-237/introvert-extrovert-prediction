# Introvert Extrovert Prediction

A machine learning project that predicts whether a person is an Introvert or Extrovert based on behavioral and social activity features. The project uses personality-related indicators such as time spent alone, social event attendance, stage fear, social fatigue, and friend circle size to classify individuals.

## Project Overview

The goal of this project is to predict personality type using behavioral data collected from individuals. Several machine learning classification algorithms were evaluated, and Logistic Regression achieved the best performance on both the validation set and Kaggle leaderboard.

## Dataset

Source:

- Kaggle Playground Series - Season 5 Episode 7

Target Variable:

- Personality
  - Introvert
  - Extrovert

## Project Workflow

1. Data Loading and Inspection
2. Missing Value Analysis
3. Exploratory Data Analysis (EDA)
4. Feature Engineering
5. Categorical Encoding
6. Model Training
7. Model Comparison
8. Kaggle Submission
9. Streamlit Deployment

## Features Used

| Feature | Description |
|----------|----------|
| Time_spent_Alone | Time spent alone |
| Stage_fear | Whether the person has stage fear |
| Social_event_attendance | Social event participation level |
| Going_outside | Frequency of going outside |
| Drained_after_socializing | Whether the person feels drained after socializing |
| Friends_circle_size | Size of the friend circle |
| Post_frequency | Social media posting frequency |

## Feature Engineering

Additional features were created:

- social_score
- friend_alone_ratio
- introvert_signal

### Feature Descriptions

**social_score**

Measures overall social activity by combining social event participation and frequency of going outside.

**friend_alone_ratio**

Measures the balance between social connections and time spent alone.

**introvert_signal**

Combines stage fear and social fatigue indicators into a single personality-related signal.

## Data Preprocessing

- Missing value imputation
- Feature engineering
- Categorical variable encoding
- Train-validation split
- Feature alignment for deployment

## Model Performance

### Baseline Model

**Logistic Regression**

- Accuracy: 0.9717
- Precision: 0.9424
- Recall: 0.9492
- F1 Score: 0.9458

### Improved Models

**Random Forest**

- Accuracy: 0.9679
- Precision: 0.9281
- Recall: 0.9503
- F1 Score: 0.9391

**XGBoost**

- Accuracy: 0.9714
- Precision: 0.9414
- Recall: 0.9492
- F1 Score: 0.9453

## Kaggle Result

Public Score:

**0.96740**

Best Model:

**Logistic Regression**

## Technologies Used

- Python
- Pandas
- NumPy
- Scikit-Learn
- XGBoost
- Streamlit
- Joblib

## Streamlit Application

The Streamlit application allows users to enter behavioral and social activity information and instantly receive a personality prediction. The trained machine learning model is loaded and used to classify the user as either Introvert or Extrovert while also displaying prediction probabilities.

## Project Links

- [Kaggle Competition](https://www.kaggle.com/competitions/playground-series-s5e7)
- [Kaggle Notebook](https://www.kaggle.com/code/mhskaya/predict-the-introverts-from-the-extroverts)
- [Hugging Face Demo](https://huggingface.co/spaces/MSK34/introvert-extrovert-prediction)

## Project Structure

```text
introvert-extrovert-prediction
│
├── src
│   ├── app.py
│   ├── introvert_extrovert_model.pkl
│   └── model_columns.pkl
│
├── predict-the-introverts-from-the-extroverts.ipynb
├── requirements.txt
└── README.md
```

## Conclusion

This project demonstrates that behavioral and social interaction patterns can be highly effective for personality classification. Among the evaluated models, Logistic Regression achieved the best balance between validation performance and Kaggle leaderboard score. Feature engineering significantly improved model performance and helped capture personality-related behavioral signals. The final Kaggle submission achieved a public score of 0.96740.

## Lessons Learned

- Behavioral indicators can be strong predictors of personality traits.
- Simple models can outperform more complex algorithms when the data structure is suitable.
- Feature engineering can provide substantial performance improvements.
- Proper handling of categorical variables is critical for deployment consistency.
- Validation results should always be compared with leaderboard performance before selecting a final model.
- Logistic Regression achieved the best overall performance despite testing more advanced tree-based models.