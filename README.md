# Nexus Commerce Engine
> A Distributed, Event-Driven Microservices Platform using Kafka, Docker, and Polyglot Persistence.

## 🚀 Architecture Overview
Nexus is a high-availability backend system designed to handle high-throughput e-commerce transactions. It decouples core business domains into independent microservices to ensure scalability and fault tolerance.

## 🛠 Tech Stack
- **Core:** Node.js, TypeScript, TurboRepo (Monorepo)
- **Messaging:** Apache Kafka (Event-Driven Communication)
- **Databases:** PostgreSQL (Relational) & MongoDB (Document)
- **Infrastructure:** Docker, Docker Compose
- **Services:** Order, Payment, Product, Auth (Clerk), Email

## ⚡ Key Features
- **Asynchronous Processing:** Uses Kafka producers/consumers to handle orders without blocking.
- **Polyglot Persistence:** Utilizes SQL for structured product data and NoSQL for flexible order logs.
- **Microservices Pattern:** Independent deployment and scaling of services.