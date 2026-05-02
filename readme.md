# Customer Data Pipeline

This project is a simple backend data pipeline built using Flask, FastAPI, PostgreSQL, and Docker. It simulates how data is fetched from an external API, processed, and stored in a database.

---

## 🚀 What this project does

* A Flask service serves mock customer data from a JSON file
* A FastAPI service fetches that data and stores it in PostgreSQL
* Data is stored with upsert logic (no duplicates on re-ingestion)
* APIs are exposed to query the stored data

---

## 🧩 Services

### 1. Mock Server (Flask)

* Runs on **port 5000**
* Serves customer data from a JSON file
* Supports pagination

### 2. Pipeline Service (FastAPI)

* Runs on **port 8000**
* Fetches data from Flask API
* Inserts/updates data in PostgreSQL
* Provides APIs to query stored data

### 3. PostgreSQL

* Runs on **port 5432**
* Stores customer records

---

## 🔄 Data Flow

Flask API → FastAPI ingestion → PostgreSQL → FastAPI API responses

---

## 📦 How to run the project

Make sure Docker is installed and running.

```bash
docker-compose up --build
```

---

## 🧪 How to test

### 1. Check Flask API

```bash
curl "http://localhost:5000/api/customers?page=1&limit=5"
```

---

### 2. Run ingestion

```bash
curl -X POST http://localhost:8000/api/ingest
```

---

### 3. Fetch stored data

```bash
curl "http://localhost:8000/api/customers?page=1&limit=5"
```

---

### 4. Get a single customer

```bash
curl http://localhost:8000/api/customers/C001
```

---

## 📡 API Endpoints

### Flask (Mock Server)

* `GET /api/customers` → paginated list
* `GET /api/customers/{id}` → single customer
* `GET /api/health` → health check

---

### FastAPI (Pipeline Service)

* `POST /api/ingest` → fetch + store data
* `GET /api/customers` → paginated DB results
* `GET /api/customers/{id}` → single record

---

## ⚙️ Tech Stack

* Flask
* FastAPI
* PostgreSQL
* SQLAlchemy
* Docker & Docker Compose

---

## 🧠 Notes

* Data is loaded from a JSON file (not hardcoded)
* Pagination is handled in both Flask and FastAPI
* Upsert logic prevents duplicate records
* Services communicate via Docker network

---

## ✅ Status

All services are working and connected:

* Flask API is serving data
* FastAPI ingestion is successful
* Data is stored in PostgreSQL
* APIs return correct results

---