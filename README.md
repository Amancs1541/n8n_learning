# n8n AI Workflow Demo 🚀

This repository contains a **demo n8n workflow** showcasing how to design, build, and evaluate **AI-powered automations using Large Language Models (LLMs)**.

The goal of this project is to demonstrate **real-world workflow patterns** such as intent classification, routing, evaluation, and feedback loops — not just basic automation.

---

## 🧠 What This Demo Shows

* End-to-end **AI workflow orchestration** using n8n
* Practical usage of **LLMs for intent classification and data extraction**
* Clean separation between **business logic** and **AI logic**
* **Evaluation techniques** to make AI outputs reliable
* Workflow patterns used in **production-ready systems**

---

## 🧩 Workflow Overview

High-level flow:

```
Trigger (Email / Form / Webhook)
        ↓
Preprocessing & Normalization
        ↓
LLM Intent Classification
        ↓
Rule-based + AI Evaluation
        ↓
Routing (Technical / General)
        ↓
Customer Acknowledgment (Always Sent)
        ↓
Logging & Feedback Loop
```

---

## 🔧 Features

### ✅ AI Intent Classification

* Uses an LLM to classify incoming messages (e.g. refund, technical issue, general inquiry)
* Returns **structured JSON output** only

### ✅ Department Routing

* Technical issues → Technical team
* General requests → Customer support team

### ✅ Universal Customer Response

* Sends an acknowledgment message to the customer **regardless of intent**
* Prevents duplicate or missed responses

### ✅ Evaluation Layer

* JSON schema validation
* Confidence score thresholds
* Fallback handling for low-confidence outputs

### ✅ Feedback Loop

* Stores results and corrections
* Supports:

  * User feedback
  * Golden test cases
  * Prompt versioning
  * Continuous improvement

---

## 🛠️ Technologies Used

* **n8n** – Workflow orchestration
* **OpenAI / LLMs** – Natural language understanding
* **JavaScript (Function Nodes)** – Data normalization and validation
* **JSON Schema** – Output validation

--- 

## ▶️ How to Use

1. Import the workflow JSON into your n8n instance
2. Configure credentials (Email / OpenAI)
3. Trigger the workflow using:

   * Email
   * Webhook
   * Form submission
4. Observe:

   * Intent classification
   * Routing behavior
   * Customer response
   * Logs and evaluation outputs

---

## 🧪 Evaluation & Reliability

This workflow is designed with **production principles** in mind:

* Deterministic preprocessing
* AI output validation
* Regression safety via golden test cases
* Clear separation of concerns
* Observable and debuggable execution

---

## 🎯 Purpose of This Project

This demo was built to:

* Showcase **hands-on experience with n8n**
* Demonstrate **AI workflow design patterns**
* Serve as a discussion artifact for **technical interviews**
* Act as a foundation for more complex AI agents and automations

---

## 👤 Author

**Aman Varma**


---

## 📌 Notes

This is a demo project intended for learning, experimentation, and discussion.
It can be easily extended to include:

* RAG pipelines
* AI agents
* Human-in-the-loop review
* Advanced monitoring and analytics

---

⭐ If you find this helpful, feel free to star the repo!
