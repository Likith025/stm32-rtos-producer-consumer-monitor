# STM32 CMSIS-RTOS2 Producer–Consumer Monitor

A firmware project demonstrating **inter-task communication**, **task synchronization**, and **runtime monitoring** using **CMSIS-RTOS2 (FreeRTOS)** on an STM32 microcontroller.

This project implements a Producer–Consumer architecture where simulated sensor data is generated periodically, transferred through an RTOS message queue, processed by a consumer task, and monitored by a dedicated logger task. UART access is synchronized using a mutex to ensure thread-safe logging.

---

# Features

- Multi-tasking using CMSIS-RTOS2
- Producer–Consumer architecture
- Message Queue based inter-task communication
- Mutex protected UART logging
- Queue timeout handling
- Runtime monitoring using a Logger task
- Queue occupancy monitoring
- FIFO message processing
- Demonstrates blocking vs timeout behaviour

---

# Hardware

- STM32 NUCLEO-F756ZG
- STM32CubeIDE
- CMSIS-RTOS2
- FreeRTOS Kernel
- UART3 (Serial Terminal)

---

# Software Stack

- STM32 HAL
- CMSIS-RTOS2 API
- FreeRTOS
- STM32CubeMX

---

# System Architecture

```
                    +----------------------+
                    |   Producer Task      |
                    |----------------------|
                    | Generate Sensor Data |
                    +----------+-----------+
                               |
                               |
                      Message Queue
                               |
                               |
                    +----------v-----------+
                    |   Consumer Task      |
                    |----------------------|
                    | Process Sensor Data  |
                    +----------------------+

                    +----------------------+
                    |    Logger Task       |
                    |----------------------|
                    | Monitor Queue Status |
                    +----------+-----------+
                               |
                          UART Mutex
                               |
                               |
                         UART Terminal
```

---

# RTOS Objects Used

| RTOS Object | Purpose |
|------------|---------|
| Thread | Independent task execution |
| Message Queue | Producer → Consumer communication |
| Mutex | Protect UART from simultaneous access |
| Delay | Periodic task execution |

---

# Task Description

## 1. Producer Task

Priority

```
AboveNormal1
```

Responsibilities

- Simulates sensor data generation.
- Sends sensor values to the message queue.
- Waits for a configurable timeout if the queue is full.
- Reports dropped messages when timeout expires.
- Updates produced message statistics.

Execution Period

```
500 ms
```

---

## 2. Consumer Task

Priority

```
AboveNormal
```

Responsibilities

- Waits indefinitely for incoming queue data.
- Processes received sensor values.
- Simulates a slower processing task.
- Updates consumed message statistics.

Execution Period

```
5000 ms
```

---

## 3. Logger Task

Priority

```
Normal
```

Responsibilities

- Periodically monitors system health.
- Displays:

  - Produced Messages
  - Consumed Messages
  - Pending Messages
  - Queue Occupancy
  - Queue Free Slots

Execution Period

```
3000 ms
```

---

# Queue Configuration

| Parameter | Value |
|-----------|------|
| Queue Length | 5 Messages |
| Data Type | uint32_t |
| Communication | Producer → Consumer |
| Behaviour | FIFO |

---

# Synchronization

UART is shared by multiple tasks.

To prevent interleaved terminal output, all UART transmissions are protected using a CMSIS-RTOS2 mutex.

```
Task A
   │
Acquire Mutex
   │
UART Transmit
   │
Release Mutex

Task B waits until mutex becomes available.
```

---

# Demonstrated RTOS Concepts

- Task Creation
- Task Priorities
- Task Scheduling
- Queue Based IPC
- Queue Timeout
- Blocking APIs
- Mutex Synchronization
- Producer–Consumer Design Pattern
- Runtime Monitoring

---

# Runtime Behaviour

The Producer generates sensor data every **500 ms**, while the Consumer processes data every **5 seconds**.

Because the Producer is significantly faster than the Consumer:

- Queue occupancy gradually increases.
- Logger periodically reports queue statistics.
- Once the queue becomes full, the Producer waits for a configurable timeout.
- If no queue space becomes available within the timeout period, the message is dropped.
- Once the Consumer processes an item, queue space becomes available and Producer resumes transmission.

This demonstrates practical **back-pressure handling** commonly used in embedded systems.

---

# Sample Output

```
Producer | Sent=100

Consumer | Received=100

======== RTOS Logger ========

Produced : 1
Consumed : 1
Pending  : 0
Queue Filled : 0
Queue Free   : 5

=============================

Producer | Sent=101
Producer | Sent=102
Producer | Sent=103

Producer | Queue Full (Timeout)

Consumer | Received=101
```

---

# Design Decisions

## Why use a Message Queue?

The Producer and Consumer execute at different rates.

Using a queue:

- Decouples both tasks.
- Preserves FIFO ordering.
- Prevents data loss during temporary bursts.
- Allows both tasks to execute independently.

---

## Why use a Mutex?

UART is a shared hardware peripheral.

Without mutual exclusion:

- Messages from different tasks overlap.
- Terminal output becomes unreadable.

A mutex guarantees exclusive UART access.

---

## Why use Queue Timeout?

Instead of blocking forever, the Producer waits only for a fixed timeout.

Benefits:

- Detects queue congestion.
- Demonstrates graceful handling of overload.
- Prevents indefinite blocking.

---

## Why a Logger Task?

Rather than mixing monitoring code with application logic, a dedicated Logger task periodically reports runtime statistics.

This separation improves:

- Maintainability
- Readability
- System observability

---

# Learning Outcomes

This project helped understand:

- CMSIS-RTOS2 APIs
- FreeRTOS scheduling behaviour
- Blocking vs Timeout
- Queue based communication
- Mutex based synchronization
- Producer–Consumer architecture
- Runtime monitoring
- Practical RTOS debugging

---

# Future Improvements

Possible enhancements include:

- Interrupt-driven Producer
- DMA-based UART logging
- Real sensor integration
- UART command interface
- Timestamped logging
- Queue utilization graph
- Unit testing of queue operations

---

# Repository Structure

```
.
├── Core/
├── Drivers/
├── Middlewares/
├── README.md
├── .gitignore
└── STM32CubeMX.ioc
```

---

# Build Environment

| Tool | Version |
|------|---------|
| STM32CubeIDE | 2.x |
| STM32CubeMX | Latest |
| CMSIS-RTOS2 | Included with CubeMX |
| FreeRTOS | Included with CubeMX |

---

# Skills Demonstrated

- Embedded C
- STM32 HAL
- CMSIS-RTOS2
- FreeRTOS
- Task Scheduling
- Queue Management
- Mutex Synchronization
- Embedded Debugging
- Firmware Architecture
- Modular Embedded Design

---

# Author

**Likith R**

Embedded Firmware Engineer

LinkedIn: *(https://www.linkedin.com/in/likithr25/)*

GitHub: *(https://github.com/Likith025)*

---

# License

This project is released under the MIT License.