# QuizCraft
QuizCraft is a web-based quiz management system that allow students to register, log in , explore different topics, attempt quizzes and view their results.


## 1. Project Overview

QuizCraft is a web-based programming quiz platform designed to help students practice and improve their knowledge of HTML, CSS, and JavaScript.

Users can create accounts, log in, attempt quizzes, view their results, track their quiz history, and earn achievement badges.

The application uses HTML, CSS, Bootstrap, and JavaScript for the frontend, PHP for backend processing, and PostgreSQL for database management.

## 2. Technologies Used

**Frontend**
- HTML5
- CSS3
- Bootstrap 5
- JavaScript

**Backend**
- PHP
- PostgreSQL

**Development Tools**
- Visual Studio Code
- XAMPP (Apache)
- pgAdmin 4

## 3. Project Features

- User registration and login
- Password hashing
- Session-based authentication
- Three programming topics: HTML, CSS, and JavaScript
- Multiple subtopics under each topic
- Random quiz questions
- Multiple-choice questions with instant feedback
- Quiz results and answer explanations
- Quiz history stored in PostgreSQL
- Dashboard statistics
- Achievement badges
- Separate quiz history for each user
- Logout functionality

## 4. Project Structure

```text
QuizCraft/
│
├── backend/
│   ├── check_session.php
│   ├── config.example.php
│   ├── db.php
│   ├── get_history.php
│   ├── get_questions.php
│   ├── get_subtopics.php
│   ├── get_topics.php
│   ├── login.php
│   ├── logout.php
│   ├── register.php
│   └── save_attempt.php
│
└── Frontend/
    ├── index.html
    ├── login.html
    ├── register.html
    ├── topics.html
    ├── quiz.html
    ├── results.html
    ├── history.html
    ├── data.js
    ├── script.js
    ├── style.css
    └── README.md
```

## 5. Database

Database Name: `quizcraft`

Database Management System: PostgreSQL

The database contains the following tables:

1. users
2. topics
3. subtopics
4. questions
5. attempts
6. attempt_answers
7. badges
8. user_badges

The database stores user accounts, quiz questions, topics, subtopics, quiz attempts, and achievement-related information.

## 6. Installation and Setup

### Step 1: Install Requirements

Install the following:
- XAMPP
- PostgreSQL
- pgAdmin 4
- Visual Studio Code

### Step 2: Place the Project

Copy the QuizCraft project folder into:

`C:\xampp\htdocs\`

### Step 3: Configure PostgreSQL

1. Open pgAdmin 4.
2. Create a database named `quizcraft`.
3. Import or execute the required database tables and sample data.
4. Ensure PostgreSQL is running.

### Step 4: Configure Database Connection

1. Open the `backend` folder.
2. Copy `config.example.php`.
3. Rename the copy to `config.php`.
4. Enter your PostgreSQL username and password.

Make sure the PHP PostgreSQL extension (`pgsql`) is enabled.

### Step 5: Start Apache

1. Open XAMPP Control Panel.
2. Start Apache.

PostgreSQL should also be running.

### Step 6: Run the Website

Open the following URL in your browser:

`http://localhost/QuizCraft/Frontend/index.html`

## 7. How to Use

1. Open the website.
2. Register a new account.
3. Log in using your credentials.
4. Select a programming topic.
5. Choose a subtopic.
6. Start the quiz.
7. Answer the multiple-choice questions.
8. View your final score and answer explanations.
9. Visit the History page to review previous attempts.
10. Track your progress through dashboard statistics and badges.

## 8. Conclusion

QuizCraft provides an interactive learning environment where students can practice programming concepts and monitor their progress.

The combination of frontend technologies, PHP, and PostgreSQL provides a structured system for user authentication, quiz management, and progress tracking.
