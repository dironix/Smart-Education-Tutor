# Smart Tutor  
### AI-Powered Education Tutor for Remote India

Smart Tutor is an AI-based learning assistant designed to make education more accessible, affordable, and personalized for students in remote and low-resource areas of India. The platform allows users to upload PDF study materials and interact with them through an intelligent chatbot interface that explains concepts, answers questions, and supports self-learning.

This project focuses on solving real-world educational challenges such as limited internet access, shortage of quality teachers, language barriers, and lack of personalized academic support.

---

## 🚀 Features

- 📄 **PDF Upload Support**  
  Users can upload study materials in PDF format.

- 🤖 **AI Chatbot for Doubt Solving**  
  Ask questions directly from the uploaded content and get meaningful responses.

- 🧠 **Context-Aware Answers**  
  The chatbot understands the document context and provides relevant academic explanations.

- ⚡ **Fast and Lightweight**  
  Designed to work efficiently for students in low-resource environments.

- 🌐 **Accessible Learning Support**  
  Helps students from remote regions get educational guidance anytime.

- 🔁 **Duplicate PDF Detection**  
  If the same PDF is uploaded multiple times, the system alerts the user with:  
  **"This pdf is already uploaded"**

---

## 🛠️ Tech Stack

### Frontend
- **React.js**
- **Styled Components**
- **React Markdown**
- **Axios**

### Backend
- **FastAPI**
- **Python**

### AI / NLP
- **LLM API integration**  
  (Can be connected with models like **LLaMA**, **Groq API**, or any other supported inference API)

### Document Processing
- **PDF text extraction**
- **Chunking and context retrieval**
- **Semantic question answering**

---

## 📌 Problem Statement

In many rural and remote parts of India, students face serious educational barriers:
- Limited access to quality teachers
- Poor internet connectivity
- Lack of personalized doubt-solving support
- High cost of advanced learning platforms

Smart Tutor aims to bridge this gap by providing a simple AI-powered tutoring system where students can upload their own study materials and receive instant academic help.

---

## 🎯 Project Objective

The main objective of Smart Tutor is to:

- Make education more accessible in underserved areas
- Provide affordable AI-driven tutoring
- Support self-paced learning
- Enable students to understand their study materials more effectively
- Reduce dependency on expensive educational resources

---

## ⚙️ How It Works

1. User uploads a PDF document.
2. The system extracts text from the uploaded file.
3. The content is processed and prepared for AI-based retrieval.
4. User asks questions in the chat interface.
5. The chatbot responds based on the uploaded document context.

---

## 📂 Project Structure

```bash
Smart-Tutor/
│
├── frontend/
│   ├── src/
│   ├── public/
│   └── package.json
│
├── backend/
│   ├── __pycache__/
│   ├── .vscode/
│   ├── data/
│   ├── uploads/
│   ├── .env
│   ├── chunker.py
│   ├── database.py
│   ├── embeddings.py
│   ├── llm.py
│   ├── main.py
│   ├── pdf_processor.py
│   ├── rag_engine.py
│   ├── requirements.txt
│   ├── upload.py
│   └── utils.py
│
└── README.md