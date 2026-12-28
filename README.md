<div align="center">

# Hide and Seek

**A two-player zero-sum game where the computer computes optimal mixed strategies for both sides using a custom two-phase Simplex solver and Nash equilibrium from game theory.**

[![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)](https://www.java.com/)
[![Spring Boot](https://img.shields.io/badge/Spring%20Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white)](https://spring.io/projects/spring-boot)
[![Angular](https://img.shields.io/badge/Angular-DD0031?style=flat-square&logo=angular&logoColor=white)](https://angular.dev/)

<sub>
<a href="#overview">Overview</a> &nbsp;·&nbsp;
<a href="#screenshots">Screenshots</a> &nbsp;·&nbsp;
<a href="#features">Features</a> &nbsp;·&nbsp;
<a href="#tech-stack">Tech Stack</a> &nbsp;·&nbsp;
<a href="#running-locally">Run Locally</a>
</sub>

</div>

---

## Overview

The game models a classic hide-and-seek scenario as a zero-sum matrix game. Given a set of hiding spots with difficulty ratings, the backend constructs a payoff matrix, solves for the Nash equilibrium mixed strategies via a two-phase Simplex LP, then plays rounds where user choices are resolved against the computer's optimal probability distribution. Two map modes change how the payoff matrix is constructed.

---

## Screenshots

<div align="center">
  <img src="frontend/hide_and_seek/public/assets/main_interface_1D.png" width="49%" alt="1D Linear Map" />
  <img src="frontend/hide_and_seek/public/assets/main_interface_2D.png" width="49%" alt="2D Grid Map" />
</div>

---

## Features

- 1D linear map mode: payoff based on spot difficulty and adjacency
- 2D grid map mode: payoff uses Manhattan distance between spots
- Nash equilibrium computation via custom two-phase Simplex solver
- Play mode: user picks a spot, computer draws from its optimal mixed strategy
- Simulation mode: run configurable number of rounds automatically with aggregate stats
- Full payoff matrix and probability distribution displayed per round

---

## Tech Stack

| Layer | Technology |
| :--- | :--- |
| Backend | Java 17, Spring Boot 3.2.5, Maven |
| Solver | Custom two-phase Simplex (Java): LP derived from payoff matrix |
| Frontend | Angular 17+, TypeScript |
| API | RESTful HTTP (JSON) |

---

## Running Locally

**Prerequisites:** Java 17+, Maven, Node.js 18+

**Backend**
```bash
cd backend/hide-and-seek
./mvnw spring-boot:run
```
API available at `http://localhost:8080`

**Frontend**
```bash
cd frontend/hide_and_seek
npm install
npm run start
```
App available at `http://localhost:4200`

---

## Authors

Jana Rashed · Yousef Walid · Nour El Atawy

---

<div align="center">
<sub>
<strong>Jana Rashed</strong> &nbsp;·&nbsp;
<a href="https://github.com/janamirashed">GitHub</a> &nbsp;·&nbsp;
<a href="https://www.linkedin.com/in/jana-rashed/">LinkedIn</a> &nbsp;·&nbsp;
<a href="https://janamirashed.github.io/my-portfolio/">Portfolio</a>
</sub>
</div>
