# AI-Powered PDF Quiz Generator & Chat Assistant

A Python-based web application built with **Streamlit** and **Google Gemini 1.5 Flash API**. This tool allows users to upload PDF lecture notes or textbooks, automatically generate interactive multiple-choice quizzes, and chat with an AI virtual assistant based strictly on the document's content.

## 🚀 Key Features
* **PDF Processing & Merging:** Upload multiple PDF files simultaneously. The app uses `PyMuPDF` (`fitz`) to extract text and merge documents for embedded viewing.
* **Automated Quiz Generation:** Utilizes few-shot prompting to force the LLM to generate strict multiple-choice questions parsed directly into an interactive UI.
* **Real-time Grading & Explanations:** Validates user answers dynamically by re-prompting the Gemini API to provide deep, context-aware explanations for correct/incorrect choices.
* **Contextual Chatbot:** A side-panel chat interface featuring real-time streaming responses, allowing users to ask specific questions about the uploaded materials.

## 🛠️ Tech Stack
* **Language:** Python 3
* **Frontend/UI:** Streamlit
* **PDF Parser:** PyMuPDF (`fitz`)
* **LLM Engine:** Google Generative AI (Gemini 1.5 Flash)

## ⚙️ Installation & Setup

1. **Clone the repository:**
   ```bash
   git clone https://github.com/JayNoSus/VietAI_project.git
   cd VietAI_project
   ```

2. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

3. **Set up API Key:**
   Create a `.streamlit` folder in the root directory, then create a `secrets.toml` file inside it:
   ```bash
   mkdir .streamlit
   touch .streamlit/secrets.toml
   ```
   Add your Google Gemini API key to the `secrets.toml` file:
   ```toml
   API_KEY = "your_actual_api_key_here"
   ```

4. **Run the application:**
   ```bash
   streamlit run streamlit_app.py
   ```
