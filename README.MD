# Synaptica

> Human Performance Intelligence Platform

Synaptica is an event-driven analytics platform designed to understand the relationship between physiological state, behavior, environment, and performance.

The platform collects telemetry from multiple sources—including gaming, wearable devices, productivity tools, learning platforms, and future integrations—to build a unified model of human performance over time.

Rather than simply tracking activity, Synaptica aims to answer a deeper question:

> What conditions consistently produce peak performance?

---

## Vision

Modern applications track isolated metrics.

Health applications track sleep and heart rate.

Productivity applications track tasks and output.

Gaming applications track kills, deaths, and rankings.

Synaptica combines these domains into a unified performance model.

The goal is to discover how recovery, stress, focus, workload, habits, and environment influence real-world outcomes.

Examples:

* Does sleep quality affect gaming performance?
* Does recovery influence coding productivity?
* What physiological state produces peak aim?
* What conditions predict burnout?
* What factors consistently lead to high performance?

Over time, Synaptica aims to become a personalized performance intelligence system.

---

## Core Philosophy

### Everything Is An Event

Every activity within Synaptica is represented as an event.

Examples include:

* Kill
* Death
* Match Start
* Match End
* Heart Rate Sample
* Sleep Session
* Coding Session
* Git Commit
* Study Session
* Exercise Session

These events create a timeline of behavior and performance.

---

### Data Before Intelligence

The platform prioritizes collecting high-quality longitudinal data before generating insights.

Single events provide little value.

Years of synchronized telemetry reveal patterns that cannot be observed manually.

---

### Platform First

Synaptica is not a gaming application.

Gaming is simply the first data source.

The architecture is designed to support any performance-related telemetry source.

---

## Architecture

Synaptica follows a modern analytics architecture inspired by large-scale data platforms.

```text
Sources
    ↓
Ingestion
    ↓
Bronze Layer
    ↓
Silver Layer
    ↓
Gold Layer
    ↓
Dashboards
    ↓
ALISA
```

---

## Technology Stack

### Frontend

* React
* Electron
* TypeScript

### Backend

* Django
* Django REST Framework
* WebSockets

### Databases

#### PostgreSQL

Used for:

* Users
* Authentication
* Devices
* Configuration
* Metadata
* Permissions

#### ClickHouse

Used for:

* Event Storage
* Time-Series Analytics
* Aggregations
* Data Warehouse Workloads

### Analytics

* Python
* Pandas
* Machine Learning
* Statistical Analysis

---

## Data Layers

### Bronze Layer

Raw source data.

No transformations.

Examples:

* Raw Overwolf payloads
* Raw wearable telemetry
* Raw API responses

Purpose:

* Preservation
* Auditing
* Replayability

---

### Silver Layer

Normalized and validated data.

Examples:

* Performance Events
* Biometric Samples
* Sessions

Purpose:

* Standardization
* Cross-source compatibility

---

### Gold Layer

Business-ready analytics and insights.

Examples:

* Daily Performance Metrics
* Recovery Scores
* Readiness Scores
* Sleep Correlations
* Gaming Performance Metrics
* Productivity Metrics

Purpose:

* Dashboards
* Analytics
* ALISA Intelligence Layer

---

## Nodes

### Gaming Node

Collects gaming-related telemetry.

Potential sources:

* Overwolf
* Game APIs
* Video Analytics
* Computer Vision

Example metrics:

* Kills
* Deaths
* Assists
* Headshot Percentage
* Combat Score
* Match Outcomes

---

### Wearable Node

Collects biometric data.

Potential sources:

* Samsung Galaxy Watch
* Wear OS
* Health Connect

Example metrics:

* Heart Rate
* Heart Rate Variability (HRV)
* Sleep
* Stress
* Activity

---

### Work Node

Collects productivity-related events.

Potential integrations:

* GitHub
* VS Code
* Jira
* Calendar Systems

---

### Learning Node

Collects educational and training-related events.

Potential integrations:

* Learning Platforms
* Study Sessions
* Reading Sessions
* Practice Exams

---

## ALISA

ALISA is the intelligence layer of Synaptica.

Its purpose is to transform analytics into personalized insights.

Future capabilities may include:

* Pattern Detection
* Performance Analysis
* Burnout Prediction
* Readiness Scoring
* Personalized Recommendations
* Natural Language Querying

Example:

> Why has my performance decreased this week?

> What conditions produced my best gaming sessions?

> How does recovery affect my productivity?

---

## Current Focus

The project is currently in the research and prototyping phase.

Current objectives:

* Gaming Node Development
* Valorant Event Collection
* Overwolf Integration Research
* Wearable Data Acquisition
* Event Warehouse Design
* Bronze/Silver/Gold Architecture

---

## Long-Term Goal

Create a continuously evolving system capable of understanding and improving human performance through data, analytics, and personalized intelligence.

The objective is not to measure activity.

The objective is to understand performance.
