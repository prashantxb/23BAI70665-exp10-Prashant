# Experiment 10: CRUD Operations using Node.js & Express.js

## 📌 Objective

* Build REST APIs using Node.js and Express.js
* Connect backend with MongoDB database
* Perform CRUD operations (Create, Read, Update, Delete)
* Test APIs using Postman

---

## 🧰 Tech Stack

* Node.js
* Express.js
* MongoDB
* Mongoose
* Postman

---

## 📁 Project Structure

```
experiment10/
├── server.js
├── models/
│   └── Student.js
├── routes/
│   └── studentRoutes.js
├── package.json
```

---

## ⚙️ Installation & Setup

### 1. Clone Repository

```bash
git clone https://github.com/prashantxb/23BAI70665-exp10-Prashant.git
cd 23BAI70665-exp10-Prashant
```

### 2. Install Dependencies

```bash
npm install
```

### 3. Run Server

```bash
npx nodemon server.js
```

Server runs on:

```
http://localhost:5000
```

---

## 🔗 API Endpoints

### ➤ Create Record

* **POST** `/api/students`

Body:

```json
{
  "name": "Rahul",
  "email": "rahul@gmail.com",
  "course": "BCA"
}
```

---

### ➤ Get All Records

* **GET** `/api/students`

---

### ➤ Get Single Record

* **GET** `/api/students/:id`

---

### ➤ Update Record

* **PUT** `/api/students/:id`

Body:

```json
{
  "name": "Updated Name"
}
```

---

### ➤ Delete Record

* **DELETE** `/api/students/:id`

---

## 🧪 Testing

* APIs tested using Postman
* Verified CRUD operations successfully

---

## 📸 Screenshots

* MongoDB Connected Message
* Create Record (POST)
* Get All Records (GET)
* Update Record (PUT)
* Delete Record (DELETE)
* MongoDB Collection View

---

## 📘 Conclusion

In this experiment, we successfully implemented CRUD operations using Node.js and Express.js with MongoDB as the database. The APIs were tested using Postman and all operations worked correctly.

---

## 👨‍💻 Author

Prashant Bishnoi
23BAI70665
