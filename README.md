# 🧠 LearnMate AI — Your Smart Study Companion (Chrome Extension)

![LearnMate AI Banner](./assets/banner.png)

<p align="center">
  <b>LearnMate AI</b> is an open-source Chrome extension that turns any webpage into a personalized learning experience — powered by <b>Chrome’s Built-in AI APIs</b>.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Chrome%20AI-Built--in-blue?logo=googlechrome" alt="Chrome AI Badge">
  <img src="https://img.shields.io/badge/License-MIT-green?logo=open-source-initiative" alt="MIT License">
  <img src="https://img.shields.io/github/stars/your-username/learnmate-ai?style=social" alt="GitHub stars">
  <img src="https://img.shields.io/github/forks/your-username/learnmate-ai?style=social" alt="GitHub forks">
</p>

---

## 🌍 Overview

**LearnMate AI** empowers students and lifelong learners by transforming any webpage or article into an interactive study session.  
With just a click, you can **summarize**, **translate**, or **generate quizzes** — all directly in your browser’s **side panel** using **Chrome’s built-in AI**.

---

## ✨ Features

- 🧠 **Instant Summaries** – Quickly understand articles or lessons using the **Summarizer API**.  
- 🌎 **Translate & Simplify** – Learn in your own language or simplify text via **Translator** and **Language Detector APIs**.  
- 🧩 **Quiz Generator** – Turn summaries into interactive quizzes and flashcards using the **Prompt API**.  
- 💬 **Explain Like a Friend** – Activate “Pidgin Mode” for simple, friendly explanations.  
- ⚡ **Offline-Ready** – Works locally using Chrome’s built-in models, no API keys or internet required.  
- 🔒 **Privacy First** – All processing happens in your browser. No data tracking or cloud dependency.  
- 🤝 **Open Source** – Free for everyone to use, learn from, and improve.

---


## 🧰 Tech Stack

| Category | Tools / APIs |
|-----------|---------------|
| 🧠 AI APIs | Summarizer, Translator, Language Detector, Prompt API |
| ⚙️ Framework | React + Vite |
| 🧭 Extension | Manifest V3 (Side Panel UI) |
| 💾 Storage | IndexedDB |
| 🎨 Styling | TailwindCSS |

---

## 🚀 Installation

### 1. Clone the Repository
```bash
git clone https://github.com/andrewmamus/LearnMateAI.git
cd  LearnMateAI
```
### 2. Install Dependencies
```bash
npm install
```
### 3. Build the Extension
```bash
npm run build
```
### 4. Load in Chrome
Open chrome://extensions/

Enable Developer Mode

Click Load unpacked

Select the /dist folder

Open any webpage → click the LearnMate AI icon → see the side panel open with your smart learning tools 🚀

## 💡 Vision
We believe the future of learning is interactive, AI-assisted, and offline-first.
Our goal is to make knowledge accessible to every learner — even without stable internet.
“Education should not depend on bandwidth.”

## 📜 License
This project is licensed under the MIT License.
You are free to use, modify, and distribute it with proper attribution.

