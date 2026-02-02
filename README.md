# Weld Measurement Application

A Flask-based web service for calculating weld measurements from geometry points. This application computes various weld parameters including actual throat, effective throat, leg dimensions, and root penetration.

## Features

- Calculate weld measurements from three coordinate points
- Support for both pixel and metric (mm) measurements
- REST API endpoint for integration with frontend applications
- Rule-based geometric calculations for weld analysis

## Prerequisites

- Python 3.10
- pip (Python package installer)

## Installation

### 1. Clone or Download the Repository

Download the project files to your local machine:

### 2. Set Up Project Structure

Organize your files in the following structure:

```
project-root/
├── server.py
├── main.py 
└── utils/
    └── geometry.py
```

Create the `utils` directory and move `geometry.py` into it:

```bash
mkdir utils
mv geometry.py utils/
```

### 3. Create a Virtual Environment (Recommended)

Create and activate a virtual environment:

**On Linux/Mac:**
```bash
python3 -m venv venv
source venv/bin/activate
```

**On Windows:**
```bash
python -m venv venv
venv\Scripts\activate
```

### 4. Install Required Dependencies

Install the necessary Python packages:

```bash
pip install flask numpy
```

Alternatively, create a `requirements.txt` file:

```txt
flask==3.0.0
numpy==1.24.3
```

Then install using:

```bash
pip install -r requirements.txt
```

## Running the Application

### Start the Server

Run the Flask server:

```bash
python server.py
```

The server will start on `http://localhost:5000` with debug mode enabled.

You should see output similar to:
```
 * Serving Flask app 'server'
 * Debug mode: on
 * Running on http://127.0.0.1:5000
```

## API Usage

### Endpoint

**POST** `/compute`

### Request Format

Send a POST request with JSON body:

```json
{
  "points": [[x1, y1], [x2, y2], [x3, y3]],
  "pixels_per_cm": 10.0
}
```

**Parameters:**
- `points` (required): Array of 3 coordinate pairs representing the triangle vertices
- `pixels_per_cm` (optional): Conversion factor from pixels to centimeters. If provided, measurements will be returned in millimeters; otherwise, in pixels.

### Example Request

Using `curl`:

```bash
curl -X POST http://localhost:5000/compute \
  -H "Content-Type: application/json" \
  -d '{
    "points": [[100, 50], [200, 150], [150, 200]],
    "pixels_per_cm": 10
  }'
```

Using Python `requests`:

```python
import requests

url = "http://localhost:5000/compute"
data = {
    "points": [[100, 50], [200, 150], [150, 200]],
    "pixels_per_cm": 10
}

response = requests.post(url, json=data)
print(response.json())
```

### Response Format

```json
{
  "construction": {
    "top": [100, 50],
    "next_top": [200, 150],
    "lowest": [150, 200],
    "intersection": [ix, iy],
    "projection": [px, py],
    "hyp_a": [x1, y1],
    "hyp_b": [x2, y2],
    "third": [x3, y3]
  },
  "measurements": {
    "actual_throat": {
      "value": 12.34,
      "unit": "mm",
      "label": "Actual Throat: 12.34 mm"
    },
    "leg1": {...},
    "leg2": {...},
    "root_penetration": {...},
    "effective_throat": {...}
  }
}
```
