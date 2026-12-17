# Exam Generation and Analysis System

A sponsored capstone platform for generating, grading and analyzing optically marked exams.

> This is a showcase repository. The source code lives in a private course repository; this page describes the project, its architecture and my part in it. It contains no student data.

## What it does

Instructors who run optically marked multiple-choice exams usually juggle question lists, answer keys, scan results and spreadsheets. This system puts the whole exam cycle in one web application:

- Build exams from reusable question banks
- Generate multiple exam versions, with answer keys mapped to each version
- Import marked results from optical mark scanning
- Analyze how the exam performed: reliability, how each question performed, and patterns in how students responded
- Administer users, with a first-administrator setup flow and encrypted database backup and restore

## Who it is for

Instructors who create and mark multiple-choice exams, and the administrators who manage accounts and keep the system healthy.

## Stack

Python, FastAPI, PostgreSQL, React, Docker (Docker Compose), Alembic for schema migrations.

## My role and the team

Software engineering capstone (COSC 499), May to August 2026, in a **team of 5** working for a sponsor.

My part:

- Engineered the analytics APIs for exam reliability, question performance and response-pattern analysis
- Built the encrypted database backup and restore workflow
- Built the administrator onboarding workflow
- Containerized the system with Docker Compose and managed schema migrations with Alembic
- Authored 236 commits

## Outcomes

- About 22,900 lines of code across the team's codebase
- 150+ REST endpoints
- 300+ automated tests

## Architecture

```mermaid
flowchart LR
    I[Instructor or administrator] --> F[React frontend]
    F -->|REST API| B[FastAPI backend]
    B --> P[(PostgreSQL)]
    B --> X[Analytics: reliability, question performance, response patterns]
    B --> K[Encrypted backup and restore]
    M[Alembic migrations] --> P
    subgraph Docker Compose
        F
        B
        P
    end
```

- The React frontend calls a FastAPI backend over REST.
- PostgreSQL stores question banks, exams, versions, results and accounts. Alembic keeps the schema versioned.
- The analytics layer reads imported results and serves reliability, per-question and response-pattern views.
- The whole stack starts with Docker Compose, so a fresh deployment is one setup step plus creating the first administrator.

## Status and dates

Completed term project, May 2026 to August 2026. The team's repository is private because it belongs to a course organization.

## Links

- Portfolio: https://ceoportfolio.vercel.app
- LinkedIn: https://www.linkedin.com/in/gabrielunigwe
