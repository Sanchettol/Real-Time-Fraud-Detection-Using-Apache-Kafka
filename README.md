# 📡 Real-Time Fraud Detection Using Apache Kafka

## 📌 Abstract
This project implements a **real-time fraud detection system** using **Apache Kafka**, **Redis**, and **Node.js** to identify suspicious and anomalous transactions in streaming financial data.  
The system simulates live transaction streams, processes them through Kafka topics, and applies **rule-based fraud detection logic** such as:

- High-value transactions  
- Multiple rapid transactions  
- Sudden or unusual location changes  

Detected fraud events are immediately published to a **fraud-alerts** Kafka topic.  
This project demonstrates how **streaming data analytics** and **event-driven architectures** support large-scale, low-latency fraud detection—crucial for Big Data Analytics applications.

---

## 📘 Background / Context
With digital payments increasing rapidly, fraud detection has become a major challenge.  
Traditional batch-based analysis fails to identify fraud **in real time**, which makes immediate response impossible.

To address this, the project uses:

- **Apache Kafka** → Distributed, fault-tolerant message streaming  
- **Redis** → Fast storage for short-term transaction history  
- **Node.js** → Scalable microservices for producers and consumers  

Together, these form a real-time stream-processing pipeline that identifies fraud as events occur.

---

## ❗ Problem Statement
Detect fraudulent transactions **in real time** from continuous streaming data.

### Challenges:
1. Managing high-velocity, high-volume data streams  
2. Detecting complex fraud patterns across multiple users  
3. Ensuring low latency for immediate decision-making  
4. Efficiently storing and analyzing short-term user transaction history  

---

## 🎯 Objectives
- Build a real-time event-driven fraud detection pipeline  
- Stream financial transactions through Kafka topics  
- Process data via consumer services implementing rule-based detection  
- Maintain transaction history in Redis for pattern analysis  
- Trigger real-time fraud alerts using Kafka topics  

---

## 📂 Dataset Details
The dataset consists of simulated real-time transactions containing:

| Field | Description |
|-------|-------------|
| `userId` | Unique identifier for each user |
| `amount` | Transaction amount |
| `currency` | Currency code |
| `location` | User's transaction location |
| `timestamp` | Time of transaction |

A producer script (`transaction-service.js`) streams data to Kafka. Consumer services analyze the stream and publish alerts.

---

## 🏗️ System Architecture

### **1. Data Ingestion – Producer Service**
- Simulates financial transactions  
- Publishes to Kafka topic: **`transactions`**  
- Stores recent user history in Redis  

### **2. Stream Processing – Fraud Detection Service**
`fraud-detection-service.js` listens to **transactions** topic and applies rules like:

- Large transaction anomaly  
- Rapid consecutive transactions  
- Sudden location change  

Detected anomalies are published to **`fraud-alerts`** topic.

### **3. Fraud Alert System**
`alert.js` consumes from **fraud-alerts** topic and displays warnings or triggers notifications.

### **4. Storage & Visualization**
- Redis stores recent transaction logs  
- Kafka UI visualizes streaming activity across topics  

---

## 🔧 Methodology

### **1. Environment Setup**
- Docker environment containing:  
  - Kafka  
  - Kafka-UI  
  - Redis  
- Node.js microservices for producers and consumers

### **2. Data Simulation**
- Randomized user transactions  
- Variable location, amount, and currency  

### **3. Stream Processing Workflow**

Kafka Producer
↓
Topic: transactions
↓
Fraud Detection Consumer
↓
Topic: fraud-alerts
↓
Alert Consumer



<img width="550" height="400" alt="image" src="https://github.com/user-attachments/assets/71a23671-38c0-486a-b0d7-ee4c4f1b56fc" />




---

## 📊 Evaluation Metrics
- Alert accuracy  
- Latency between event ingestion and alert generation  
- Ability to handle continuous, high-velocity streams  
- Message ordering and reliability through Kafka  

---

## 📈 Results & Observations
- Fraud alerts were successfully generated for:
  - Large transactions  
  - Multiple rapid transactions  
  - Unusual or sudden location changes  
- Kafka ensured **fault-tolerant**, ordered processing  
- Redis allowed quick access to historical data  
- Modular design enables adding ML-based fraud systems later

 ---

**Kafka UI**

<img width="1444" height="646" alt="image" src="https://github.com/user-attachments/assets/d3566739-9558-454e-a7cb-f9449a859bdc" />

---

**Redis Database**

<img width="1443" height="656" alt="image" src="https://github.com/user-attachments/assets/2fdbdeab-4606-4c19-9346-bf355801eac6" />

---

**1. Large Transaction Detection**

<img width="1417" height="526" alt="image" src="https://github.com/user-attachments/assets/2de7617e-99a2-4839-85f3-e9de00678f2d" />

---

**2. Multiple Transaction detection**

<img width="1414" height="513" alt="image" src="https://github.com/user-attachments/assets/9ae7cca5-bb48-4474-ac1c-179f695e031f" />

---

**3. Unusual Location Change Detection**

<img width="1419" height="453" alt="image" src="https://github.com/user-attachments/assets/86ef7976-c3d8-41b0-be21-ed811acf120b" />

---






### **Detected Fraud Types**
1. **Large Transaction Detection**  
2. **Multiple Rapid Transactions Detection**  
3. **Unusual Location Change Detection**

---

## 🏁 Conclusion
This project demonstrates a scalable, real-time streaming architecture capable of detecting fraud instantly in financial systems.  
It highlights how Kafka and Redis support high-throughput, low-latency pipelines essential for:

- Banking  
- Fintech  
- E-commerce  
- Real-time monitoring systems  

The project aligns perfectly with Big Data Analytics goals involving **large-scale** and **real-time** data processing using open-source technologies.

---

## 🚀 Future Work
Future enhancements may include:

- Integrating **Apache Flink** or **Spark Structured Streaming** for advanced analytics  
- Using ML models like **Logistic Regression**, **Random Forest**, or **Isolation Forest** for predictive fraud detection  
- Real-time dashboards using **Grafana**, **Streamlit**, or **Kibana**  
- Correlating user device behavior, IP patterns, and geolocation histories  
- Deploying microservices using **Docker Compose** or **Kubernetes** for production-level scalability  

---

