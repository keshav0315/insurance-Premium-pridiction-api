# Insurance Premium Prediction API

A machine learning API that predicts insurance premium from user details. It is built with Python, uses a trained model (`model.pkl`) and can be run locally or with Docker.

## Features

- Premium prediction using a pre-trained ML model
- Input validation through a dedicated schema
- Structured prediction response
- City tier classification as a separate config
- Docker support

## Tech Stack

- Python
- FastAPI and Uvicorn
- Pydantic
- Scikit-learn
- Docker

## Project Structure

```
.
├── config/
│   └── city_tier.py              # City tier configuration
├── model/
│   ├── model.pkl                 # Trained ML model
│   └── pridict.py                # Prediction logic
├── Schema/
│   ├── prediction_response.py    # Response schema
│   └── userinput.py              # Input schema and validation
├── Dockerfile
├── main.py                       # API entry point
└── requirements.txt
```

## Getting Started

### Prerequisites

- Python 3.10-12 or higher
- pip
- Docker (optional)

### Local Setup

1. Clone the repository

   ```bash
   git clone <your-repo-url>
   cd <your-project-folder>
   ```

2. Create and activate a virtual environment

   ```bash
   python -m venv myenv

   # Windows
   myenv\Scripts\activate

   # Linux / macOS
   source myenv/bin/activate
   ```

3. Install dependencies

   ```bash
   pip install -r requirements.txt
   ```

4. Run the server

   ```bash
   uvicorn main:app --reload
   ```

The API will be available at `http://127.0.0.1:8000`.

## Run with Docker

```bash
docker build -t insurance-premium-api .
docker run -p 8000:8000 insurance-premium-api
```

## API Documentation

FastAPI generates interactive documentation automatically:

- Swagger UI: `http://127.0.0.1:8000/docs`
- ReDoc: `http://127.0.0.1:8000/redoc`

Open Swagger UI to see the available endpoints, input fields and response format, and to test requests.

## How It Works

1. The user sends details to the API.
2. `Schema/userinput.py` validates the input.
3. `config/city_tier.py` provides the city tier information.
4. `model/pridict.py` runs the prediction using `model.pkl`.
5. The result is returned in the format defined in `Schema/prediction_response.py`.

## Contributing

Pull requests are welcome. For major changes, please open an issue first.