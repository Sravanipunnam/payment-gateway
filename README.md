# 💳 Payment Gateway with Multi-Method Processing & Hosted Checkout

## 📌 Overview
This project implements a **fully dockerized payment gateway system** similar to **Razorpay** or **Stripe**.

It supports:
- Merchant authentication
- Order creation & management
- UPI & Card payment processing
- Hosted checkout page
- Merchant dashboard with real-time statistics

The project demonstrates **backend API design**, **payment validation logic**, **transaction lifecycle management**, and **frontend integration**.

---

## 🧱 Tech Stack
- **Backend:** Node.js, Express
- **Database:** PostgreSQL
- **Frontend Dashboard:** HTML, CSS, JavaScript
- **Checkout Page:** HTML, CSS, JavaScript
- **Containerization:** Docker, Docker Compose

---

## 🐳 Dockerized Architecture
All services run using a single command.

### Services & Ports

| Service        | Port |
|----------------|------|
| API            | 8000 |
| Dashboard      | 3000 |
| Checkout Page  | 3001 |
| PostgreSQL     | 5432 |

---

## 🗄️ Database Schema
The database contains the following tables:

- **Merchants**
- **Orders**
- **Payments**

Proper **foreign key relationships**, **indexes**, and **timestamps** are implemented.

---

## 🧪 Test Merchant (Auto-Seeded)
A test merchant is automatically created when the application starts.

```yaml
Email: test@example.com
API Key: key_test_abc123
API Secret: secret_test_xyz789
## 🔐 Authentication
Merchant APIs are secured using API headers:
- `X-Api-Key`
- `X-Api-Secret`

Checkout APIs are **public** and intended for customer payment flows.

---

## 🔌 API Endpoints

### Health Check
```http
GET /health
### Orders
POST /api/v1/orders
GET  /api/v1/orders/:order_id
GET  /api/v1/orders/:order_id/public



Your chats
Payment Gateway Setup

Payment Gateway Project

New Year Caption Ideas

Multi-Tenant SaaS Evaluation

JS Internal External Functions

Real World Project Ideas

HTTP Methods Explained

Palindrome Linked List Debug

Bug Fixes in Code

Interview Answer Request

Face Scan Alternatives

Local URL API Help

API Call Issue

Girl and Butterfly

Prompt Engineering Explained

Kth Missing Positive Number

Authorization-Governed Vault System

30 Second Interview Answers

Callbacks in JavaScript

Teach-back Topic Structure

Teaching JavaScript Concepts

Teachback Preparation Guide

Maximizing Happiness Greedily

Code Review and Fixes

30 Sec Interview Response

Your Year with ChatGPT

Max Consecutive Ones

Letter for attendance request

Profile image
Sravani Punnam
Go

ChatGPT 5.2

Share

Add people

Personalize

You said:

# Payment Gateway with Multi-Method Processing & Hosted Checkout

## 📌 Overview
This project implements a **fully dockerized payment gateway system** similar to Razorpay or Stripe.  
It supports **merchant authentication, order management, UPI & card payment processing, a hosted checkout page, and a merchant dashboard** with real-time statistics.

The project demonstrates backend API design, payment validation logic, transaction lifecycle management, and frontend integration.

---

## 🧱 Tech Stack
- **Backend:** Node.js, Express
- **Database:** PostgreSQL
- **Frontend Dashboard:** HTML, CSS, JavaScript
- **Checkout Page:** HTML, CSS, JavaScript
- **Containerization:** Docker, Docker Compose

---

## 🐳 Dockerized Architecture
All services run using a single command:

bash
docker-compose up -d
Services & Ports
Service Port
API 8000
Dashboard   3000
Checkout Page   3001
PostgreSQL  5432

🗄️ Database Schema
The database includes the following tables:

Merchants

Orders

Payments

Proper relationships, indexes, and timestamps are implemented.

Test Merchant (Auto-Seeded)
A test merchant is automatically created on startup:

yaml
Copy code
Email: test@example.com
API Key: key_test_abc123
API Secret: secret_test_xyz789
🔐 Authentication
Merchant APIs are protected using:

X-Api-Key

X-Api-Secret

Checkout APIs are public and used for customer payment flow.

🔌 API Endpoints
Health Check
http
Copy code
GET /health
Orders
http
Copy code
POST /api/v1/orders
GET  /api/v1/orders/:order_id
GET  /api/v1/orders/:order_id/public
Payments
http
Copy code
POST /api/v1/payments
POST /api/v1/payments/public
GET  /api/v1/payments
GET  /api/v1/payments/:payment_id
Test Endpoint
http
Copy code
GET /api/v1/test/merchant
💳 Payment Features
UPI Payments

