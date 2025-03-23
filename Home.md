# 📝 CodeQuad Wiki

## 📌 Introduction
Welcome to the **CodeQuad Wiki**! 🚀

CodeQuad is a powerful and feature-rich web development ecosystem designed to streamline project management, enhance collaboration, and improve the development workflow. 

### 🔹 **Key Features:**
- JIRA-style Task Management System
- Integrated Version Control Facility
- AI-powered Code Reviewer (Google Gemini API)
- Code Language Converter with Syntax Highlighting
- Audio Summary for Code Changes (TTS)
- Role-Based Access Control System
- Interactive Flowchart & UI Functionalities

### 🔹 **Tech Stack:**
- **Frontend:** React, TypeScript (TSX)
- **Backend:** Node.js, Express.js
- **Database:** MongoDB
- **Hosting:** Vercel (Frontend), Custom Backend Hosting

---

## 🚀 Getting Started
### **Installation**
#### Prerequisites:
- Node.js & npm installed
- MongoDB setup

#### **Setup Instructions:**
```bash
# Clone the repository
git clone https://github.com/your-repo/codequad.git

# Navigate to the project directory
cd codequad

# Install dependencies
npm install

# Start the backend server
npm run server

# Start the frontend
npm run dev
```

#### **Deployment**
Follow the [Deployment Guide](#) for detailed instructions on hosting CodeQuad.

---

## 🎯 Features & Modules
### ✅ **JIRA-Style Task Management**
- Drag & drop tasks between stages
- Assign roles and permissions

### ✅ **Version Control Facility**
- Integrated repository management
- Commit history tracking

### ✅ **AI Code Reviewer**
- Uses Google Gemini API for intelligent code analysis
- Provides suggestions and optimizations

### ✅ **Code Language Converter**
- Converts code between different languages
- Syntax highlighting & auto-formatting

### ✅ **Audio Summary for Code Changes**
- Uses Coqui TTS for on-demand audio summaries
- Play button for listening to changes

### ✅ **Role-Based Access Control**
- Multiple user roles: Developer, Project Head, Reviewer, Admin
- Fine-grained permissions for each role

### ✅ **Interactive Flowchart UI**
- File structure visualization
- Chat, Task Board, API Generator, and more

---

## 🤝 Contributing
### **Guidelines:**
- Fork the repository and create a new branch for each feature.
- Follow the coding standards outlined in [Contributing.md](#).
- Submit a pull request with clear commit messages.

### **Code Structure:**
```plaintext
/codequad
│── /frontend (React - TSX)
│── /backend (Node.js - Express)
│── /docs (Wiki & Documentation)
│── .gitignore
│── README.md
```

---

## 📚 API Reference
### **Backend Endpoints:**
| Endpoint  | Method | Description |
|-----------|--------|-------------|
| `/api/tasks` | GET | Fetch all tasks |
| `/api/review` | POST | Submit code for AI review |
| `/api/convert` | POST | Convert code between languages |

For a full API reference, check [API Documentation](#).

---

## ❓ FAQ & Troubleshooting
### **Common Issues:**
1. **Server Not Starting:** Check if MongoDB is running and `.env` is configured.
2. **Frontend Not Loading:** Ensure dependencies are installed properly.
3. **AI Reviewer Not Working:** Verify Google Gemini API key is valid.

---

📢 **Need Help?** Join our community discussions or raise an issue in the repository! 🎯
