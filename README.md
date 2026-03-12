# AI Interview Platform

AI Interview Platform is a full-stack web application that simulates a technical interview experience using artificial intelligence. The system presents interview questions, records candidate responses, evaluates answers using an AI model, and provides feedback through a dashboard.

The project demonstrates how AI services can be integrated into modern web applications to automate parts of the interview process and help users practice technical interviews in an interactive environment.

---

## Project Overview

The application allows users to participate in a simulated interview session where questions are presented one at a time. Each question has a timer, and candidates can either submit their answer or skip the question.

After the interview is completed, the system evaluates responses using an AI model and generates a score along with feedback. Interview sessions are stored so users can review their performance later through the dashboard.

This project focuses on combining **AI-powered evaluation with a real-time interview interface** built using modern full-stack technologies.

---

## Features

• Interactive interview interface 

• AI-generated interview questions

• Timer-based response system

• Ability to submit or skip questions

• Automated answer evaluation using AI

• Interview score and feedback generation

• Dashboard displaying interview results

• Session history with option to review or delete records

---

## Tech Stack

### Frontend

* React
* Vite
* Tailwind CSS
* Ant Design

### Backend

* Node.js
* Express

### AI Integration

* Google Gemini API

### Other Technologies

* REST APIs
* Session-based state handling
* Environment variable configuration

---

## Project Structure

```
ai-interview-platform
│
├── backend
│   ├── server.js
│   ├── package.json
│   └── data / API logic
│
├── frontend
│   ├── src
│   │   ├── components
│   │   ├── pages
│   │   └── api.js
│   ├── package.json
│   ├── tailwind.config.js
│   └── vite.config.js
│
├── .gitignore
└── README.md
```

---

## Interview Workflow

1. User starts an interview session.
2. The backend generates interview questions using the AI model.
3. Questions are presented one at a time with a timer.
4. The user submits an answer or skips the question.
5. Responses are evaluated using AI.
6. A score and feedback summary are generated.
7. The results are saved and displayed in the dashboard.

---

## Running the Project Locally

### Clone the Repository

```
git clone https://github.com/YOUR-USERNAME/ai-interview-platform.git
cd ai-interview-platform
```

---

### Backend Setup

```
cd backend
npm install
```

Create a `.env` file inside the backend directory:

```
GEMINI_API_KEY=your_gemini_api_key
PORT=4000
```

Start the backend server:

```
node server.js
```

---

### Frontend Setup

```
cd ../frontend
npm install
npm run dev
```

Open the application in your browser:

```
http://localhost:5173
```

---

## Screenshots


* Interview start page
  <img width="1920" height="912" alt="1" src="https://github.com/user-attachments/assets/caac06ec-d8a5-41f4-8aa5-fd56c9b9f81b" />

* Resume information page
  <img width="1920" height="904" alt="2" src="https://github.com/user-attachments/assets/ae31fe1d-9be6-49af-8622-e157d07a7f0c" />

* Interview question interface
  <img width="1920" height="921" alt="4" src="https://github.com/user-attachments/assets/494ccccd-0c56-4069-921b-37cd15cb2cd2" />

  
  
* Dashboard with interview results
  <img width="1920" height="907" alt="5 (2)" src="https://github.com/user-attachments/assets/ddcb3385-e05d-428f-a05d-90e72dc6e075" />

* AI feedback or scoring view
  <img width="1920" height="832" alt="6" src="https://github.com/user-attachments/assets/b77341ec-300a-401c-9025-a2c04b37d713" />


---

## Possible Future Improvements

* Support for multiple interview domains (frontend, backend, algorithms)
* User authentication and profile management
* Persistent database storage for interview sessions
* More detailed AI feedback and scoring metrics
* Exportable interview reports

---

## Author

Sushrusha Palla
GitHub: https://github.com/sushrusha07

This project was built as part of learning full-stack development and exploring how AI models can be integrated into web applications.

---

## License

This project is available for educational and demonstration purposes.