VPA format validation

Simulated success/failure

Card Payments

Luhn algorithm validation

Card network detection

Expiry date validation

Stores only last 4 digits of card number

Payment Status Flow
nginx
Copy code
processing → success / failed
🛒 Hosted Checkout Page
URL format:

bash
Copy code
http://localhost:3001/checkout?order_id=ORDER_ID
Features:

Fetches order details via public API

Supports UPI & Card payments

Displays processing, success, and failure states

Polls payment status every 2 seconds

Uses required data-test-id attributes

📊 Merchant Dashboard
URL:

bash
Copy code
http://localhost:3000/login.html
Login credentials:

makefile
Copy code
Email: test@example.com
Password: any value
Features:

Displays API credentials

Shows total transactions

Shows total successful amount

Shows payment success rate

Lists all transactions

▶️ How to Run
Prerequisites
Docker

Docker Compose

Start Application
bash
Copy code
docker-compose up -d
Stop Application
bash
Copy code
docker-compose down
🧪 Testing
The project can be tested using:

Browser (dashboard & checkout)

curl or Postman for API testing

All required endpoints, validations, and flows are fully implemented as per specification.

✅ Status
✔ All mandatory requirements implemented
✔ APIs, frontend, and Docker configuration verified
✔ Ready for evaluation and submission

👤 Author
Sravani Punnam give this as full readme markdown file so that i can copy paste directly into file


ChatGPT said:
Below is a complete, clean README.md in Markdown format.
You can copy–paste this directly into your README.md file without any changes.

markdown
Copy code
# 💳 Payment Gateway with Multi-Method Processing & Hosted Checkout

## 📌 Overview
This project implements a **fully dockerized payment gateway system** similar to **Razorpay** or **Stripe**.

It supports:
- Merchant authentication
- Order creation & management
- UPI & Card payment processing
- Hosted checkout page
- Merchant dashboard with real-time statistics

The project demonstrates **backend API design**, **payment validation logic**, **transaction lifecycle management**, and **frontend integration**.

---

## 🧱 Tech Stack
- **Backend:** Node.js, Express
- **Database:** PostgreSQL
- **Frontend Dashboard:** HTML, CSS, JavaScript
- **Checkout Page:** HTML, CSS, JavaScript
- **Containerization:** Docker, Docker Compose

---

## 🐳 Dockerized Architecture
All services run using a single command.

### Services & Ports

| Service        | Port |
|----------------|------|
| API            | 8000 |
| Dashboard      | 3000 |
| Checkout Page  | 3001 |
| PostgreSQL     | 5432 |

---

## 🗄️ Database Schema
The database contains the following tables:

- **Merchants**
- **Orders**
- **Payments**

Proper **foreign key relationships**, **indexes**, and **timestamps** are implemented.

---

## 🧪 Test Merchant (Auto-Seeded)
A test merchant is automatically created when the application starts.

