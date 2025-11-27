# GenAI Notebook - Google Gemini Text Generation

A Python Jupyter notebook project for text generation using Google's Gemini AI model.

## Features

- Text generation with Google Gemini
- Configurable generation parameters (temperature, top_p, top_k, max_output_tokens)
- Conversational chat interface
- Batch text generation
- Streaming responses for real-time output
- Error handling with retry logic

## Prerequisites

- Python 3.8 or higher
- pip (Python package manager)
- Jupyter Notebook or JupyterLab

## Setup

### 1. Clone or navigate to the project directory

```bash
cd genAI-notebook
```

### 2. Create a virtual environment (recommended)

```bash
python3 -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Get your Google Gemini API Key

1. Visit [Google AI Studio](https://makersuite.google.com/app/apikey)
2. Sign in with your Google account
3. Create a new API key
4. Copy the API key

### 5. Configure API Key

Create a `.env` file in the project root:

```bash
cp .env.example .env
```

Edit `.env` and add your API key:

```
GEMINI_API_KEY=your_actual_api_key_here
```

**Important:** Never commit your `.env` file to version control. It's already included in `.gitignore`.

## Usage

### Start Jupyter Notebook

```bash
jupyter notebook
```

Or if you prefer JupyterLab:

```bash
jupyter lab
```

### Open the notebook

Navigate to and open `main.ipynb` in your Jupyter environment.

### Run the cells

Execute the cells in order:
1. **Setup and Configuration**: Loads environment variables and configures the Gemini API
2. **Basic Text Generation**: Simple text generation example
3. **Text Generation with Parameters**: Customizable generation parameters
4. **Conversational Text Generation**: Multi-turn conversation example
5. **Batch Text Generation**: Generate multiple responses
6. **Advanced: Streaming Response**: Real-time streaming output
7. **Error Handling Example**: Robust error handling with retry logic

## Project Structure

```
genAI-notebook/
├── main.ipynb          # Main notebook with text generation examples
├── requirements.txt    # Python dependencies
├── .env.example        # Template for environment variables
├── .env                # Your actual API key (not in git)
├── .gitignore          # Git ignore rules
└── README.md           # This file
```

## Examples

### Basic Text Generation

```python
import google.generativeai as genai
import os
from dotenv import load_dotenv

load_dotenv()
genai.configure(api_key=os.getenv('GEMINI_API_KEY'))

model = genai.GenerativeModel('gemini-1.5-pro')
response = model.generate_content("Write a short story about AI.")
print(response.text)
```

### Custom Parameters

```python
generation_config = {
    "temperature": 0.7,
    "top_p": 0.8,
    "top_k": 40,
    "max_output_tokens": 500,
}

model = genai.GenerativeModel(
    'gemini-1.5-pro',
    generation_config=generation_config
)
```

## Troubleshooting

### API Key Issues

- Ensure your `.env` file exists and contains `GEMINI_API_KEY`
- Verify the API key is correct and active
- Check that you've enabled the Gemini API in Google Cloud Console

### Import Errors

- Make sure you've installed all requirements: `pip install -r requirements.txt`
- Verify your virtual environment is activated
- Try restarting the Jupyter kernel

### Model Not Found (404 Error)

- The notebook automatically selects the best available model
- If you get a 404 error, check available models by running `genai.list_models()` in a cell
- Alternative models: `gemini-1.5-flash` (faster, better for free tier) or `gemini-1.5-pro`
- Note: `gemini-pro` has been deprecated and replaced with `gemini-1.5-pro`

### Quota Exceeded (429 Error)

- **Common cause**: Using experimental models (like `gemini-2.5-pro-exp`) which require paid tier
- **Solution**: The notebook now automatically avoids experimental models and prefers free-tier models
- **Free-tier friendly models**:
  - `gemini-1.5-flash` (recommended - faster and free-tier friendly)
  - `gemini-1.5-pro` (also available on free tier with limits)
- **If you hit quota limits**:
  1. Wait for daily quota reset
  2. Manually set `MODEL_NAME = 'models/gemini-1.5-flash'` in a cell
  3. Check your usage: https://ai.dev/usage?tab=rate-limit
  4. Consider upgrading: https://ai.google.dev/pricing

### Rate Limiting

- The notebook includes retry logic with exponential backoff
- If you hit rate limits, wait a few minutes before retrying
- Consider upgrading your API quota if needed

## Resources

- [Google Gemini API Documentation](https://ai.google.dev/docs)
- [Google AI Studio](https://makersuite.google.com/)
- [Jupyter Notebook Documentation](https://jupyter-notebook.readthedocs.io/)

## License

This project is provided as-is for educational and development purposes.

