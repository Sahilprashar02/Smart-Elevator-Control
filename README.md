# Smart Elevator Control System

A comprehensive backend architecture designed for managing, monitoring, and optimizing elevator operations within modern building complexes. This system provides a robust data model to handle real-time requests, elevator logistics, maintenance scheduling, and energy analysis.

## 🚀 Overview

The **Smart Elevator Control System** is built to bridge the gap between building infrastructure and intelligent automation. It focuses on:
- **Efficiency**: Optimized ride assignments to reduce wait times.
- **Sustainability**: Tracking energy usage per trip.
- **Maintenance**: Detailed logging of service records and elevator health.
- **Safety**: Real-time alert systems and status monitoring.

## 🏗️ System Architecture

The core of the system is a relational database model that captures the intricate relationships between buildings, their shafts, and the elevators operating within them.

### Key Entities
- **Buildings & Floors**: Hierarchical mapping of infrastructure.
- **Elevators & Shafts**: Real-time state tracking (direction, current floor, door state).
- **Requests & Assignments**: Lifecycle management of passenger calls from request to fulfillment.
- **Performance Logs**: Detailed metrics on trip duration and energy consumption.
- **Maintenance & Alerts**: Proactive health management and incident reporting.

## 📊 Database Schema

The following diagram illustrates the relationship between the core entities:

![ER Diagram](./docs/project_image-000.jpg)

### Tables Overview
- `buildings`: Stores building metadata and location settings.
- `floors`: Defines floor levels and properties.
- `elevators`: Tracks capacity, speed, and real-time operational status.
- `requests`: Captures passenger trip intent (floor and direction).
- `ride_logs`: Records historical data for analytics and billing.
- `maintenance_records`: Tracks service history and operational costs.

## 🛠️ Getting Started

### Prerequisites
- PostgreSQL / MySQL (or any relational database)
- Git

### Installation
1. Clone the repository:
   ```bash
   git clone git@github.com:Sahilprashar02/Smart-Elevator-Control.git
   ```
2. Navigate to the project directory:
   ```bash
   cd Smart-Elevator-Control
   ```

## 📈 Future Roadmap
- [ ] Integration with IoT sensors for real-time load detection.
- [ ] AI-driven predictive maintenance.
- [ ] Energy optimization algorithms for peak hours.
- [ ] Mobile app integration for contactless elevator calling.

---
*Developed as part of the Sahil Prashar Portfolio.*
