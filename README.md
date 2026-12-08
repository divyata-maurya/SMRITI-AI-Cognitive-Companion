<<<<<<< HEAD

# 🧠 SMRITI — AI-Powered Cognitive Companion

<p align="center">
  <strong>Remember. Engage. Connect.</strong>
</p>

<p align="center">
  A personalized cognitive support platform designed to encourage memory engagement, meaningful connections, and everyday well-being through interactive activities and intelligent caregiver insights.
</p>

---

## 📌 About the Project

**SMRITI** is an AI-powered cognitive companion designed to support elderly individuals and help caregivers stay connected with their daily activities, memories, and progress.

The platform provides a simple and accessible environment where elders can participate in cognitive activities, preserve meaningful memories, receive reminders, and interact through voice assistance.

It also provides caregivers with activity tracking, performance insights, mood updates, and personalized recommendations.

SMRITI focuses on making memory support more engaging, accessible, and family-oriented.

## 🎯 Objectives

- Encourage regular cognitive engagement through interactive activities.
- Preserve meaningful personal and family memories.
- Provide caregivers with useful activity insights.
- Support personalized recommendations based on activity history.
- Make technology accessible through simple interfaces and voice interaction.
- Maintain private family profiles and account-based access.

---

## ✨ Key Features

### 👴 1. Elder Mode
- Dedicated interface designed for elderly users.
- Simple navigation and accessible interactions.
- Cognitive activities and memory exercises.
- Personal memory access.
- Mood check-ins and reminders.

### 👨‍👩‍👧 2. Caregiver Mode
- Dedicated caregiver dashboard.
- Monitor cognitive activity performance.
- View activity history and progress.
- Access weekly summaries and insights.
- Receive adaptive activity recommendations.

### 🧠 3. Cognitive Activities
- Interactive memory-based activities.
- Memory quiz.
- Focus and engagement activities.
- Game performance tracking.
- Adaptive difficulty and activity recommendations.

### 💝 4. Personal Memory Vault
- Save meaningful personal memories.
- Organize memories by categories.
- Add stories, people, places, and events.
- Attach photos and audio to memories.
- Search and manage saved memories.
- Connect related memories.

### 😊 5. Mood Tracking
- Record daily mood check-ins.
- View the latest mood information.
- Use mood information as an input for personalized activity recommendations.

### 🔔 6. Reminders & Daily Routine
- Reminder management.
- Daily routine support.
- Reminder alerts.
- Organized daily engagement.

### 🤖 7. Adaptive Recommendation Engine
- Analyzes recent cognitive activity results.
- Considers scores and accuracy.
- Generates rule-based personalized recommendations.
- Uses saved memories as contextual activity cues.
- Suggests gentler memory-based activities when appropriate.

### 🔐 8. Authentication & Family Profiles
- User registration and login.
- Secure password hashing.
- Session-based authentication.
- Private family profiles.
- Profile ownership verification.
- Logout functionality.

### 🎙️ 9. Voice Assistance
- Voice interaction support through the frontend voice module.
- Designed to make interaction more accessible.

---

## 🛠️ Technology Stack

### Frontend
- HTML5
- CSS3
- JavaScript

### Backend
- Python
- FastAPI
- Pydantic
- Uvicorn

### Database
- SQLite

### Additional Technologies
- REST API
- Cookie-based session authentication
- Adaptive recommendation logic
- File uploads
- Git & GitHub

### Cloud Infrastructure (AWS Architecture)

The project's documented cloud architecture includes:

- **Amazon EC2:** Backend application hosting.
- **Amazon EBS:** Persistent storage.
- **Amazon S3:** Media and backup storage.
- **AWS IAM:** Identity and access management.
- **Amazon VPC:** Network isolation and security.

---

## 🏗️ Project Architecture

```text
                 SMRITI PLATFORM
                       |
          +------------+------------+
          |                         |
       FRONTEND                  BACKEND
          |                         |
    HTML / CSS / JS              FastAPI
          |                         |
          |             +-----------+-----------+
          |             |           |           |
          |         Auth API   AI Engine   Insights
          |             |           |           |
          |             +-----------+-----------+
          |                         |
          |                     SQLite DB
          |                         |
          +-------------------------+
                       |
               User Interaction
                       |
          +------------+------------+
          |                         |
       Elder Mode              Caregiver Mode
```

---

## 📂 Project Structure

