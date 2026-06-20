# STM32 FreeRTOS Task Management Framework

Designed and implemented a task management framework for STM32 microcontrollers using FreeRTOS to demonstrate multitasking, inter-task communication, synchronization mechanisms, and real-time scheduling. Developed core modules including Task Manager, Queue Manager, Semaphore Handler, Software Timers, and Event Management. Verified functionality through software simulation and task execution analysis.

## Overview

Designed and implemented a FreeRTOS-based task management framework for STM32 microcontrollers. The project focuses on understanding multitasking concepts, task scheduling, synchronization mechanisms, and inter-task communication. The framework demonstrates how multiple tasks interact and share resources in real-time embedded systems.

## Project Objectives

* Understand FreeRTOS kernel architecture.
* Implement multiple concurrent tasks.
* Demonstrate inter-task communication mechanisms.
* Implement synchronization using semaphores and mutexes.
* Analyze task execution and scheduling behavior.
* Gain hands-on experience with real-time embedded systems.

## Key Features

### Developed a task management framework supporting:

* Multitasking using FreeRTOS
* Priority-based scheduling
* Task creation and deletion
* Task suspension and resumption
* Queue-based communication
* Binary semaphores
* Mutexes for resource protection
* Software timers
* Event handling
* Periodic task execution

### Designed and integrated core modules including:

* Task Manager
* Queue Manager
* Semaphore Handler
* Mutex Manager
* Software Timer Module
* Event Handler
* Logger Module
* System Monitor

### Implemented task states:

* Ready
* Running
* Blocked
* Suspended

### Functional capabilities:

* Dynamic task creation
* Inter-task communication
* Resource synchronization
* Periodic task execution
* Event-driven operation
* CPU utilization monitoring
* System health monitoring

## System Architecture

The framework consists of multiple application tasks managed by the FreeRTOS kernel. Tasks communicate using queues and synchronize access to shared resources through semaphores and mutexes. Software timers and event handlers enable periodic and event-driven execution.

## STM32 FreeRTOS Framework Architecture

<img width="4188" height="2952" alt="image" src="https://github.com/user-attachments/assets/6308acbd-41d2-4732-add7-e86369551d2b" />

## Core Modules

### Task Manager

Handles task creation, deletion, suspension, and priority management.

### Queue Manager

Provides inter-task communication using FreeRTOS queues.

### Semaphore Handler

Implements synchronization mechanisms using binary semaphores.

### Mutex Manager

Protects shared resources and prevents race conditions.

### Software Timer Module

Provides periodic execution and timeout management.

### Event Handler

Processes asynchronous events and task notifications.

### Logger Module

Records system activity and task execution information.

### System Monitor

Tracks CPU usage, task status, and system health.

## Task States

The framework manages tasks through the following states:

* Ready
* Running
* Blocked
* Suspended

## Inter-Task Communication

The framework supports:

* Queues
* Binary Semaphores
* Mutexes
* Task Notifications
* Event Groups

## Scheduling Mechanism

### Priority-Based Scheduling

The scheduler always executes the highest-priority ready task.

### Time Slicing

Tasks with equal priorities share CPU time using round-robin scheduling.


## Directory Structure

```text
STM32-FreeRTOS-Task-Management-Framework
│
├── Core
│   ├── Src
│   │   ├── main.c
│   │   ├── freertos.c
│   │   ├── task_manager.c
│   │   ├── queue_manager.c
│   │   ├── semaphore_handler.c
│   │   ├── mutex_manager.c
│   │   ├── timer_manager.c
│   │   └── logger.c
│   │
│   └── Inc
│       ├── task_manager.h
│       ├── queue_manager.h
│       ├── semaphore_handler.h
│       ├── mutex_manager.h
│       ├── timer_manager.h
│       └── logger.h
│
├── test
│   ├── queue_test.c
│   ├── semaphore_test.c
│   └── scheduler_test.c
│
├── docs
│   ├── architecture.png
│   ├── task_state_diagram.png
│   ├── queue_flow.png
│   └── execution_trace.png
│
└── README.md
```

## Verification

Performed functional verification to validate:

* Task scheduling behavior
* Queue communication
* Semaphore synchronization
* Mutex protection
* Software timer execution
* Event handling
* Resource sharing mechanisms

## Tools & Technologies

* Embedded C
* STM32
* FreeRTOS
* STM32CubeIDE
* GCC
* Git
* GitHub
* Real-Time Embedded Systems

## Applications

This framework can be applied in:

* Battery Management Systems (BMS)
* EV Chargers
* Industrial Automation
* IoT Devices
* Smart Lighting Systems
* Sensor Monitoring Applications
* Automotive Embedded Systems

## Learning Outcomes

Through this project, I gained practical understanding of:

* FreeRTOS kernel architecture
* Multitasking concepts
* Inter-task communication
* Queue management
* Semaphores and mutexes
* Software timers
* Event-driven programming
* Resource synchronization
* Real-time scheduling mechanisms

## Outcome

Successfully demonstrated a FreeRTOS-based task management framework for STM32 microcontrollers and gained hands-on experience in multitasking, synchronization mechanisms, inter-task communication, and real-time embedded software design. This project strengthened practical knowledge of FreeRTOS concepts commonly used in industrial and automotive embedded applications.

## Future Enhancements

The following features can be incorporated to further enhance the framework:

* Message Buffers
* Stream Buffers
* Event Groups
* Dynamic Memory Allocation
* CPU Load Measurement
* Stack Overflow Detection
* Watchdog Monitoring
* Low Power Modes
* CAN Communication Integration
* BLE Communication Support

