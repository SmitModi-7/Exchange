# Crypto-Exchange Backend
A high-performance event-driven cryptocurrency exchange backend inspired by real-world trading systems like Binance and Backpack, featuring a custom in-memory matching engine, 
Redis-based event streaming, and real-time WebSocket updates. Designed for low latency, strong consistency in order execution, and horizontal scalability.

**System Architecture Diagram**

<img width="2527" height="1072" alt="image" src="https://github.com/user-attachments/assets/a297d7dc-3e00-4032-848d-1a49c2e8e3d2" />


------------
**Architecture Overview and High-Level Flow:**


This project follows a microservice-inspired distributed design.

1. Client places order (REST API)
2. API publishes order to Redis Queue
3. Engine Service consumes order
4. Matching Engine executes trades
5. Trade events are:
	- Published via Redis Pub/Sub (for WebSockets)
	- Sent to DB Processor via Redis Queue
6. DB Processor writes trades to Time-Series DB
7. WebSocket servers push updates to clients in real-time
   
------------

**Tech Stack**

- Node.js
- TypeScript
- Redis (Queue + Pub/Sub)
- Express (API Layer)
- WebSockets
- Postgres Time-Series Database (TimescaleDB)
- Docker
- React/Next (Front End is in progress)

------------

**Performance Optimizations**

- In-memory orderbooks (Low Latency, Fast processing of orders)
- Non-blocking DB writes
- Pub/Sub for low latency broadcasting
- Lock-free matching logic
  
------------

**To Get Started**

- Clone the project
- Install all the required dependencies (npm install)
- Docker should be installed locally, start docker-desktop app before executing the following commands

Terminal 1: (Redis and DB Service)
> cd docker
>> docker-compose up

Terminal 2: (API Server)
> cd api
>> npm run dev

Terminal 3: (Engine Service)
> cd engine
>> npm run dev

Terminal 4: (WebSocket Service)
> cd ws
>> npm run dev

In progress:

Terminal 5: (Front End Server)
> cd frontend
>> npm run dev

-----------

HAPPY CODING😊

**Future Improvements**
- Develop a real-time trading frontend (in progress).
- Rebuild the matching engine in high-performance systems and concurrent programming language like RUST or GOLANG
  (Main Aim: To reduce latency as much as possible for any trade to get executed)

