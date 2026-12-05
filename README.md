# 🌾 Harvest Hub — A Platform For Farmers And Community

<br>

Harvest Hub is a full-stack MERN web application that bridges the gap between local farmers and gated communities. By eliminating middlemen, it allows communities to place bulk fresh produce orders directly from nearby growers—ensuring fair pricing for farmers and farm-fresh produce for residents.

<br>

---

<br>

## 🚀 Key Features

- **Three Dedicated Portals:** Role-based access with tailored dashboards for **Farmers**, **Communities**, and **Admins**.
  
  - **Farmer Portal:** List fresh harvests, update crop availability and pricing in real time, and track incoming bulk orders.
  
  - **Community Portal:** Browse nearby farmers, place bulk produce orders, and monitor delivery status.
  
  - **Admin Portal:** Oversee platform operations, verify users, and manage end-to-end order fulfillment.

- **Proximity-Based Matching:** Connects gated communities with farmers in their vicinity to minimize transit time and keep produce fresh.

- **Real-Time Produce Updates:** Instant synchronization of stock quantities and harvest listings across the platform.

<br>

---

<br>

## 🛠️ Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Frontend** | ReactJS, TailwindCSS |
| **Backend** | Node.js, Express.js |
| **Database** | MongoDB |

<br>

---

<br>

## 📂 Project Structure

```text
farmer-app/
├── client/          # ReactJS + TailwindCSS frontend
└── server/          # Node.js + Express.js + MongoDB backend


⚙️ Local Setup & Installation
1. Clone the repository
git clone [https://github.com/](https://github.com/)<your-username>/farmer-app.git
cd farmer-app

2.Setup the Backend (server)
cd server
npm install

Create a .env file inside the server/ directory and add your environment variables:

Code snippet
PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret
Start the backend server:

Bash
npm start

3.Setup the Frontend (client)
Open a new terminal window:

Bash
cd client
npm install
npm start
