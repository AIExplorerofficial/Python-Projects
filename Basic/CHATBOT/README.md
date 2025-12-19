# 🤖 AI Chatbot using Hugging Face Inference API

## Overview

Generally, we interact with AI models through web-based interfaces and dashboards. As a beginner, I chose to first implement AI interaction directly in the terminal focusing on simplicity, understanding core concepts, and building a strong foundation before eventually moving toward a web-based implementation.

This Python application brings an **AI-powered chatbot to the command line** using the **Hugging Face Inference API**.
It allows users to send prompts and receive intelligent responses from a hosted language model in real time.

This project demonstrates practical experience with **secure API authentication**, and **production-aware error handling**, making it suitable for real-world usage and extension.

---

## ⚡ Features

* Interactive **AI chatbot** running entirely in the terminal 💬
* Uses **Hugging Face Inference API** for real-time responses
* Secure API key handling via **environment variables** 🔐
* Continuous conversation loop until user exits
* Graceful exit using the `quit` command
* Robust and structured error handling for:

  * API authentication and authorization errors
  * Rate limits and invalid requests
  * Network, timeout, and SSL-related failures
* Clean, readable, and maintainable Python code
* Predefined error catalogs for clearer debugging

---

## 🧠 Requirements

### Python Version

* **Python 3.8 or higher**

### Dependencies

The project uses the following external libraries:

| Module            | Purpose                                 | Installation Required   |
| ----------------- | --------------------------------------- | ----------------------- |
| `python-dotenv`   | Loads environment variables from `.env` | ✅ Yes                   |
| `huggingface_hub` | Connects to Hugging Face Inference API  | ✅ Yes                   |
| `os`              | Accesses environment variables          | ❌ No (Standard Library) |

---

### 🧩 Core Concepts & Methods Used

| Concept / Method                   | Purpose                                   |
| ---------------------------------- | ----------------------------------------- |
| `load_dotenv()`                    | Loads environment variables securely      |
| `os.getenv()`                      | Retrieves API key at runtime              |
| `InferenceClient`                  | Sends inference requests to Hugging Face  |
| `client.chat.completions.create()` | Generates model responses                 |
| `while True`                       | Maintains a continuous chat loop          |
| `try / except`                     | Handles API and runtime errors gracefully |
| Dictionaries                       | Stores structured error definitions       |

These components are used to ensure stability, security, and clarity throughout the application.

---

## ⚙️ Installation

Install the required dependencies using bash:

```bash
pip install python-dotenv huggingface-hub
```

Create a `.env` file in the project directory and add your API key:

```env
API_KEY=your_huggingface_api_key_here
```

⚠️ Do not wrap the key in quotes and do not commit the `.env` file to version control.

---

## 🚀 Usage

Run the chatbot script:

```bash
python main.py
```

Start chatting:

```text
Enter question: What is machine learning?
```

Exit the chatbot:

```text
Enter question: quit
```

---

## 🧠 Model Information

* **Model:** google/gemma-2-2b-it:nebius
* **Provider:** Hugging Face Inference API

---

## ⚠️ Error Handling

The chatbot includes structured handling for:

* Invalid or missing API keys
* Rate limits and request failures
* Network errors (timeouts, SSL, connectivity issues)
* Model availability and server-side failures

Clear, human-readable messages are displayed before exiting safely.

---

## 📝 Notes

* The `.env` file is mandatory for execution
* Ensure your API key has permission to access the selected model
* Internet access is required for all inference requests

