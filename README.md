# 🏥 Healthcare Management System

This project was developed as part of my internship to demonstrate the ability to design and implement a secure, role-based healthcare management system. It streamlines hospital operations including patient appointments, doctor schedules, medical records, and billing.

## 📌 Project Summary

This full-stack web application provides:
- Role-based access (Patient, Doctor, Admin)
- Appointment booking and rescheduling
- Doctor availability management
- Secure patient registration and login
- Medical consultation records
- Angular dashboards for each role

---

## 🧰 Tech Stack

| Layer       | Technology        |
|-------------|-------------------|
| Frontend    | Angular            |
| Backend     | Spring Boot (Java) |
| Database    | MySQL              |
| Auth        | JWT-based login    |
| Email       | JavaMailSender (SMTP) |

---

## 🚀 How to Run the Project

### 🗄️ Backend (Spring Boot)

1. **Create MySQL Database**
   ```sql
   CREATE DATABASE healthcare;
````

2. **Edit `application.properties`**
   File: `backend/src/main/resources/application.properties`

   ```properties
   spring.datasource.url=jdbc:mysql://localhost:3306/healthcare
   spring.datasource.username=your_db_username
   spring.datasource.password=your_db_password
   ```

3. **Build and Run**

   ```bash
   cd backend
   mvn clean install
   mvn spring-boot:run
   ```

   * Server runs at: `http://localhost:9090`

---

### 💻 Frontend (Angular)

1. **Install Dependencies**

   ```bash
   cd frontend/healthcare_app
   npm install
   ```

2. **Run Angular App**

   ```bash
   ng serve
   ```

   * App runs at: `http://localhost:4200`

---

## 👤 User Roles

* **Admin**: Manages system and access
* **Doctor**: Views appointments, adds notes, updates schedule
* **Patient**: Books/reschedules appointments, views reports

---


## 📦 Features Implemented

* ✅ Appointment scheduling and status updates
* ✅ Role-based login for Doctor, Patient, Admin
* ✅ Secure JWT authentication
* ✅ Angular dashboards per role
* ✅ Patient history and medical records
* ✅ Basic billing and consultation tracking
* ✅ Email notifications (on appointment updates)
* ✅ Rescheduling support

---

This project is for educational purposes. Open to enhancements and further development.

```
---

