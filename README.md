
# 📖 Project Description: Online Notes Keeper

The **Online Notes Keeper** is a mid-size **Spring Boot application** that allows users to create, organize, and manage their personal notes in a structured way. The project demonstrates real-world backend application development using **Spring Boot, JPA, MySQL, and REST APIs** without integrating external authentication systems (no Spring Security).

---

## 🎯 Objectives

* Provide a **digital notebook system** for users.
* Ensure **easy CRUD operations** for notes.
* Enable **searching and categorization** of notes.
* Build a **modular and scalable architecture** using Spring Boot best practices.

---

## 🛠️ Tech Stack

* **Backend**: Spring Boot (Web, Data JPA)
* **Database**: MySQL
* **ORM**: Hibernate (via JPA)
* **Utilities**: Lombok (to reduce boilerplate)
* **Testing**: Postman for REST API testing

---

## 📌 Features

1. **User Management**

   * Register a new user with username, email, and password.
   * View all registered users.

2. **Note Management**

   * Create, view, update, and delete notes.
   * Each note belongs to a specific **user**.
   * Notes include a title, content, timestamps, and a category.

3. **Category Management (via Enums)**

   * Categories such as `WORK`, `STUDY`, `PERSONAL`, `HEALTH`, `FINANCE`, `OTHER`.
   * Assign categories when creating or updating a note.

4. **Search & Filters**

   * Search notes by title/content (case-insensitive).
   * Filter notes by category.
   * Retrieve all notes of a specific user.

5. **Timestamps**

   * Automatic `createdAt` and `updatedAt` tracking using JPA lifecycle annotations (`@PrePersist`, `@PreUpdate`).

---

## 🏗️ Architecture

The application follows a **layered architecture**:

* **Entity Layer** → Defines database models (`User`, `Note`, `Category`).
* **Repository Layer** → Handles database queries using Spring Data JPA.
* **Service Layer** → Contains business logic (`UserService`, `NoteService`).
* **Controller Layer** → Exposes REST APIs (`UserController`, `NoteController`).

---

## 📊 Example API Workflow

1. **Register a User**
   `POST /users` → Save user details.

2. **Create a Note for a User**
   `POST /notes/{userId}` → Add a note linked to the given user.

3. **Search Notes**
   `GET /notes/search?keyword=Spring` → Finds notes containing the word *Spring*.

4. **Filter by Category**
   `GET /notes/category/STUDY` → Lists all notes under *STUDY*.

---

## 🚀 Why This Project is Useful

* Mimics real-world note-taking applications like **Google Keep, Evernote, OneNote**.
* Showcases **mid-size backend project skills**: database design, REST APIs, service/repository patterns.
* Can be extended with **Spring Security (authentication), frontend (React/Angular), file attachments, reminders, or sharing notes**.

---

👉 Would you like me to also write a **short professional resume-ready description (3–4 lines)** that you can directly paste into your CV?
