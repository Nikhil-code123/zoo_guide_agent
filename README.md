# 🐾 Zoo Guide AI Agent (ADK + Gemini + Cloud Run)

## 📌 Overview

This project demonstrates the development and deployment of an intelligent AI agent using Google’s Agent Development Kit (ADK) and Gemini model. The agent understands user queries and provides meaningful, conversational responses using external knowledge sources like Wikipedia.

The application is deployed on Google Cloud Run, making it scalable, serverless, and accessible via a public URL.

---

## 📁 Project Structure

```
zoo_guide_agent/
├── .env                # Environment variables
├── __init__.py         # Package initializer
├── agent.py            # Main agent workflow logic
└── requirements.txt    # Dependencies
```

---

## 🚀 Features

* 🤖 AI-powered conversational agent
* 🔍 Real-time information retrieval (Wikipedia)
* 🧠 Multi-agent workflow (Greeter → Researcher → Formatter)
* ☁️ Serverless deployment using Cloud Run
* ⚡ Scalable and fast responses

---

## 🛠️ Technologies Used

* Google ADK (Agent Development Kit)
* Gemini Model (Vertex AI)
* Google Cloud Run
* Python
* LangChain
* Wikipedia API

---

## 🧠 Architecture

1. **Greeter Agent** → Captures user input
2. **Researcher Agent** → Fetches relevant data
3. **Formatter Agent** → Generates final response

---

## 🔄 Workflow

User Input → Greeter → Researcher → Wikipedia Tool → Formatter → Response

---

## ⚙️ Setup Instructions

### Clone Repo

```bash
git clone https://github.com/Nikhil-code123/zoo_guide_agent.git
cd zoo_guide_agent
```

### Create Virtual Environment

```bash
uv venv
source .venv/bin/activate
```

### Install Dependencies

```bash
uv pip install -r requirements.txt
```

### Create .env File

```
PROJECT_ID=your_project_id
PROJECT_NUMBER=your_project_number
SERVICE_ACCOUNT=your_service_account
MODEL=gemini-2.5-flash
```

---

## ☁️ Deployment

```bash
uvx --from google-adk==1.14.0 \
adk deploy cloud_run \
  --project=$PROJECT_ID \
  --region=asia-south1 \
  --service_name=zoo-tour-guide \
  --with_ui \
  . \
  -- \
  --service-account=$SERVICE_ACCOUNT
```

---

## 🌐 Usage

* Open Cloud Run URL
* Ask questions like:

  * “Tell me about lions”
  * “Where are polar bears?”

---

## 📸 Screenshots

### 🔹 Agent UI Interface
![UI](images/screenshot1.png)

### 🔹 Agent Workflow
![Workflow](images/screenshot2.png)

## 🎯 Use Cases

* Virtual assistants
* Educational AI tools
* Information retrieval systems

---

## 🔮 Future Scope

* Database integration (AlloyDB)
* Voice assistant
* Multi-language support

---

## 👨‍💻 Author

Nikhil Naik
GitHub: https://github.com/Nikhil-code123

---

## 📄 License

For educational and hackathon use only.
