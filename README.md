# Seismic-Data-Acquisition-Unit


Seismic Data Acquisition Unit

Course: SEP400 – Systems Programming
Technologies: C++, Linux, UDP Sockets, Shared Memory, Semaphores, Multithreading, Mutexes

📌 Overview

This project implements a multithreaded seismic data acquisition system that interfaces with a hardware transducer via shared memory and streams seismic data to multiple subscribed data centers using INET datagram (UDP) sockets. The system emphasizes high-throughput data handling, synchronization, robustness, and security.

🏗️ Architecture

Transducer writes fixed-size seismic packets into shared memory

Data Acquisition Unit (Server):

Reads packets using shared memory + semaphores

Queues packets in a thread-safe data structure

Streams data to subscribed clients via UDP

Data Centers (Clients) subscribe, receive data, and unsubscribe

Rogue Clients simulate brute-force and DoS attacks

⚙️ Key Features

Shared Memory Synchronization using status bytes and semaphores

Multithreaded Design:

Read thread for authentication and subscription handling

Write thread for streaming seismic data

Thread-Safe Queues protected with mutexes

UDP-based Communication for low-latency data transmission

Security Mechanisms:

Brute-force password attempt detection

Denial-of-service mitigation via IP tracking

Automatic blocking of rogue data centers

Graceful Shutdown on SIGINT (Ctrl+C)

🧪 Testing

Validated correct synchronization with transducer

Tested concurrent client subscriptions and unsubscriptions

Verified rogue clients are detected and blocked

Confirmed data integrity and system stability under load

🎯 Learning Outcomes

Systems-level programming in Linux

Hardware–software integration

Network programming with UDP

Concurrency, synchronization, and failure handling

Verification-focused design and debugging