```yaml
Email: test@example.com
API Key: key_test_abc123
API Secret: secret_test_xyz789
🔐 Authentication
Merchant APIs are secured using API headers:

X-Api-Key

X-Api-Secret

Checkout APIs are public and intended for customer payment flows.

🔌 API Endpoints
Health Check
http
Copy code
GET /health
Orders
http
Copy code
POST /api/v1/orders
GET  /api/v1/orders/:order_id
GET  /api/v1/orders/:order_id/public
Payments
h
Copy code
POST /api/v1/payments
POST /api/v1/payments/public
GET  /api/v1/payments
GET  /api/v1/payments/:payment_id
Test Endpoint
http
Copy code
GET /api/v1/test/merchant
💳 Payment Features
✅ UPI Payments
VPA format validation

Simulated success & failure scenarios

💳 Card Payments
Luhn algorithm validation

Card network detection

Expiry date validation

Stores only last 4 digits of the card number

🔄 Payment Status Flow
nginx
Copy code
processing → success / failed
🛒 Hosted Checkout Page
URL Format
bash
Copy code
http://localhost:3001/checkout?order_id=ORDER_ID
Features
Fetches order details using public APIs

Supports UPI & Card payments

Displays processing, success, and failure states

Polls payment status every 2 seconds

Uses required data-test-id attributes

📊 Merchant Dashboard
URL
bash
Copy code
http://localhost:3000/login.html
Login Credentials
makefile
Copy code
Email: test@example.com
Password: any value
Features
Displays API credentials

Shows total transactions

Shows total successful amount

Calculates payment success rate

Lists all transactions

▶️ How to Run
Prerequisites
Docker

Docker Compose

Start Application
bash
Copy code
docker-compose up -d
Stop Application
bash
Copy code
docker-compose down
🧪 Testing
The project can be tested using:

Browser (Dashboard & Checkout pages)

curl or Postman for API testing

All required endpoints, validations, and flows are fully implemented as per specification.

✅ Status
✔ All mandatory requirements implemented
✔ APIs, frontend, and Docker configuration verified
✔ Ready for evaluation and submission

👤 Author
Sravani Punnam

yaml
Copy code

---

If you want, I can also:
- Add **architecture diagrams**
- Add **API request/response examples**
- Optimize this README for **GitHub evaluation**
- Create a **submission checklist** based on evaluation criteria

Just tell me 👍






You said:
 Authentication
Merchant APIs are secured using API headers:
X-Api-Key
X-Api-Secret
Checkout APIs are public and intended for customer payment flows.
🔌 API Endpoints
Health Check
http
Copy code
GET /health
Orders
http
Copy code
POST /api/v1/orders GET /api/v1/orders/:order_id GET /api/v1/orders/:order_id/public
Payments
h
Copy code
POST /api/v1/payments POST /api/v1/payments/public GET /api/v1/payments GET /api/v1/payments/:payment_id
Test Endpoint
http
Copy code
GET /api/v1/test/merchant
💳 Payment Features
✅ UPI Payments
VPA format validation
Simulated success & failure scenarios
💳 Card Payments
Luhn algorithm validation
Card network detection
Expiry date validation
Stores only last 4 digits of the card number
🔄 Payment Status Flow
nginx
Copy code
processing → success / failed 
🛒 Hosted Checkout Page
URL Format
bash
Copy code
http://localhost:3001/checkout?order_id=ORDER_ID
Features
Fetches order details using public APIs
Supports UPI & Card payments
Displays processing, success, and failure states
Polls payment status every 2 seconds
Uses required data-test-id attributes
📊 Merchant Dashboard
URL
bash
Copy code
http://localhost:3000/login.html
Login Credentials
makefile
Copy code
Email: test@example.com Password: any value
Features
Displays API credentials
Shows total transactions
Shows total successful amount
Calculates payment success rate
Lists all transactions
▶️ How to Run
Prerequisites
Docker
Docker Compose
Start Application
bash
Copy code
docker-compose up -d
Stop Application
bash
Copy code
docker-compose down
🧪 Testing
The project can be tested using:
Browser (Dashboard & Checkout pages)
curl or Postman for API testing
All required endpoints, validations, and flows are fully implemented as per specification.
✅ Status
✔ All mandatory requirements implemented✔ APIs, frontend, and Docker configuration verified✔ Ready for evaluation and submission
👤 Author

Sravani Punnami need this aslso as amrkdown file so i can paste directly into file


ChatGPT said:
Below is a clean, properly formatted Markdown section.
You can copy–paste this directly into your README.md file.

markdown
Copy code
## 🔐 Authentication
Merchant APIs are secured using API headers:
- `X-Api-Key`
- `X-Api-Secret`

Checkout APIs are **public** and intended for customer payment flows.

---

## 🔌 API Endpoints

### Health Check
```http
GET /health
### Orders
- http
- Copy code
- POST /api/v1/orders
- GET  /api/v1/orders/:order_id
- GET  /api/v1/orders/:order_id/public
### Payments
- POST /api/v1/payments
- POST /api/v1/payments/public
- GET  /api/v1/payments
- GET  /api/v1/payments/:payment_id

## 💳 Payment Features

### ✅ UPI Payments
- VPA format validation
- Simulated success & failure scenarios

### 💳 Card Payments
- Luhn algorithm validation
- Card network detection
- Expiry date validation
- Stores **only last 4 digits** of the card number

### 🔄 Payment Status Flow
```nginx
processing → success / failed
## for Payment  dashboard
http://localhost:3001/?order_id=orderid

## 📊 Merchant Dashboard

### URL
```bash
- http://localhost:3000/login.html
### Login Credentials
Email: test@example.com
Password: any value

### Features
- Displays API credentials
- Shows total transactions
- Shows total successful amount
- Calculates payment success rate
- Lists all transactions


## 🧪 Testing
The project can be tested using:
- Browser (Dashboard & Checkout pages)
- `curl` or Postman for API testing

All required endpoints, validations, and flows are fully implemented as per specification.

---

## ✅ Status
✔ All mandatory requirements implemented  
✔ APIs, frontend, and Docker configuration verified  
✔ Ready for evaluation and submission  

---

## 👤 Author
**Sravani Punnam**
