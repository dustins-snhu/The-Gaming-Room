# The-Gaming-Room
SNHU CS-230 Project



CS 230 – README
This repository contains my completed software design document for The Gaming Room, a client seeking to expand their existing game, Draw It or Lose It, into a distributed, web‑based application. The project required analyzing the client’s needs, evaluating platform options, and designing a scalable architecture capable of supporting multiple teams, players, and sessions across different operating systems.

Summary of the Client and Their Requirements
The Gaming Room is a company that currently offers Draw It or Lose It as a single‑platform game and wants to expand it into a web‑based, multi‑user application. Their core requirements include:

Supporting multiple teams and players across different platforms

Preserving the original gameplay structure (four one‑minute rounds, progressive image rendering, timed guessing)

Enforcing unique game and team names

Guaranteeing only one instance of the game service exists in memory

Designing a distributed architecture suitable for hosting on modern server platforms

Ensuring scalability, maintainability, and cross‑platform accessibility

As stated in the design document:

“The Gaming Room would like to expand its existing game… into a web‑based, distributed application that can support multiple teams and players across different platforms.”

What I Did Well in the Documentation
I excelled at clearly explaining the domain model and object‑oriented design, especially the relationships between Game, Team, Player, and the singleton GameService. The document communicates how inheritance, encapsulation, and unique identifiers work together to enforce the client’s constraints. For example:

“Game, Team, and Player classes all inherit from Entity… supporting the requirements for unique identifiers, unique names, and centralized control over game state.”

This section demonstrates strong architectural reasoning and shows how the design directly supports the client’s needs.

How the Design Document Helped During Development
Working through the design document forced me to think through structure before implementation, which made the coding phase significantly easier. Defining the domain model, constraints, and architecture upfront meant that when I began writing Java classes, the relationships and responsibilities were already clear.

The process also helped ensure consistency—especially around the singleton GameService, unique naming rules, and how lists of teams and players should be managed.

What I Would Revise and Improve
If I were to revise one part of the document, I would refine the System Architecture View section. Although the course did not require detailed content there, expanding it with diagrams or a clearer description of the communication flow between NGINX, the Blazor front end, and the Java backend would strengthen the document for real‑world use.

I would also consider adding sequence diagrams to illustrate gameplay flow and API interactions.

Interpreting and Implementing User Needs
I interpreted the user’s needs by focusing on the core gameplay experience and the technical constraints required to support it in a distributed environment. The client needed:

Unique names

Multi‑team support

Cross‑platform access

A single authoritative game service

Reliable state management

These needs directly shaped the architecture, such as choosing a relational database for consistency:

“A relational database… ensures that unique identifiers and naming constraints remain consistent across sessions.”

Considering user needs is essential because the design must support both the gameplay experience and the long‑term maintainability of the system. Ignoring user needs leads to brittle systems that fail under real‑world usage.

My Approach to Software Design and Future Strategies
My approach centered on object‑oriented analysis, domain modeling, and evaluating platform tradeoffs. I focused on:

Identifying core entities and their relationships

Enforcing constraints through design patterns (e.g., singleton)

Separating concerns across tiers (presentation, application, data)

Evaluating hosting platforms for scalability and cost

Designing for distributed systems and network variability

In future projects, I would continue using:

UML modeling to clarify relationships early

Architectural evaluation matrices to compare platforms

Iterative refinement of constraints before coding

Early identification of scalability and security requirements

These strategies help ensure the design is robust, maintainable, and aligned with user expectations.
