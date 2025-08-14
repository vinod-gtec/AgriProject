## AgriProject

AI-powered assistant for small-scale farmers, built with Flask and TensorFlow. It provides soil-testing lab locator, irrigation advisory (nearest water source), crop recommendation, pest detection UI, harvesting info, and government schemes eligibility.

### Highlights
- **Multilingual UI**: English and Tamil via Google Translate widget.
- **Crop recommendation (ML)**: LSTM model in Keras/TensorFlow predicts best-suited crop from N, P, K, temperature, humidity, pH, and rainfall.
- **Irrigation advisory**: Finds nearest water bodies using Google Maps Geocoding and Places APIs.
- **Soil testing labs**: Locates nearby soil testing labs using Google Places.
- **Government schemes**: Checks eligibility against predefined scheme rules.
- **Dashboard and content pages**: Informational pages for harvesting and pest detection.

## Tech Stack
- **Backend**: Python 3.9, Flask, Flask-CORS
- **ML**: TensorFlow 2.5, Keras, NumPy
- **Maps / Geospatial**: `googlemaps` client, Google Places API, `geopy` for distances
- **Frontend**: HTML, CSS, Bootstrap 5, vanilla JS in `static/`

## Project Structure
```
workspace/
├─ app.py                     # Flask app (routes, ML model load, Maps integration)
├─ requirements.txt
├─ Dockerfile                 # (incomplete; see Docker notes below)
├─ templates/                 # Jinja2 templates for pages
│  ├─ index.html
│  ├─ soiltesting.html
│  ├─ irrigation.html
│  ├─ cropmanagement.html
│  ├─ harvest.html
│  ├─ pest.html
│  ├─ dashboard.html
│  └─ schemes.html
├─ static/                    # CSS, JS, images, gifs
│  ├─ index.css, index.js, translate.js, ...
│  └─ images (pest, harvest, irrigation, etc.)
├─ crop_LSTM.h5               # Trained Keras model
├─ crop_LSTM.sav              # Legacy model artifact (unused in app.py)
├─ Crop_Recommendation.ipynb  # Model experimentation notebook
└─ page/                      # Node dependencies (currently unused by Flask app)
   └─ package.json
```

## Prerequisites
- Python 3.9
- A Google Maps API key with Geocoding and Places enabled
- (Optional) Node 18+ if you plan to use anything under `page/` (not required for the Flask app)

## Setup
```bash
# 1) Clone & enter the project directory
# git clone <your-repo-url>
cd /workspace

# 2) Create and activate a virtual environment (recommended)
python3 -m venv .venv
source .venv/bin/activate

# 3) Install Python dependencies
pip install -r requirements.txt

# The code also uses these packages which are not listed in requirements.txt
pip install flask-cors googlemaps geopy
```

### Configuration
- Open `app.py` and set your Google Maps API key(s):
  - `API_KEY` used by the `googlemaps` client for geocoding and nearby places
  - `GOOGLE_API_KEY` used for the soil testing lab Places call
- Alternatively, refactor `app.py` to read `os.getenv("GOOGLE_MAPS_API_KEY")` and set it via environment variables.

Note: CORS is enabled via `flask_cors.CORS(app)` to allow cross-origin requests.

## Run
```bash
# Development server (default port 5002)
python app.py
# Then open http://localhost:5002/
```

Or with Gunicorn:
```bash
gunicorn -w 2 -b 0.0.0.0:5002 app:app
```

## Key Features & Pages
- `GET /` Home (index)
- `GET /soiltesting` Soil Testing
- `GET /pest` Pest Detection (UI page)
- `GET /cropmanagement` Crop Management (includes crop recommendation result rendering)
- `GET /irrigation` Irrigation Advisory
- `GET /harvest` Harvesting info
- `GET /schemes` Government schemes & subsidies
- `GET /dashboard` Dashboard

### Language Management
- `POST /set_language`
  - Request JSON: `{ "language": "en" | "ta" }`
  - Response JSON: `{ "message": "Language set successfully", "language": "en" }`
  - The language value is stored in session and passed to templates as `language`.

