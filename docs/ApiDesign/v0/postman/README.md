# LogScope API - Postman Collection - v0

This repository contains the **Postman Collection** for the **LogScope API** project.

---

## 📌 Collection Info

- **Collection Name:** LogScope Api
- **Version:** v0
- **Auth Type:** Bearer Token
- **Base URL Variable:** `{{logScopeUrl}}`

---

## 📥 Download / Import Collection

You can import the collection directly into Postman using this link:

👉 **Postman Collection Link:**  
https://interstellar-meadow-254237.postman.co/workspace/My-Workspace~33314c79-2ec8-4e8e-862a-d4cbc9076aa7/collection/29992817-62208c5c-2327-4a0e-89c6-cba60eb6bef8?action=share&creator=29992817

---

## 🔐 Authentication

All requests use **Bearer Token Authentication**.

In Postman:
- Go to **Authorization**
- Choose **Bearer Token**
- Paste your token

---

## 📂 API Structure

The collection is organized into:

###  Dashboard (Main Dashboard)
#### 1. Boxes Info
- **GET** `{{logScopeUrl}}/dashboard/home/boxes`
- Returns:
  - Total Logs
  - Error Rate
  - Avg Response Time
  - Active Services

---

### 📊 Graphs
#### 1. Avg Response Time Graph
- **GET** `{{logScopeUrl}}/dashboard/graphs/avg-response-time`

#### 2. Request Throughput Graph
- **GET** `{{logScopeUrl}}/dashboard/graphs/request-throughput`

#### 3. Log Levels Graph
- **GET** `{{logScopeUrl}}/dashboard/graphs/log-levels`

---

### 📜 Logs
#### 1. Get All Logs
- **GET** `{{logScopeUrl}}/dashboard/logs`
- Returns a list of logs with:
  - timestamp
  - level
  - service
  - message
  - traceId

---

## 📌 Notes

---

## 📎 Files Included

- `collection.json`

---

## 👨‍💻 Author
Ahmed Elashkar
