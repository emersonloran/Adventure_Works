# 🏁 Adventure Works - Race Management

[![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)](https://reactjs.org/)
[![NodeJS](https://img.shields.io/badge/node.js-6DA55F?style=for-the-badge&logo=node.js&logoColor=white)](https://nodejs.org/)
[![PostgreSQL](https://img.shields.io/badge/postgres-%23316192.svg?style=for-the-badge&logo=postgresql&logoColor=white)](https://www.postgresql.org/)
[![Material UI](https://img.shields.io/badge/Material--UI-0081CB?style=for-the-badge&logo=material-ui&logoColor=white)](https://mui.com/)

Adventure Works is a full-stack web application designed to manage racing competitions, participants, and performance history. This project demonstrates a robust implementation of CRUD operations, data normalization, and optimized relational queries.

## 🚀 Key Features

* **Participant Management:** Full CRUD operations for competitors ensuring data entry consistency.
* **Track Administration:** Complete management of racing tracks and competition venues.
* **Race History Tracking:** Recording and updating competition events for each competitor from end-to-end.
* **Performance Analytics:**
    * List of all utilized tracks.
    * Average racing time per competitor.
    * Filtering system for participants by race, track, and time.
* **Optimized Backend:** REST API with normalized PostgreSQL schemas and optimized queries using JOINs and indexes.

## 🛠️ Tech Stack

* **Frontend:** ReactJS, Material-UI, and Axios for reliable API communication.
* **Backend:** Node.js and ExpressJS REST API.
* **Database:** PostgreSQL with normalized schemas.
* **DevOps:** Integrated frontend/backend synchronization with RESTful routes.

## 📊 Database Schema (MER)

The system is built on a normalized relational database to ensure high performance and data integrity for race history lookups.

![Database MER](MER.png)

## ⚙️ Getting Started

### Prerequisites

* **Node.js** (v14 or higher)
* **PostgreSQL** instance

### Installation & Setup

1. **Clone the repository**
   ```bash
   git clone https://github.com/emersonloran/Adventure_Works.git
   cd adventure-works
   ```

2. **Backend Configuration**
  - Navigate to the server directory:
    ```bash
    cd server
    ```
  - Install dependencies:
    ```bash
    npm install
    ```
  - Update your DB connection in **server/db/index.js**.
  - Execute the SQL scripts found in **server/sql-script/** to create tables and seed initial data.
  - Run the server:
    ```bash
    npm run start
    ```

3. **Frontend Configuration**
  - Navigate to the client folder:
    ```bash
    cd client
    ```
  - Install dependencies:
    ```bash
    npm install
    ```
  - Start the application:
    ```bash
    npm start
    ```  
The application will be available at http://localhost:3000.    

📝 License  
This project is licensed under the MIT License.
