# Student Math Score Predictor

This Flask app estimates a student's math score from their reading and writing scores and five background details. The project includes a dataset of 1,000 students, a training pipeline that compares seven regression models, and a web form that uses the saved model for predictions.

## Run the app locally

Use **Windows PowerShell** with Git and Python 3 installed. The training and prediction scripts use Windows-style file paths. Run these commands from the same terminal so the app can find the files in [artifacts/](artifacts/).

```powershell
git clone https://github.com/hrithika991/mlproject1.git
cd mlproject1
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m flask --app app run
```

Open the **[prediction form](http://127.0.0.1:5000/predictdata)**. The root page at `/` only displays a welcome message. The repository already includes the fitted preprocessor and model, so you can try the form before retraining.

## Try a prediction

Fill in all seven fields, then select **Predict Math Score**. The estimate appears below the form.

| Form field | Example |
| --- | --- |
| Gender | Female |
| Race or Ethnicity | Group B |
| Parental Level of Education | Bachelor's degree |
| Lunch Type | Standard |
| Test Preparation Course | None |
| Writing Score (0–100) | 75 |
| Reading Score (0–100) | 75 |

> **Known issue:** [app.py](app.py) currently passes the submitted writing score to `reading_score` and the reading score to `writing_score`. The example uses equal scores so the swap has no effect. Predictions with different scores may change when this mapping is corrected.

## Retrain the model

Stop the server with **Ctrl+C**, then run the following command from the repository root. Training overwrites the generated CSV files and fitted preprocessor in [artifacts/](artifacts/). A successful run also replaces `model.pkl` and prints the selected model's R² score.

```powershell
.\.venv\Scripts\python.exe -m src.components.data_ingestion
```

### How training works

1. [Data ingestion](src/components/data_ingestion.py) reads [stud.csv](notebook/data/stud.csv) and splits the records into 800 training rows and 200 test rows using `random_state=42`. The target is `math_score`.
2. [Preprocessing](src/components/data_transformation.py) fills missing numeric scores with the training median and standardizes them. It fills missing categories with the most frequent value and one-hot encodes them. The fitted transformer is saved as `preprocessor.pkl`.
3. [Model training](src/components/model_trainer.py) compares linear regression, decision tree, random forest, gradient boosting, XGBoost, CatBoost and AdaBoost. The [evaluation code](src/utils.py) uses three-fold grid search on the training data, then ranks the fitted models by test R². The trainer saves the top model if its R² is at least 0.60.
4. At prediction time, the [prediction pipeline](src/pipeline/predict_pipeline.py) converts one form submission into a pandas DataFrame, applies the saved transformer and returns the model's estimate.

## Interpreting the result

The test split is used to choose the winning model, so its R² may be optimistic. Use a separate, untouched dataset to assess performance on new students. The model also uses demographic information and may reflect patterns specific to this dataset. Treat the predictions as a learning exercise and avoid using them for grading or placement.
