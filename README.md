# Diabetes Prediction System

A Flask-based diabetes risk screening web app with a clean UI and AI-powered health guidance.

The project includes:
- A machine learning training script using Logistic Regression.
- A Flask app that serves the frontend.
- A frontend workflow that sends health metrics to Groq for structured risk analysis and recommendations.

## Features

- Input form for key health metrics:
	- Glucose
	- Blood pressure
	- Skin thickness
	- Insulin
	- BMI
	- Diabetes pedigree function
	- Age
- AI-generated structured output:
	- Predicted risk status (Diabetic, Pre-Diabetic, Not Diabetic)
	- Confidence label
	- Key risk factors
	- Personalized feedback
	- Diet recommendations
	- Exercise and lifestyle plan
	- Mental health and stress guidance
	- Warning signs to watch
	- Motivational message
- Local Groq config file support (no hardcoded API details in JS).

## Tech Stack

- Python 3.x
- Flask
- pandas
- scikit-learn
- HTML, CSS, Vanilla JavaScript
- Groq Chat Completions API

## Project Structure

```text
project11/
|-- app.py
|-- train_model.py
|-- diab.pkl
|-- diabetes.csv
|-- templates/
|   `-- home.html
|-- static/
|   `-- local/
|       `-- groq-secrets.local.html
`-- README.md
```

## How It Works

1. You open the web app and enter health values.
2. The frontend validates values and loads Groq config from `static/local/groq-secrets.local.html`.
3. The frontend calls the Groq API and asks for a strict JSON response.
4. The page renders the returned analysis sections.

Notes:
- `train_model.py` trains a Logistic Regression model and saves it as `diab.pkl`.
- `app.py` currently loads `diab.pkl` and serves `home.html`.
- Current UI analysis is powered by Groq from the browser script.

## Setup and Run

### 1. Create and activate virtual environment (recommended)

Windows PowerShell:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

### 2. Install dependencies

```powershell
pip install flask pandas scikit-learn
```

### 3. Configure Groq credentials

Edit `static/local/groq-secrets.local.html` and set your values in meta tags:

- `groq-api-key`
- `groq-api-url` (default is fine)
- `groq-models`

Example (placeholder key):

```html
<meta name="groq-api-key" content="gsk_your_key_here">
<meta name="groq-api-url" content="https://api.groq.com/openai/v1/chat/completions">
<meta name="groq-models" content="llama-3.3-70b-versatile,llama3-70b-8192">
```

Important:
- Do not commit real keys.
- Keep this file listed in `.gitignore`.

### 4. (Optional) Retrain local ML model

```powershell
python train_model.py
```

This updates `diab.pkl`.

### 5. Start the Flask app

```powershell
python app.py
```

Open:

```text
http://127.0.0.1:5000
```

## Expected Input Guidelines

Enter realistic numeric medical values. Extremely invalid values can lead to poor-quality analysis.

## Disclaimer

This project is for educational and screening purposes only. It is not a medical diagnosis tool. Always consult a qualified healthcare professional for clinical advice.

## Troubleshooting

- Groq config file error:
	- Ensure `static/local/groq-secrets.local.html` exists and is accessible.
- Authentication errors from Groq:
	- Verify API key format and validity.
- Model deprecation errors:
	- Update `groq-models` in local config with currently supported models.
- Package import errors:
	- Reinstall dependencies in the active virtual environment.

## Future Improvements

- Move Groq API calls from frontend to Flask backend for better key security.
- Add backend validation and a dedicated prediction API route.
- Save prediction history for analytics.
- Add unit tests and integration tests.