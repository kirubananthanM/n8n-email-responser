# 🚀 n8n Gmail Automation Workflow

A simple and efficient **email automation workflow** built using **n8n** and **Gmail Trigger**.  
This workflow monitors incoming emails and processes only **recent messages (last 1 hour)** to ensure real-time and optimized automation.

---

## ✨ Features

- ⏱️ Runs automatically every minute  
- 📩 Filters emails from a specific sender  
- 🔍 Uses Gmail search query (`newer_than:1h`)  
- ⚡ Processes only recent emails  
- 🔄 Avoids duplicate and outdated email processing  

---

## 🧠 Problem Solved

By default, Gmail Trigger may fetch older emails, which can lead to:
- ❌ Duplicate processing  
- ❌ Unnecessary workload  
- ❌ Reduced efficiency  

✅ This workflow solves it by adding a **time-based filter**, ensuring only **relevant and recent emails** are handled.

---

## ⚙️ How It Works

1. Gmail Trigger checks for new emails every minute  
2. Applies sender filter  
3. Uses Gmail search query: ### newer_than:1h
4. Passes only recent emails to the workflow  

---

## 📦 How to Use

1. Download or clone this repository  
2. Open your **n8n editor**  
3. Import the provided `.json` workflow file  
4. Connect your **Gmail account (OAuth2)**  
5. Update sender email if needed  
6. Activate the workflow  

---

## 🖼️ Workflow Preview

![Workflow Screenshot](images/workflow.png)

---

## 🛠️ Tech Stack

- n8n (Workflow Automation)
- Gmail API
- JSON-based workflow configuration  

---

## 🌱 Future Improvements

- Add notification system (WhatsApp / Slack)  
- Store emails in database  
- Add AI-based email classification  

---

## 🤝 Contributing

Feel free to fork this repo and improve the workflow!

---

## 📌 Author

**Kirubananthan Mariselvam**

---

## ⭐ Support

If you found this helpful, consider giving a ⭐ to the repo!