# 🤖 Personal AI Assistant (Google ADK + Gemini)

An intelligent AI assistant built using **Google Agent Development Kit (ADK)** and **Gemini API**, capable of handling user queries through a web-based interface.

---

## 🚀 Features

* 💬 Conversational AI assistant
* ⚡ Powered by **Gemini (Google Generative AI)**
* 🌐 Interactive web UI using ADK
* 🔐 Secure API key-based authentication
* 🧠 Context-aware responses
* 🛠️ Easy to extend and customize

---

## 🧱 Tech Stack

* Python 🐍
* Google ADK (Agent Development Kit)
* Gemini API (Generative AI)
* Uvicorn (ASGI server)

---

## 📂 Project Structure

```
ai-agents-adk/
│
├── personal_assistant/
│   ├── agent.py          # Main agent logic
│   ├── __init__.py
│   └── .env              # API key (excluded from GitHub)
│
├── .gitignore
└── README.md
```

---

## ⚙️ Setup Instructions

### 1️⃣ Clone the repository

```
git clone https://github.com/YOUR_USERNAME/personal-ai-assistant.git
cd personal-ai-assistant
```

---

### 2️⃣ Install dependencies

```
pip install -r requirements.txt
```

---

### 3️⃣ Add your API Key

Create a `.env` file inside `personal_assistant/`:

```
GOOGLE_API_KEY=your_api_key_here
```

> ⚠️ Do NOT upload `.env` to GitHub

---

### 4️⃣ Run the application

```
adk web
```

---

### 5️⃣ Open in browser

Go to:

```
http://127.0.0.1:8000
```

---

## 🧪 Usage

1. Click **New Session**
2. Type your query (e.g., "Hello")
3. Interact with your AI assistant

---

## 🔒 Security Note

* `.env` file is excluded using `.gitignore`
* Never expose your API keys publicly

---

## 🌟 Future Improvements

* Add memory support
* Integrate external APIs
* Improve UI/UX
* Deploy on cloud (GCP / Render / Vercel)

---

## 👩‍💻 Author

**Ayushi Majumdar**

* 🎓 B.Tech CSE (Data Science)
* 💡 Aspiring AI/ML Engineer

---

## ⭐ Show your support

If you liked this project, give it a ⭐ on GitHub!

---
