# AI-Powered PDF Text Extractor and Summarizer

## 🔥 Overview
An intelligent PDF processing tool powered by DeepSeek-R1 (via Ollama) that extracts text from PDF files and generates AI-powered summaries. Supports both text-based PDFs (using PyMuPDF) and scanned/image-based PDFs (using OCR with Tesseract). Built with both a FastAPI REST API and a Gradio web interface, this tool is perfect for document processing, research, and content analysis workflows.

The application demonstrates advanced document processing capabilities with OCR support, making it ideal for digitizing documents, extracting information from PDFs, and generating quick summaries of lengthy documents.

## 🎯 Key Features
- **Dual PDF Processing**: Handles both text-based and scanned/image-based PDFs
- **OCR Support**: Extracts text from scanned PDFs using Tesseract OCR
- **AI-Powered Summarization**: Generates concise summaries of extracted text using DeepSeek-R1
- **Multiple Extraction Methods**: PyMuPDF for text PDFs, OCR for scanned documents
- **Dual Interface Options**: FastAPI REST API for programmatic access and Gradio web UI for interactive use
- **Local LLM Deployment**: Runs entirely on-premises using Ollama, ensuring data privacy
- **Real-time Processing**: Fast response times for immediate document processing

## 🧠 Tech Stack
- **Python 3.x**
- **FastAPI**: High-performance REST API framework
- **Gradio**: Interactive web interface for ML models
- **Ollama**: Local LLM runtime for DeepSeek-R1
- **requests**: HTTP client for API communication
- **PyMuPDF (fitz)**: PDF text extraction
- **pdf2image**: PDF to image conversion for OCR
- **pytesseract**: OCR text extraction
- **Pillow (PIL)**: Image processing

## 🏗️ Architecture / Flow
- User uploads a PDF file via Gradio UI or POST request
- Application attempts text extraction using PyMuPDF
- If text extraction fails (scanned PDF), converts PDF pages to images and uses OCR
- Extracted text is sent to local Ollama instance running DeepSeek-R1 model
- LLM generates a concise summary of the document
- Summary is returned to the user
- Error handling ensures graceful degradation if services are unavailable

## 🚀 Getting Started

### 1️⃣ Prerequisites
- Python 3.8 or higher
- Ollama installed and running locally
- DeepSeek-R1 model downloaded in Ollama
- Tesseract OCR installed (for scanned PDF support)

### 2️⃣ Install Tesseract OCR
```bash
# Windows: Download from https://github.com/UB-Mannheim/tesseract/wiki
# macOS: brew install tesseract
# Linux: sudo apt-get install tesseract-ocr
```

### 3️⃣ Install Ollama and DeepSeek-R1
```bash
# Install Ollama (visit https://ollama.ai for installation instructions)
# Pull the DeepSeek-R1 model
ollama pull deepseek-r1
```

### 4️⃣ Clone the repository
```bash
git clone https://github.com/Gaurav-Ds/ai-pdf-extractor.git
cd ai-pdf-extractor
```

### 5️⃣ Install dependencies
```bash
pip install -r requirements.txt
```

### 6️⃣ Run the application

**Option A: Gradio Web Interface**
```bash
python pdf_text_extractor.py
```
Then open your browser to the URL shown (typically `http://127.0.0.1:7860`)

**Option B: FastAPI REST API**
```bash
uvicorn app:app --reload
```
API will be available at `http://127.0.0.1:8000`
- API Documentation: `http://127.0.0.1:8000/docs`

### 7️⃣ Usage Examples

**Gradio Interface:**
1. Launch `pdf_text_extractor.py`
2. Upload a PDF file
3. Get extracted text and AI-generated summary

## 📝 Project Structure
```
.
├── app.py                 # FastAPI REST API implementation
├── pdf_text_extractor.py  # Gradio web interface
├── requirements.txt       # Python dependencies
├── README.md             # Project documentation
└── .gitignore           # Git ignore rules
```

## 🔧 Configuration
- **Ollama URL**: Default is `http://localhost:11434/api/generate`
- **Model**: DeepSeek-R1 (configurable in code)
- **OCR Engine**: Tesseract (configurable)

## 🤝 Contributing
Contributions are welcome! Please feel free to submit a Pull Request.

## 📄 License
This project is open source and available under the MIT License.

## 👤 Author
**Gaurav-Ds**
- GitHub: [@Gaurav-Ds](https://github.com/Gaurav-Ds)

---

⭐ If you find this project helpful, please consider giving it a star!

