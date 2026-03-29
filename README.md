# Performance Testing Project – Apache JMeter

## 📌 Overview

This project demonstrates performance testing of a REST API using Apache JMeter. The goal was to evaluate system behavior under different load conditions and analyze key performance metrics such as response time, throughput, and error rate.

---

## 🌐 API Under Test

https://fakerestapi.azurewebsites.net/api/v1/Activities

---

## 🛠 Tools & Technologies

* Apache JMeter
* REST API
* HTTP Protocol

---

## 🧪 Test Scenarios

### 🔹 Scenario 1: Basic Load Test

* Threads (Users): 50
* Ramp-Up Period: 10 seconds
* Loop Count: 2
* Total Requests: ~100

### 🔹 Scenario 2: Increased Load Test

* Threads (Users): 50
* Ramp-Up Period: 10 seconds
* Loop Count: 10
* Total Requests: ~600

---

## 📊 Test Results

### 🔹 Scenario 1 Results

* Average Response Time: **367 ms**
* Error Rate: **0%**
* Throughput: ~9.5 requests/sec

### 🔹 Scenario 2 Results

* Average Response Time: **243 ms**
* Error Rate: **0%**
* Throughput: ~42.9 requests/min

---

## 📈 Performance Analysis

* The system maintained **0% error rate** under both test scenarios
* Response time improved under increased load, indicating efficient request handling
* No performance degradation observed with higher number of requests
* The API demonstrated stable and consistent performance under concurrent users

---

## 📂 Project Structure

```bash
performance-testing-jmeter/
│
├── TestPlan/
│   └── performance_test.jmx
│
├── Results/
│   ├── get-api-request.png
│   ├── scenario-1-summary.png
│   ├── scenario-1-results-table.png
│   ├── scenario-1-thread-config.png
│   ├── scenario-2-summary.png
│   └── scenario-2-thread-config.png
│
└── README.md
```

---

## 📷 Screenshots


### Scenario 1 – Basic Load Test

![Scenario 1 Summary](Results/scenario-1-summary.png)
![Scenario 1 Results Table](Results/scenario-1-results-table.png)
![Scenario 1 Results Tree](Results/scenario1result_tree.png)
![Scenario 1 Thread Configuration](Results/scenario-1-thread-config.png)

### Scenario 2 – Increased Load Test

![Scenario 2 Summary](Results/scenario-2-summary.png)
![Scenario 2 Thread Configuration](Results/scenario-2-thread-config.png)

### API Request Configuration

![GET API Request](Results/get-api-request.png)

---

## 👨‍💻 Author

Tanvir Ahmed,
Aspiring Junior SQA Engineer
