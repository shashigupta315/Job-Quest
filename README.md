# 💼 JobQuest  

**JobQuest** is a **modern full-stack job portal application** built for both **candidates** 👩‍💻 and **recruiters** 🧑‍💼. It allows job seekers to discover and apply for opportunities, while recruiters can post, review, and manage applications with ease.  

This project demonstrates **modular backend design**, **secure authentication**, **scalable APIs**, and a **professional user interface** — a true real-world web app.  

---

## 🔗 Live Demo  
🚀 [**Launch JobQuest**](https://job-quest-client.vercel.app/)  

---

## 🖼️ Screenshots  

| Home | Dashboard | Recruiter Panel |  
|------|-----------|-----------------|  
| ![Home Screen](ReadmeImgs/screen-1.png) | ![Application Dashboard](ReadmeImgs/screen-2.png) | ![Recruiter Panel](ReadmeImgs/screen-3.png) |  

---

## ✨ Key Features  

### 👩‍💼 For Candidates  
- 🔍 Browse and filter job listings  
- 📝 Apply directly to jobs  
- 📊 Track the status of applications in real-time  
- 💾 Securely store session data with **Redux Persist**  

### 🧑‍💼 For Recruiters  
- ➕ Post new job opportunities  
- ❌ Delete outdated job postings  
- 🔄 Update and manage candidate application statuses  
- 📈 View applications in an organized dashboard  

### 🌟 Additional Highlights  
- 🔐 **JWT-based Authentication** with role-based access  
- ⚡ Optimized **REST APIs** for smooth frontend-backend communication  
- 🎨 Clean, responsive UI with **TailwindCSS**  
- 💾 Scalable backend using **Spring Boot & MongoDB**  
- 🔄 State management with **Redux Toolkit**  

---

## ⚙️ Tech Stack  

### 🔹 Frontend  
- ⚛️ React (Vite)  
- 🎨 TailwindCSS  
- 🔄 Redux Toolkit + Redux Persist  
- 🌐 Axios  

### 🔹 Backend  
- ☕ Java Spring Boot  
- 🔐 Spring Security (JWT Auth)  
- 🗄️ MongoDB (Spring Data)  
- 🛠️ Maven  

---

## 📂 Project Structure  

```bash
/jobquestbackend
├── controller/
├── service/
├── model/
├── repository/
├── config/
└── JobQuestApplication.java

/jobquestfrontend
├── components/
├── pages/
├── redux/
├── utils/
└── App.jsx
