<p align="center">
  <img src="https://img.shields.io/badge/C%23-512BD4?style=for-the-badge&logo=dotnet&logoColor=white" />
  <img src="https://img.shields.io/badge/ASP.NET_Core_MVC-512BD4?style=for-the-badge&logo=dotnet&logoColor=white" />
  <img src="https://img.shields.io/badge/SQL_Server-CC2927?style=for-the-badge&logo=microsoftsqlserver&logoColor=white" />
  <img src="https://img.shields.io/badge/Bootstrap_5-7952B3?style=for-the-badge&logo=bootstrap&logoColor=white" />
  <img src="https://img.shields.io/badge/Chart.js-FF6384?style=for-the-badge&logo=chartdotjs&logoColor=white" />
</p>

# 🎓 SkillUp – Freelance Skills Academy

A full-stack web application built with **C#** and **ASP.NET Core MVC** that teaches practical freelancing skills through **courses, video lessons, quizzes, practice projects and certificates**, with an **admin dashboard** for managing everything.

> Learn · Practice · Freelance — built for students, graduates and women across Pakistan.

---

## 📂 Project Repository

```text
SkillUp
├── SkillUp.sln                 # Visual Studio solution
└── SkillUp
    ├── Controllers             # Handles requests: Home, Account, Courses, Quiz, Practice,
    │                           # Dashboard, Certificate, Admin
    ├── Models                  # Database tables: Course, Lesson, Enrollment, LessonProgress,
    │                           # QuizQuestion, QuizAttempt, PracticeBrief, Submission, ApplicationUser
    ├── Data                    # ApplicationDbContext (EF Core) + DbSeeder (sample data)
    ├── Services                # LearningService: progress, quiz results, certificate rules
    ├── ViewModels              # Data passed from controllers to views
    ├── Views                   # Razor pages (.cshtml) styled with Bootstrap 5
    ├── wwwroot
    │   └── css                 # site.css (SkillUp theme colours)
    ├── appsettings.json        # Database connection string & app settings
    └── Program.cs              # App startup, Identity, roles & database seeding
```
---

## 🛠️ Tech Stack

| Layer | Technologies |
| :--- | :--- |
| `Language` | <img src="https://img.shields.io/badge/C%23-512BD4?style=for-the-badge&logo=dotnet&logoColor=white" /> |
| `Framework` | <img src="https://img.shields.io/badge/ASP.NET_Core_8_MVC-512BD4?style=for-the-badge&logo=dotnet&logoColor=white" /> |
| `Database` | <img src="https://img.shields.io/badge/SQL_Server_LocalDB-CC2927?style=for-the-badge&logo=microsoftsqlserver&logoColor=white" /> |
| `ORM` | <img src="https://img.shields.io/badge/Entity_Framework_Core-512BD4?style=for-the-badge&logo=dotnet&logoColor=white" /> |
| `Authentication` | <img src="https://img.shields.io/badge/ASP.NET_Core_Identity-512BD4?style=for-the-badge&logo=dotnet&logoColor=white" /> |
| `Frontend` | <img src="https://img.shields.io/badge/Razor_Views-512BD4?style=for-the-badge&logo=dotnet&logoColor=white" /> <img src="https://img.shields.io/badge/Bootstrap_5-7952B3?style=for-the-badge&logo=bootstrap&logoColor=white" /> <img src="https://img.shields.io/badge/Bootstrap_Icons-7952B3?style=for-the-badge&logo=bootstrap&logoColor=white" /> |
| `Charts` | <img src="https://img.shields.io/badge/Chart.js-FF6384?style=for-the-badge&logo=chartdotjs&logoColor=white" /> |
| `IDE` | <img src="https://img.shields.io/badge/Visual_Studio_2022-5C2D91?style=for-the-badge&logo=visualstudio&logoColor=white" /> |

---

## 🚀 Features

### 👨‍🎓 Student
* **Register & Login:** Create an account with name, email and city (secure password hashing with Identity).
* **Browse Courses:** Filter courses by category and see fee, duration and lessons.
* **Enroll in Courses:** Enroll with one click and track progress on every course.
* **Video Lessons:** Watch YouTube-embedded lessons with notes and mark each lesson complete.
* **Quizzes:** Take a multiple-choice quiz with instant marking and answer review (pass mark **60%**).
* **Practice Projects:** Open mock client briefs, submit a link to your work and get mentor feedback with a score out of 10.
* **My Learning Dashboard:** See courses, progress, quiz scores, certificates and submissions in one place.
* **Certificates:** Unlock a printable certificate after finishing all lessons and passing the quiz.

