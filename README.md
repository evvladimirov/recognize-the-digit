# Recognize the Digit

A Python project for digit recognition using machine learning.

## 🚀 Quick Start

### Prerequisites

- Python 3.10 or higher
- [uv](https://docs.astral.sh/uv/) package manager

### Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd recognize-the-digit
   ```

2. **Install uv (if not already installed)**
   ```bash
   curl -LsSf https://astral.sh/uv/install.sh | sh
   ```

3. **Initialize the project with uv**
   ```bash
   uv init
   ```

4. **Train the model and export to pickle format**
   ```bash
   uv run train-model.py
   ```

5. **Start FastAPI development server**
   ```bash
   uv run fastapi dev
   ```

6. **Open the web interface**
   - Open `index.html` in your browser
   - Upload images of digits to be recognized
   - The model will process and return predictions

## 📦 Project Structure

```
recognize-the-digit/
├── .gitignore          # Git ignore rules
├── README.md           # This file
├── pyproject.toml      # Project configuration (uv)
├── train-model.py      # Model training script
├── index.html          # Web interface
```

## 📊 Usage

### Web Interface

1. **Start the server**
   ```bash
   uv run fastapi dev
   ```

2. **Open the web interface**
   - Navigate to `http://localhost:8000` in your browser
   - Or open `index.html` directly

3. **Upload and recognize digits**
   - Click "Choose File" to select an image
   - Upload images containing handwritten digits
   - View the recognition results instantly

### Programmatic Usage

```python
from main import recognize_digit

# Recognize a digit from image
result = recognize_digit("path/to/image.png")
print(f"Predicted digit: {result}")
```

## 📝 Code Quality

### Formatting

```bash
# Format code with ruff
uvx ruff format .

```

### FastAPI Server

The project includes a FastAPI server that provides:

- **REST API endpoints** for digit recognition
- **File upload functionality** for images
- **Real-time predictions** with model inference
- **CORS support** for web interface integration

**Available endpoints:**
- `POST /predict` - Upload image and get prediction
- `GET /docs` - Interactive API documentation
---

**Note**: This project uses `uv` for fast, reliable Python package management. For more information about `uv`, visit [https://docs.astral.sh/uv/](https://docs.astral.sh/uv/).
