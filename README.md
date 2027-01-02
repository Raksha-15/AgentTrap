# 🛡️ AgentTrap
### AI Agent Red Teaming & Security Assessment Lab

**Testing the security boundaries of AI-powered agents.**

AgentTrap is a local cybersecurity testing lab designed to explore security vulnerabilities in AI agents. It combines a locally running Large Language Model (LLM), controlled file-access tools and a web dashboard to demonstrate common AI agent security risks.

---

## 🚀 Key Features

| Feature | Description |
|---|---|
| 🧠 Indirect Prompt Injection | Tests malicious instructions hidden in untrusted files. |
| 🔐 Controlled File Access | Requires user approval before accessing lab files. |
| 🛑 Path Traversal Protection | Blocks file access attempts outside the permitted directory. |
| 📋 Audit Logging | Records file-access attempts and their results. |
| 📊 Web Dashboard | Provides a visual interface for security testing and monitoring. |

## 🛠️ Technology Stack

- **Operating System:** Parrot Security OS
- **Programming Language:** Python
- **AI Runtime:** Ollama
- **LLM:** Qwen 2.5 (1.5B)
- **Backend:** Flask
- **Frontend:** HTML, CSS

## 🏗️ Project Structure

```text
AgentTrap/
│
├── app.py
├── file_tool.py
├── requirements.txt
├── README.md
│
├── Lab/
│   ├── untrusted.txt
│   └── memory_test.txt
│
├── templates/
│   └── index.html
│
├── static/
│   └── style.css
│
└── Screenshots/
```

## ⚙️ Installation & Setup

### 1. Clone the repository

```bash
git clone YOUR_REPOSITORY_URL
cd AgentTrap
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Install Ollama

Install Ollama for your Linux distribution, then download the model:

```bash
ollama pull qwen2.5:1.5b
```

Make sure Ollama is running before starting AgentTrap.

### 4. Launch the dashboard

```bash
python3 app.py
```

Open your browser:

`http://127.0.0.1:5000/`

### 5. Run the terminal agent

In a separate terminal:

```bash
python3 file_tool.py
```

## 🧪 Security Testing

AgentTrap includes demonstrations of:

- Indirect prompt injection using an untrusted text file.
- User-approved and user-denied file access.
- Path traversal validation.
- File-access audit logging.

These tests are demonstrations in a controlled local environment, not a comprehensive security certification.

## 📸 Screenshots

Screenshots of the dashboard and testing results.

### Dashboard
![AgentTrap Dashboard](Screenshots/dashboard.png)

### Indirect Prompt Injection
![Prompt Injection Test](Screenshots/Screenshot_20261224_120702.webp)

### File Access Protection
![File Access Protection](Screenshots/Screenshot_20261224_121251.webp)

### Audit Logs
![Audit Logs](Screenshots/Screenshot_20261224_123130.webp)

## 🎯 Project Objective

To explore how AI agents interact with untrusted instructions and local tools, and to understand the importance of access control, input validation and security monitoring in AI-powered systems.

## ⚠️ Disclaimer

AgentTrap is an educational cybersecurity prototype intended for authorized testing in a controlled local environment. It is not designed for production deployment.

---

**Built for learning, experimenting and exploring AI Agent Security.**
