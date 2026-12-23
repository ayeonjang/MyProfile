
---
title: "Robot Experiment Manager"
date: 2026-12-15T10:00:00+09:00
draft: false
slug: robot-experiment-manager
description: "A web application for organizing robotic experiments and managing experimental data"
summary: "A React-based platform for managing robot experiments, with Firebase authentication, Firestore data storage, and a Node.js/Express authentication API."
featured: true
link: "https://github.com/ayeonjang/robot-experiment-manager"
tags:
  - React
  - Firebase
  - Firestore
  - Node.js
  - Express
  - Web Application
  - Design Patterns
---

## Project Overview

Robot Experiment Manager is a web application designed to organize and manage robotic experiments in one place. The project was developed as an individual web service term project, with an emphasis on applying software design patterns to a practical robotics-related workflow.

## Key Features

- **Dashboard:** Provides an overview of experiment activity and recent experiment records.
- **Experiment Management:** Supports creating and viewing robot experiment records.
- **Results:** Provides a dedicated area for reviewing experiment results.
- **Authentication:** Uses Firebase Authentication for user sign-in and registration.
- **Data Storage:** Uses Cloud Firestore to store experiment data.
- **Server-side Token Verification:** Uses a Node.js and Express API with Firebase Admin SDK to verify Firebase ID tokens on protected requests.

## Technical Implementation

- Built the frontend with React and Vite.
- Integrated Firebase Authentication and Cloud Firestore.
- Implemented a Node.js/Express server and Firebase Admin-based authentication middleware.
- Connected the frontend to the protected authentication endpoint using a Firebase ID token.
- Applied at least eight design patterns as part of the course project requirements and documented their roles in the project report.

## What I Learned

Through this project, I practiced structuring a full-stack web application, connecting frontend authentication with server-side token verification, and managing application data with Firestore. I also gained experience applying and documenting design patterns in a working software project.

## Technologies Used

React, Vite, Firebase Authentication, Cloud Firestore, Node.js, Express, Firebase Admin SDK, JavaScript.

## Project Screenshots

### Login
![Login](/images/projects/robot-experiment-manager/login.webp)

### Dashboard
![Dashboard](/images/projects/robot-experiment-manager/dashboard.webp)

### Experiment Management
![Experiments](/images/projects/robot-experiment-manager/experiments.webp)

### Create New Experiment
![New Experiment](/images/projects/robot-experiment-manager/new-experiment.webp)

### Results
![Results](/images/projects/robot-experiment-manager/results.webp)

## Project Report

[View Robot Experiment Manager Project Report (PDF)](/reports/robot-experiment-manager-report.pdf)

