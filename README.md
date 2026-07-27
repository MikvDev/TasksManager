# 📝 TaskManager

> A task management application focused on productivity and organization.

Welcome to **TaskManager**! This project was developed to help users create, organize, and track their daily tasks efficiently, featuring a robust and secure back-end structure.

---

## ✨ Features

* **User Authentication:** Secure login and registration system utilizing JWT and bcrypt for password hashing.
* **Task CRUD:** Easily create, read, update, and delete tasks.
* **Session Management:** Secure token handling using cookie-parser.
* **Database Integration:** Reliable data modeling and queries using TypeORM.

---

## 💻 Technologies Used

This project was built using the following tools and technologies:

* **Language:** TypeScript
* **Framework:** Express.js
* **Database:** MySQL
* **ORM:** TypeORM
* **Security & Auth:** JWT (JSON Web Tokens), bcrypt, cookie-parser
* **Version Control:** Git and GitHub

---

## 🎨 Project Screenshots

Here is a look at the application's interface:

### Login Screen
> <img width="777" height="807" alt="image" src="https://github.com/user-attachments/assets/0a55c859-d90a-4395-87ea-902e6d05666d" />


### Register Screen
> <img width="772" height="856" alt="image" src="https://github.com/user-attachments/assets/81f57436-06b3-4656-b904-22233ea4654d" />


### Home Screen
> in progress..



---

## 🚀 How to Run the Project Locally

Follow the steps below to run the project on your machine:

### Prerequisites
Ensure you have installed:
* [Git](https://git-scm.com/)
* [Node.js](https://nodejs.org/) 
* MySQL Server

### Step-by-Step

1. Clone this repository:
```bash
 git clone [https://github.com/MikvDev/TasksManager.git](https://github.com/MikvDev/TasksManager.git)
````

2. Access the project folder:
``` bash
npm install

 ```
3. Install the necessary dependencies:
``` bash
npm install

 ```
4. Set up your environment variables:

- Create a .env file in the root directory.

- Add your MySQL database credentials, JWT secret, and port settings.

5. Run the migrations (if applicable) or sync the database:
```bash
npm run typeorm migration:run

```

6. Start the server:
```bash
npm run dev

```
