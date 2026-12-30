<div align="center">

# Hide and Seek

[![CI](https://img.shields.io/github/actions/workflow/status/janamirashed/hide-and-seek/ci.yml?branch=main&style=flat-square&label=CI)](https://github.com/janamirashed/hide-and-seek/actions/workflows/ci.yml)
[![Java](https://img.shields.io/badge/Java-17-ED8B00?style=flat-square&logo=openjdk&logoColor=white)](https://www.java.com/)
[![Spring Boot](https://img.shields.io/badge/Spring_Boot-3.2-6DB33F?style=flat-square&logo=springboot&logoColor=white)](https://spring.io/projects/spring-boot)
[![Angular](https://img.shields.io/badge/Angular-20-DD0031?style=flat-square&logo=angular&logoColor=white)](https://angular.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.9-3178C6?style=flat-square&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)

<sub>
<a href="#demo"><b>Demo</b></a> &nbsp;·&nbsp;
<a href="#overview">Overview</a> &nbsp;·&nbsp;
<a href="#features">Features</a> &nbsp;·&nbsp;
<a href="#tech-stack">Tech Stack</a> &nbsp;·&nbsp;
<a href="#structure">Structure</a> &nbsp;·&nbsp;
<a href="#run-locally">Run Locally</a>
</sub>

</div>

---

A two-player zero-sum game where the computer computes optimal mixed strategies for both sides using a custom two-phase Simplex solver and Nash equilibrium from game theory.

## Overview

The game models a classic hide-and-seek scenario as a zero-sum matrix game. Given a set of hiding spots with difficulty ratings, the Spring Boot backend constructs a payoff matrix, solves for the Nash equilibrium mixed strategies via a two-phase Simplex LP, and plays rounds where user choices are resolved against the computer's optimal probability distribution. Two map modes change how the payoff matrix is constructed.

## Demo

<p align="center">
  <img src="docs/demo.gif" alt="Hide and Seek demo" width="100%">
</p>

<p align="center">
  <sub>Full-resolution 1080p video: <a href="docs/demo.mp4">docs/demo.mp4</a> &nbsp;·&nbsp; Screenshots: <a href="frontend/hide_and_seek/public/assets/">frontend/hide_and_seek/public/assets/</a></sub>
</p>

## Features

- 1D linear map mode: payoff based on spot difficulty and adjacency
- 2D grid map mode: payoff uses Manhattan distance between spots
- Nash equilibrium computation via custom two-phase Simplex solver
- Play mode: user picks a spot, computer draws from its optimal mixed strategy
- Simulation mode: run a configurable number of rounds automatically with aggregate stats
- Full payoff matrix and probability distribution displayed per round

## Tech Stack

| Layer | Technology |
| :--- | :--- |
| Backend | Java 17, Spring Boot 3.2, Maven |
| Solver | Custom two-phase Simplex (Java): LP derived from payoff matrix |
| Frontend | Angular 20, TypeScript 5.9 |
| API | RESTful HTTP (JSON) |

## Structure

<details>
<summary><b>View directory tree</b></summary>

```text
hide-and-seek/
├── .github/workflows/ci.yml
├── docs/
│   ├── demo.gif
│   └── demo.mp4
├── backend/
│   ├── pom.xml
│   └── src/
│       ├── main/java/hns/
│       └── test/java/hns/
└── frontend/hide_and_seek/
    ├── angular.json
    ├── package.json
    ├── public/assets/           # Map & UI screenshots, audio
    └── src/app/
        ├── components/          # Linear map, 2D map, results, spot setup/data
        ├── models/              # Game settings, spots, results
        └── services/            # Game data & solver API services
```

</details>

## Run Locally

**Prerequisites:** Java 17+, Maven, Node.js 18+

**Backend**
```bash
cd backend
mvn spring-boot:run
```
API available at `http://localhost:8080`.

**Frontend**
```bash
cd frontend/hide_and_seek
npm install
npm start
```
App available at `http://localhost:4200`.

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