### 🛡️ Admin
* **Dashboard:** Totals for students, enrollments, fees, lessons completed and quiz scores.
* **Charts:** Enrollments per course and new students in the last 7 days (Chart.js).
* **Students:** List of all students with courses, lessons completed and submissions.
* **Practice Reviews:** Review student work and give feedback and a score.
* **Course Management:** Create courses; add or delete lessons, quiz questions and practice briefs.

---

## 🔌 Main Pages & Routes

### 1. Public Pages
| Page | Route | Description |
| :--- | :--- | :--- |
| Home | `GET /` | Landing page with steps and featured courses |
| Courses | `GET /Courses` | All courses, filter with `?category=Design` |
| Course Details | `GET /Courses/Details/{id}` | Course info, lessons, quiz and enroll button |
| Register | `GET/POST /Account/Register` | Create a student account |
| Login | `GET/POST /Account/Login` | Login for students and admin |

---

### 2. Student Pages (login required)
| Page | Route | Description |
| :--- | :--- | :--- |
| Enroll | `POST /Courses/Enroll/{id}` | Enroll in a course |
| Lesson | `GET /Courses/Lesson/{id}` | Watch a lesson and mark it complete |
| Quiz | `GET/POST /Quiz/Take/{courseId}` | Take the course quiz and see results |
| Practice Projects | `GET /Practice` | All mock client briefs |
| Practice Brief | `GET/POST /Practice/Brief/{id}` | Read a brief and submit work |
| My Submissions | `GET /Practice/MySubmissions` | Submitted work and mentor feedback |
| My Learning | `GET /Dashboard` | Student dashboard |
| Certificate | `GET /Certificate/Show/{courseId}` | Printable certificate |

---

### 3. Admin Pages (Admin role only)
| Page | Route | Description |
| :--- | :--- | :--- |
| Dashboard | `GET /Admin` | Stats and charts |
| Students | `GET /Admin/Students` | All registered students |
| Reviews | `GET /Admin/Submissions` | Pending and reviewed practice work |
| Review Work | `GET/POST /Admin/Review/{id}` | Give feedback and score |
| Courses | `GET /Admin/Courses` | All courses |
| New Course | `GET/POST /Admin/CreateCourse` | Create a course |
| Manage Course | `GET /Admin/ManageCourse/{id}` | Add lessons, quiz questions and briefs |

---

## 🗄️ Database Models

| Model | Purpose |
| :--- | :--- |
| `ApplicationUser` | Student/Admin account (extends IdentityUser with FullName, City, JoinedOn) |
| `Course` | Title, category, description, duration, fee, icon and colour |
| `Lesson` | Lesson title, content, YouTube link and minutes |
| `Enrollment` | Which student is enrolled in which course |
| `LessonProgress` | Lessons a student has completed |
| `QuizQuestion` | MCQ with four options and the correct answer |
| `QuizAttempt` | A student's quiz score |
| `PracticeBrief` | Mock client task for practice |
| `Submission` | Student's submitted work, mentor feedback and score |

---

## ⚙️ Getting Started

### Requirements
* **Visual Studio 2022** (17.8 or newer) with the **ASP.NET and web development** workload
* **SQL Server Express LocalDB** (comes with the workload)

### Run the project
```bash
# 1. Clone the repository
git clone https://github.com/<your-username>/SkillUp.git

# 2. Open SkillUp.sln in Visual Studio 2022

# 3. Wait for NuGet packages to restore, then press F5
```

On the first run the app **creates the `SkillUpDb` database automatically** and adds 5 sample courses with lessons, quizzes and practice briefs.

### 🔑 Demo Accounts
| Role | Email | Password |
| :--- | :--- | :--- |
| Admin | `admin@skillup.pk` | `Admin@123` |
| Student | `student@skillup.pk` | `Student@123` |

---

## 📚 Sample Courses
* 🎨 Graphic Design for Freelancers
* 💻 Web Development Basics
* 🎬 Video Editing for Social Media
* 📢 Digital Marketing Essentials
* 🧑‍💼 Fiverr & Upwork Profile Mastery

---

## 👥 Team

| Name | Registration No. |
| :--- | :--- |
| Muhammad Saqib | 2480110 |
| Ali Jan | 2480103 |
| Zarnain | 2480123 |

**BSSE – 5A** · Software Engineering Department, SZABIST University Larkana
Entrepreneurship Fair Project