### Irrigation: Nearest Water Source
- `POST /recommend`
  - Request JSON: `{ "location": "Coimbatore, Tamil Nadu" }` (free-form address)
  - Returns nearest water body based on geodesic distance using Google Places nearby search.
  - Example response:
    ```json
    {
      "name": "Noyyal River",
      "lat": 10.992,
      "lng": 76.96,
      "distance_km": 2.35
    }
    ```

### Soil Testing Labs Locator
- `POST /get-labs`
  - Request JSON: `{ "latitude": 11.0168, "longitude": 76.9558 }`
  - Response JSON: `{ "labs": [ { "name": "XYZ Lab", "address": "..." }, ... ] }`

### Government Schemes Eligibility
- `POST /check_eligibility`
  - Request JSON: `{ "name": "Ramesh" }`
  - Uses a small in-memory dataset of farmers and rule-based eligibility checks for schemes like PM-KISAN, Organic Farming Support, Soil Health Scheme, KCC Scheme, and Rainfed Agriculture Assistance.
  - Example response:
    ```json
    [
      { "scheme": "PM-KISAN", "eligible": true, "reason": "Eligible" },
      { "scheme": "Organic Farming Support", "eligible": true, "reason": "Eligible" },
      { "scheme": "Soil Health Scheme", "eligible": true, "reason": "Eligible" },
      { "scheme": "KCC Scheme", "eligible": true, "reason": "Eligible" },
      { "scheme": "Rainfed Agriculture Assistance Scheme", "eligible": true, "reason": "Eligible" }
    ]
    ```
  - Sample farmer names available: `Ramesh`, `Sita`, `Vinod kumar`.

### Crop Recommendation (ML)
- Model: `crop_LSTM.h5` (Keras/TensorFlow). On startup, `app.py` saves a converted copy `crop_LSTM_converted.h5`.
- Input features (order expected by the API):
  - `N` (nitrogen), `P` (phosphorus), `K` (potassium), `T` (temperature °C), `H` (relative humidity %), `PH` (soil pH), `R` (rainfall mm)
- `POST /predict_crop`
  - Content type: `multipart/form-data` (HTML form submission)
  - Form fields: `N`, `P`, `K`, `T`, `H`, `PH`, `R` (all numeric)
  - Returns: Renders `cropmanagement.html` with `result` containing one of the supported crops, e.g., `rice`, `maize`, `chickpea`, `mango`, `cotton`, `coffee`, etc.
  - Example (CLI):
    ```bash
    curl -X POST \
      -F N=33 -F P=45 -F K=13 -F T=25 -F H=65 -F PH=6.5 -F R=120 \
      http://localhost:5002/predict_crop
    ```

## Docker (notes)
The provided `Dockerfile` is a minimal base and does not yet install dependencies or start the server. To containerize, extend it to:
- Copy project files
- Install dependencies from `requirements.txt`
- Install missing libs (`flask-cors`, `googlemaps`, `geopy`)
- Expose and run the app (e.g., with Gunicorn)

Example (for reference only):
```dockerfile
FROM python:3.9-slim
WORKDIR /workspace
COPY requirements.txt ./
RUN pip install --no-cache-dir -r requirements.txt \
    && pip install --no-cache-dir flask-cors googlemaps geopy
COPY . .
EXPOSE 5002
CMD ["gunicorn", "-w", "2", "-b", "0.0.0.0:5002", "app:app"]
```

## Development Tips
- Large static assets (gifs/images) live under `static/` and can slow down container builds; consider `.dockerignore` if needed.
- Keep API keys out of source control. Prefer environment variables via `os.getenv`.
- CORS is enabled already; adjust origins if hosting separately from the frontend.

## Known Issues / TODO
- Add `flask-cors`, `googlemaps`, and `geopy` to `requirements.txt`.
- Remove hardcoded Google API keys; load from environment variables instead.
- There are two `@app.route('/')` handlers in `app.py` which can conflict; consolidate to one.
- `page/` contains Node dependencies but is not used by the Flask app.
- `Dockerfile` is incomplete; see Docker section above for a fuller example.
- Minor cleanup in `templates/index.html` (stray text near the chatbot section) and general polishing.
- Consider returning JSON for `/predict_crop` (in addition to template rendering) for easier API consumption.

## License
No license specified. All rights reserved unless a license is added.

## Acknowledgements
- TensorFlow/Keras
- Google Maps Platform (Geocoding and Places)
- Bootstrap 5
