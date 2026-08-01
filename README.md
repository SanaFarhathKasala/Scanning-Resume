# AI Resume Screening System

An AI-powered web application built with **Java (Spring Boot)** and **MySQL/H2** that extracts resume content from PDF files, matches candidate skills with job descriptions using TF-IDF and Cosine Similarity, and ranks applicants through an interactive, glassmorphic dashboard.

---

## 🌟 Key Features

- **Recruiter Authentication**: Secure session-based registration and login system with SHA-256 password hashing.
- **Job Description Management**: Create job descriptions with titles, details, and required technical tags.
- **Bulk PDF Upload**: Upload multiple candidate PDF resumes simultaneously.
- **Automated Text Extraction**: Integrates **Apache PDFBox** to extract text content dynamically from uploaded resumes.
- **NLP Metadata Parsing**: Employs Regex and text heuristics to auto-extract Candidate Name, Email, and Phone number.
- **Smart Ranking Engine**:
  - **Skill Overlap Analysis**: Matches resume text against a pre-loaded dictionary of 100+ technical terms, calculating matched vs. missing skills.
  - **Cosine Similarity (TF-IDF)**: Calculates syntactic alignment between the job specifications and candidate profile text.
  - **Weighted Match Score**: Combines Skill Match % (60% weight) and Cosine Similarity (40% weight) to generate a score between 0% and 100%.
- **Interactive Rankings Dashboard**: Order candidates by match score, highlight matched/missing skills, update application status (Shortlisted/Rejected), and download ranked results as a UTF-8 CSV report.

---

## 🛠️ Tech Stack

- **Backend**: Java 17+, Spring Boot 3.x, Spring Data JPA
- **Database**: H2 (In-memory default) / MySQL 8.0 (Configurable)
- **Frontend**: HTML5, Thymeleaf, Custom Vanilla CSS (Dark Glassmorphic UI), Bootstrap 5, Bootstrap Icons
- **PDF Extraction**: Apache PDFBox 3.0.2
- **Build Tool**: Maven Wrapper (included)

---

## 📂 Project Structure

```
AI-Resume-Screening-System/
│
├── src/
│   ├── main/
│   │   ├── java/com/resume/screening/
│   │   │   ├── config/          # Web configurations & interceptors
│   │   │   ├── controller/      # Auth, Dashboard, Job, and Matching controllers
│   │   │   ├── model/           # JPA Entities (Recruiter, Job, Resume, CandidateMatch)
│   │   │   ├── repository/      # Repository interfaces for database access
│   │   │   ├── service/         # Core logic (PDF parsing, TF-IDF matching, Auth)
│   │   │   └── utils/           # Name/email/phone parsing heuristics & test generator
│   │   │
│   │   └── resources/
│   │       ├── static/css/      # Custom glassmorphism stylesheets
│   │       ├── templates/       # Thymeleaf views (Login, Signup, Dashboard, Results, etc.)
│   │       ├── application.properties         # Global application configurations
│   │       ├── application-h2.properties      # In-memory H2 profile settings
│   │       └── application-mysql.properties   # MySQL profile settings
│   │
│   └── test/                    # JUnit tests
│
├── test-resumes/                # Auto-generated mock resume PDFs
├── uploads/                     # Upload directory for candidate resumes
├── pom.xml                      # Maven project dependencies configuration
└── README.md                    # Project documentation
```

---

## ⚙️ Setup & Installation

### 1. Prerequisites
- **Java JDK 17** or higher installed.
- **Maven** (optional, Maven Wrapper `mvnw.cmd` is bundled).
- **MySQL Server** (optional, H2 in-memory is default).

### 2. Clone the Repository
```bash
git clone https://github.com/SanaFarhathKasala/Scanning-Resume.git
cd Scanning-Resume
```

### 3. Database Configuration
By default, the application is set to run on the **H2 database profile** (`active=h2` in `application.properties`). This requires zero setup and is ideal for quick testing.

To switch to **MySQL**:
1. Open [application.properties](src/main/resources/application.properties) and change:
   ```properties
   spring.profiles.active=mysql
   ```
2. Open [application-mysql.properties](src/main/resources/application-mysql.properties) and configure your MySQL server credentials:
   ```properties
   spring.datasource.username=root
   spring.datasource.password=your_mysql_password
   ```
   *Note: The database `resume_screening_db` will be auto-created if it does not exist.*

---

## 🚀 Running the Application

### 1. Generate Mock Resumes for Testing
We have included a mock resume generator to create sample candidate PDFs (Alice - Java, Bob - Frontend, Charlie - Python) inside the `test-resumes/` directory:
```bash
.\mvnw.cmd exec:java "-Dexec.mainClass=com.resume.screening.utils.ResumeGenerator"
```

### 2. Start the Server
Run the application using the Maven Wrapper:
```bash
.\mvnw.cmd spring-boot:run
```
The server will start on port `8080` (http://localhost:8080).

### 3. Log In
On startup, a default recruiter profile is automatically initialized in the database:
- **Username**: `recruiter`
- **Password**: `admin123`

---

## 🖥️ Screen Demonstrations

### 1. Dashboard View
Displays key recruiting stats and active job listings.
![Dashboard](screenshots/dashboard.png)

### 2. Candidate Rankings
Displays processed candidates, match percentages, matching/missing skills, and shortlisting actions.
![Rankings](screenshots/rankings.png)

---

## 🧠 Core Screening Algorithm

1. **Text Normalization**: Stop-words are filtered, punctuation is cleaned, and text is tokenized into word frequency hashes.
2. **Cosine Similarity**: Vector representations are formed for the Job Description and the Resume. The cosine of the angle between vectors is calculated:
   $$\text{Cosine Similarity} = \frac{A \cdot B}{\|A\| \|B\|}$$
3. **Skill Index Matching**: Both documents are scanned for exact boundary matches of $100+$ industry skills. Skill Match Ratio is calculated as:
   $$\text{Skill Match Ratio} = \frac{\text{Matched Skills Count}}{\text{Total Skills in Job Description}}$$
4. **Weighted Score**: The final score is computed as:
   $$\text{Match Score} = (\text{Skill Match Ratio} \times 60\%) + (\text{Cosine Similarity} \times 40\%)$$