```text
Smriti_Project/
│
├── backend/
│   ├── main.py
│   ├── ai_engine.py
│   ├── auth.py
│   ├── database.py
│   ├── insights.py
│   ├── models.py
│   ├── smriti.db
│   └── uploads/
│
├── frontend/
│   ├── index.html
│   ├── business.html
│   ├── elder.html
│   ├── elder.css
│   ├── elder.js
│   ├── caregiver.html
│   ├── caregiver.css
│   ├── caregiver.js
│   ├── memory.html
│   ├── memory.css
│   ├── memory.js
│   ├── memory-vault.html
│   ├── memory-vault.css
│   ├── memory-vault.js
│   ├── memory-quiz.html
│   ├── memory-quiz.js
│   ├── focus.html
│   ├── focus.css
│   ├── focus.js
│   ├── reminders.html
│   ├── reminders.css
│   ├── reminders.js
│   ├── routine.css
│   ├── routine.js
│   ├── progress.css
│   ├── progress.js
│   ├── voice.js
│   ├── auth.js
│   ├── app.js
│   ├── nav.js
│   ├── i18n.js
│   ├── forecast.js
│   ├── help.html
│   ├── help.css
│   └── help.js
│
├── requirements.txt
├── .gitignore
└── README.md
```

---

## ⚙️ Installation & Setup

Follow these steps to run SMRITI locally.

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR-USERNAME/YOUR-REPOSITORY.git
```

### 2. Navigate to the Project Directory

```bash
cd Smriti_Project
```

### 3. Create a Virtual Environment

```bash
python -m venv .venv
```

### 4. Activate the Virtual Environment

**Windows:**

```bash
.venv\Scripts\activate
```

**Mac/Linux:**

```bash
source .venv/bin/activate
```

### 5. Install Dependencies

```bash
pip install -r requirements.txt
```

### 6. Start the Backend Server

Run this command from the project root directory:

```bash
uvicorn backend.main:app --reload
```

The backend will start at:

```text
http://127.0.0.1:8000
```

### 7. Open the Frontend

Open a second terminal and run:

```bash
python -m http.server 8001 --directory frontend
```

Now open the application at:

```text
http://127.0.0.1:8001
```

### 8. Access API Documentation

FastAPI automatically provides interactive API documentation.

```text
http://127.0.0.1:8000/docs
```

---

## 🔗 API Modules

| Module | Description |
|---|---|
| Authentication API | Registration, login and logout |
| Profile API | Family profile management |
| Cognitive Activity API | Game result submission |
| History API | Cognitive activity history |
| Summary API | Performance summaries |
| Trend API | Performance trends |
| Adaptive API | Personalized recommendations |
| Memory API | Personal memory management |
| Mood API | Mood tracking |
| Health API | Backend health status |

---

## 🔒 Security & Privacy

SMRITI incorporates several security mechanisms:

- Password hashing for user authentication.
- Session-based authentication using HTTP-only cookies.
- Private family profile access.
- Ownership verification before accessing profile data.
- Input validation using Pydantic.
- Environment-based configuration can be used for deployment.

**Note:** Production deployment should additionally configure HTTPS, secure cookies, restricted CORS origins, and appropriate cloud permissions.

---

## 🚀 Future Enhancements

- Advanced AI-powered memory assistance.
- More personalized cognitive activities.
- Enhanced caregiver analytics dashboard.
- Improved voice-based interaction.
- Multilingual accessibility.
- Mobile application support.
- Expanded cloud infrastructure integration.
- More advanced memory association and recommendation capabilities.

---

## 💡 Project Vision

SMRITI aims to bring technology and human connection together.

It is designed not just as a cognitive activity platform, but as a companion that encourages people to revisit memories, stay engaged, and maintain meaningful connections with their loved ones.

**Because every memory matters. ❤️**

---

## 👩‍💻 Developer

**Project Name:** SMRITI — AI-Powered Cognitive Companion

**Category:** AI / Healthcare Technology / Web Development

**Repository:** GitHub

---

<p align="center">
  Made with ❤️ for meaningful memories and better connections.
</p>
=======
## Cloud Infrastructure

SMRITI is deployed using Amazon Web Services (AWS) to ensure reliability, scalability, and secure access to user data.

### AWS Services Utilized

- **Amazon EC2** for hosting the backend services and APIs.
- **Amazon EBS** for persistent application and database storage.
- **Amazon S3** for storing memory-related media, including photos and audio files.
- **AWS IAM** for secure resource access and permission management.
- **Amazon VPC** for creating an isolated and protected network environment.

### AWS Benefits

- Scalable cloud deployment
- Secure storage and access management
- Reliable data persistence
- Media storage and backup capabilities
- Network-level security and resource isolation

## Core Features

### Elder Experience
- Cognitive training activities
- Personalized memory reminders
- Mood tracking
- Voice-guided assistance
- Memory Vault management
- Adaptive activity recommendations

### Caregiver Experience
- Activity monitoring dashboard
- Weekly summaries and insights
- Memory engagement analytics
- Trend-based observations
- Progress tracking

### Accessibility
- Hindi and English language support
- Speech recognition commands
- Text-to-speech guidance
- User-friendly interface designed for elderly users
>>>>>>> dc82c2f0d7f18306bf49be0c886865e4b732cad0
