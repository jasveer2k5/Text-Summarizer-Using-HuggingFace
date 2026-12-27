# 📝 AI Text Summarizer using Hugging Face Transformers

An AI-powered text summarization web application built using **Python**, **FastAPI**, and **Hugging Face Transformers (T5)**. This project uses Natural Language Processing (NLP) to generate concise summaries from lengthy text.

## 📌 Project Status

**✅ Runs locally | 🌐 Not deployed yet**

This project is available as source code on GitHub. **There is no live running website link yet.** To use the app, follow the local installation steps below.

**Repository:** https://github.com/jasveer2k5/Text-Summarizer-Using-HuggingFace

## 🚀 Features

- AI-powered text summarization
- Uses the Hugging Face T5 Transformer model
- Simple, user-friendly web interface
- FastAPI backend for processing requests
- Text cleaning and preprocessing
- Generates concise summaries
- Supports CPU and GPU execution (depending on the environment)

## 🛠️ Technologies Used

- Python
- FastAPI
- Hugging Face Transformers
- T5 Model
- PyTorch
- HTML, CSS, JavaScript
- Jinja2

## 📂 Project Structure

```text
Text-Summarizer-Using-HuggingFace/
├── app.py
├── index.html
├── saved_summary_model/
│   ├── config.json
│   ├── generation_config.json
│   ├── model.safetensors
│   ├── tokenizer_config.json
│   └── tokenizer.json
├── requirements.txt
└── README.md
```

> This structure reflects the files listed for the project. Make sure the uploaded repository contains the files and that template paths match the FastAPI code. Large model files may require Git LFS or a separate download method.

## ⚙️ Installation and Local Setup

### 1. Clone the Repository

```bash
git clone https://github.com/jasveer2k5/Text-Summarizer-Using-HuggingFace.git
```

### 2. Navigate to the Project Directory

```bash
cd Text-Summarizer-Using-HuggingFace
```

### 3. Install Required Libraries

```bash
pip install -r requirements.txt
```

If the requirements file is unavailable or incomplete, the core dependencies can be installed with:

```bash
pip install fastapi uvicorn transformers torch sentencepiece jinja2
```

### 4. Run the Application

```bash
python -m uvicorn app:app --reload
```

### 5. Open in Browser

Visit **http://127.0.0.1:8000/** on the computer where the server is running.

> `127.0.0.1` is a **local address**, not a public live-demo URL. The command assumes the FastAPI application object is called `app` in `app.py`.

## 🧠 How It Works

1. The user enters or pastes text into the web interface.
2. The input text is sent to the FastAPI backend.
3. Text is cleaned and tokenized.
4. The T5 Transformer model processes the input.
5. The model generates a shorter summary.
6. The summary is displayed on the web page.

## 📌 API Endpoint

**POST `/summarize/`**

Example request:

```json
{
  "dialogue": "Enter your text here."
}
```

Example response format:

```json
{
  "summary": "Generated summary appears here."
}
```

> Confirm the endpoint path and request/response fields against your current `app.py` before publishing.

## 🎯 Applications

- Document Summarization
- Article Summarization
- Text Processing
- NLP-based Applications
- Educational Content Summarization

## 🔮 Future Improvements

- Support for multiple languages
- File upload functionality
- Summary download option
- Improved summarization accuracy
- Cloud deployment and a public live-demo link

## 👩‍💻 Developer

**GitHub Username:** [jasveer2k5](https://github.com/jasveer2k5)

**Project Repository:** [Text-Summarizer-Using-HuggingFace](https://github.com/jasveer2k5/Text-Summarizer-Using-HuggingFace)

## 📄 License

No license has been specified for this project.
