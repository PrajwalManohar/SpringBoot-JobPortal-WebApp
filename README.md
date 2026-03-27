# 💼 SpringBoot JobPortal WebApp

**Full-stack job portal connecting recruiters and job seekers — built with Spring Boot, Spring MVC, Thymeleaf, Spring Security, Hibernate/JPA, and MySQL.**

A role-based web application where recruiters can post jobs, manage listings, and review applicants, while job seekers can search openings, upload resumes, apply for positions, and track their applications — all secured with Spring Security authentication and authorization.

---

## Features

### Recruiter

- **Post new jobs** — Create and publish job openings with title, description, location, company info, and requirements
- **Manage listings** — View, edit, and delete posted jobs from a dedicated recruiter dashboard
- **View applicants** — See the list of candidates who applied for each job, review profiles and resumes
- **Profile management** — Update recruiter profile details and upload a profile photo

### Job Seeker

- **Search jobs** — Browse and search available positions by job title, location, or keywords
- **Apply for jobs** — Submit applications with a single click for jobs of interest
- **Upload resume/CV** — Attach and manage resume documents for recruiter review
- **Track applications** — View the list of jobs applied to and application status
- **Profile management** — Update personal profile, skills, and upload a profile photo

### Security & Auth

- **Role-based access control** — Separate flows and permissions for Recruiter and Job Seeker roles
- **Spring Security integration** — Authentication with BCrypt password encoding
- **Protected routes** — Unauthorized users are redirected to login; role-specific dashboards after authentication
- **Registration flow** — New user sign-up with role selection (Recruiter or Job Seeker)

---

## Architecture

```
┌──────────────────────────────────────────────────────────────────┐
│                        Browser (Client)                          │
│                     Thymeleaf Templates                          │
└──────────────────────┬───────────────────────────────────────────┘
                       │ HTTP
┌──────────────────────▼───────────────────────────────────────────┐
│                    Spring MVC Controllers                        │
│   JobController · UserController · RecruiterProfileController    │
│   JobSeekerProfileController · JobSeekerApplyController          │
└──────────────────────┬───────────────────────────────────────────┘
                       │
┌──────────────────────▼───────────────────────────────────────────┐
│                     Service Layer                                │
│   JobPostActivityService · UsersService · RecruiterProfileService│
│   JobSeekerProfileService · JobSeekerApplyService                │
└──────────────────────┬───────────────────────────────────────────┘
                       │
┌──────────────────────▼───────────────────────────────────────────┐
│                Spring Data JPA / Hibernate                       │
│                     Repository Layer                             │
└──────────────────────┬───────────────────────────────────────────┘
                       │
┌──────────────────────▼───────────────────────────────────────────┐
│                       MySQL Database                             │
│                       (jobportal)                                │
└──────────────────────────────────────────────────────────────────┘

┌──────────────────────────────────────────────────────────────────┐
│                     Spring Security                              │
│     BCrypt · Role-Based Auth · Custom UserDetailsService         │
└──────────────────────────────────────────────────────────────────┘
```

---

## Tech stack

| Layer | Technology |
|---|---|
| Language | Java 17 |
| Framework | Spring Boot 3, Spring MVC |
| Templating | Thymeleaf |
| Security | Spring Security, BCrypt |
| ORM | Hibernate, Spring Data JPA |
| Database | MySQL 8 |
| Build Tool | Maven |
| Containerization | Docker |
| Frontend | HTML5, CSS3, Bootstrap |

---

## Project structure

```
SpringBoot-JobPortal-WebApp/
├── src/
│   ├── main/
│   │   ├── java/com/eazybytes/jobportal/
│   │   │   ├── config/              # Spring Security & web config
│   │   │   ├── controller/          # MVC controllers
│   │   │   ├── entity/              # JPA entities (Users, JobPostActivity,
│   │   │   │                        #   RecruiterProfile, JobSeekerProfile, etc.)
│   │   │   ├── repository/          # Spring Data JPA repositories
│   │   │   ├── services/            # Business logic layer
│   │   │   └── util/                # Utility classes (file upload, etc.)
│   │   └── resources/
│   │       ├── templates/           # Thymeleaf HTML templates
│   │       ├── static/              # CSS, JS, images
│   │       └── application.properties
│   └── test/
├── Dockerfile
├── pom.xml
└── README.md
```

---

## Data model

```
Users ──────────── UserType (Recruiter / Job Seeker)
  │
  ├── RecruiterProfile (company, photo, city)
  │       │
  │       └── JobPostActivity (title, description, location, type, salary)
  │               │
  │               └── JobSeekerApply (apply date, cover letter)
  │
  └── JobSeekerProfile (skills, resume, photo, experience)
          │
          └── JobSeekerApply
```

Key relationships: Users have a ManyToOne mapping to UserType (either Recruiter or Job Seeker). Recruiters own JobPostActivity entries, and JobSeekerApply links a job seeker to a specific job posting.

---

## Getting started

### Prerequisites

- Java 17+
- Maven 3.8+
- MySQL 8.0
- Docker (optional)

### Database setup

**Option 1 — Local MySQL:**

```sql
CREATE DATABASE jobportal;
```

**Option 2 — Docker:**

```bash
docker run -p 3306:3306 \
  --name=jobportaldb \
  -e MYSQL_ROOT_PASSWORD=root \
  -e MYSQL_DATABASE=jobportal \
  -d mysql
```

### Configuration

Update `src/main/resources/application.properties`:

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/jobportal
spring.datasource.username=root
spring.datasource.password=root
spring.jpa.hibernate.ddl-auto=update
```

### Run

```bash
# Clone the repository
git clone https://github.com/PrajwalManohar/SpringBoot-JobPortal-WebApp.git
cd SpringBoot-JobPortal-WebApp

# Build and run
mvn spring-boot:run
```

The app will be available at `http://localhost:8080`.

### Run with Docker

```bash
# Build the image
docker build -t jobportal-app .

# Run with linked MySQL container
docker run -p 8080:8080 \
  --link jobportaldb:mysql \
  -e SPRING_DATASOURCE_URL=jdbc:mysql://mysql:3306/jobportal \
  jobportal-app
```

---

## Usage

1. Navigate to `http://localhost:8080`
2. **Register** as a Recruiter or Job Seeker
3. **Recruiter flow** — Post jobs → view applicants → manage listings
4. **Job Seeker flow** — Search jobs → upload resume → apply → track applications
5. Each role sees a customized dashboard after login

---

## What I built & customized

- Built the full application end-to-end — entities, repositories, services, controllers, and Thymeleaf templates
- Customized UI components and styling beyond the base course material
- Implemented Spring Security with BCrypt password encoding, role-based access control, and custom authentication flows
- Containerized the application with Docker for deployment
- Configured MySQL with Docker volumes for data persistence

---

## Acknowledgments

This project was built following the Master Spring, Spring Boot, REST, JPA, Hibernate course with custom UI enhancements, security configurations, and Docker deployment added independently.

---

