# SmartFinance AI 💰

A full-stack personal finance management Web with analytics & AI-based savings tips.  
Track income and expenses, visualize spending trends, and get personalized recommendations for better financial planning.

---

## Table of Contents
- [Overview](#overview)
- [Features](#features)
- [System Architecture](#system-architecture)
- [Setup & Installation](#setup--installation)
- [Usage](#usage)
- [Credits & Resources](#credits--resources)

---

## Overview
SmartFinance AI is a robust, user-friendly platform for tracking personal finances. It replaces complex spreadsheets with a modern dashboard, secure authentication, and insightful analytics. All components are containerized for easy deployment.

**Motivation:**
- Consolidate financial tracking into a single, efficient platform.
- Learn and apply best practices in full-stack development, AI integration, and Docker deployment.

---

## Features
- **User Authentication:** Secure signup/login with JWT and password hashing.
- **User-specific Data:** Each user's data is isolated and protected.
- **Expense & Income Tracking:** Add, view, and categorize transactions.
- **Responsive Dashboard:** Modern UI with charts (Recharts, MUI) and mobile-friendly design.
- **AI-based Savings Tips:** Personalized recommendations to optimize spending.
- **Export Reports:** Download income/expense reports as CSV or PDF.
- **Dark Mode Support:** Toggle between light and dark themes.
- **Dockerized:** One-command setup for local or production.

---

## System Architecture

```mermaid
graph TD
    subgraph "SmartFinance AI Frontend"
        A["React Frontend"]
    end

    subgraph "Docker Environment"
        B["Frontend Container\nNginx"]
        C["Backend Container\nNode.js/Express"]
        D["Database Container\nPostgreSQL"]
        E["Migration Container"]
    end

    subgraph "Backend Logic"
        F["Auth Routes"]
        G["Feed Routes (Protected)"]
        H["Auth Controller"]
        I["Feed Controller"]
        J["Auth Service"]
        K["Feed Service"]
        L["is-auth Middleware"]
    end
    
    subgraph "Database Schema"
        M["users Table"]
        N["transactions Table"]
        O["SQL Functions"]
        P["expense_categories Table"]
        Q["expense_types Table"]
    end

    A -- "HTTP Request" --> B
    B -- "API Calls" --> C

    C --> F & G
    F --> H
    G -- "Verifies JWT via" --> L
    L --> I
    H --> J
    I --> K
    J --> M
    K --> N & O
    E -- "Applies Schema to" --> D
    D --> M & N & O & P & Q
