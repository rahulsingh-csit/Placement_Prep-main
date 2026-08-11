# 🎯 My Placement Workspace

**My Placement Workspace** is a React + TypeScript web application designed to help students organize their complete placement preparation in one place.

Instead of managing coding profiles, DSA resources, notes, projects, interview experiences, company preparation, and HR questions across different platforms, this application provides a **single centralized workspace**.

## 🚀 Features

* 📊 **Dashboard** – Overview of saved preparation resources
* 💻 **Coding Profiles** – Manage LeetCode, GFG, GitHub and other profiles
* 📚 **DSA Resources** – Store important PDFs, links and study material
* 📖 **Subject Notes** – Organize DBMS, OS, CN, Java, SQL and other topics
* 🏢 **Interview Experiences** – Record company-wise rounds, questions and results
* 🛠️ **Projects** – Store project details, tech stack, GitHub/live links and interview Q&A
* 📄 **Resume** – Manage resume-related resources
* 🏢 **Company Prep** – Maintain company-specific preparation notes
* ❓ **HR & Technical Q&A** – Store frequently asked interview questions and answers
* 🌙 **Theme Toggle** – Light/dark mode support
* 📱 **Responsive UI** – Works across desktop and mobile devices
* 💾 **Persistent Data** – Uses browser `localStorage` to save user data

## 🛠️ Tech Stack

* **React.js**
* **TypeScript**
* **Vite**
* **Tailwind CSS**
* **React Router**
* **localStorage**

## 🏗️ Architecture

The application follows a modular component-based architecture.

```text
App
├── Dashboard
├── Coding Profiles
├── DSA Resources
├── Subject Notes
├── Interview Experiences
├── Projects
├── Resume
├── Company Prep
└── HR & Technical Q&A
```

TypeScript interfaces are used for structured data models such as:

```text
CodingProfile
PDFResource
InterviewExperience
Project
HRQuestion
CompanyPrep
```

A reusable `localStorage` hook is used to persist data even after refreshing the application.

## ⚙️ Getting Started

```bash
git clone < https://github.com/rahulsingh-csit/Placement_Prep-main >
cd Placement_Prep-main
npm install
npm run dev
```

For production:

```bash
npm run build
```

## 🎯 Problem It Solves

Students often keep placement preparation material scattered across coding platforms, PDFs, notes, GitHub, bookmarks, and documents.

**My Placement Workspace brings these resources together into one organized platform**, making preparation easier and more structured.

## 🔮 Future Improvements

* 🔐 User authentication
* 🗄️ Backend & database
* 🤖 AI-powered mock interviews
* 📊 Preparation analytics
* 📤 PDF/export functionality
* ☁️ Cloud synchronization

## 👨‍💻 Author

**Rahul Singh**
MCA | National Institute of Technology, Raipur

---

⭐ If you find this project useful, consider giving it a star!
