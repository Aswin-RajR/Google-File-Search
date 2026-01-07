# 🔍 Google File Search with Gemini

A robust Python utility designed to integrate Google's GenAI File Search capabilities. This project allows you to upload documents to a managed store and perform intelligent queries using the power of Gemini models.

## 🚀 Features

*   **File Search Stores**: Programmatically create and manage isolated search stores.
*   **Seamless Uploads**: Handles the upload and indexing process for local files.
*   **Powered by Gemini**: Utilizes the `gemini-2.5-flash` (or latest) model for high-speed, accurate retrieval-augmented generation (RAG).
*   **Grounding**: Responses are grounded in your uploaded documents for maximum reliability.

## � Technical Stack

![Python](https://img.shields.io/badge/python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54)
![Google GenAI](https://img.shields.io/badge/Google%20GenAI-4285F4?style=for-the-badge&logo=google&logoColor=white)
![Python Dotenv](https://img.shields.io/badge/Python--Dotenv-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54)

## �🛠️ Prerequisites

*   **Python**: Version 3.9 or higher.
*   **API Key**: A valid Google GenAI API key from [Google AI Studio](https://aistudio.google.com/).

## 📦 Installation

1.  **Clone the project** (or navigate to the directory).
2.  **Install dependencies**:
    ```bash
    pip install -r requirements.txt
    ```

## ⚙️ Configuration

1.  Locate the `.env` file in the root directory.
2.  Add your API key:
    ```env
    GOOGLE_FILE_SEARCH=YOUR_ACTUAL_API_KEY
    ```

## 📖 How to Use

1.  **Prepare your file**: Ensure you have the document (PDF, TXT, etc.) ready.
2.  **Update `main.py`**:
    *   Change the `file_path` variable (Line 16) to point to your file.
    *   Example: `file_path = "C:/Documents/medical_report.pdf"`
3.  **Run the script**:
    ```bash
    python main.py
    ```

## 📝 Important Notes

*   **Wait Time**: The script includes a polling mechanism to wait for the file indexing to complete before querying.
*   **Model Version**: The current configuration uses `gemini-2.5-flash`. If you encounter issues, verify the available model names in your region.
*   **File Paths**: Always use absolute paths or paths relative to the project root to avoid `FileNotFound` errors.


