# Welcome to the [PlexShare](https://github.com/ishwargov/PlexShare) wiki!

## Introduction
**PlexShare** aims to be a lab session monitoring application that allows an instructor and students to interact, collaborate and share content in the form of chat messages and files. It will also support a digital whiteboard and screensharing options. This is a project that is being done as a part of IIT Palakkad's **CS5617 (Software Engineering)** course for the year of 2022.

On this page, you will find details about:
 - [Project Goals](https://github.com/ishwargov/PlexShare/wiki#project-goals)
 - [Current Processes / Workflows / Guidelines (including Source Depot maintenance)](https://github.com/ishwargov/PlexShare/wiki#workflows)
 - [Project Management Details](https://github.com/ishwargov/PlexShare/wiki#project-management-details)

## Project Goals
As mentioned in the introduction, the end goal of the project is to develop a fully functional lab session monitoring application. To achieve this, multiple teams have been formed, each tasked with creating a specific module core to the project:
```
1. Networking Team
2. UX Team
3. Dashboard Team
4. Content Team
5. Screenshare Team
6. Whiteboard Team 
7. Cloud Team
```

The Leadership Team (comprising of the Project Manager and Technical Architect) is responsible for overseeing the above 7 teams.

Loosely adhering to the Waterfall SDLC, the project timeline can be divided into the following phases:
```
i)   Writing detailed technical specifications (design docs).
ii)  Coding the individual components / modules.
iii) Integration of the modules.
iv)  Fine-tuning, testing & finalisation of code. 
```

## Workflows + Guidelines
[GitHub](https://github.com/) will be used for version control & development.
We will be using the below hierarchy:

![CS5617_Project_Wiki_Hierarchy](https://user-images.githubusercontent.com/67233931/195970392-aaff0c46-9611-495c-bdce-beb1257883fd.png)

 - The [main repository](https://github.com/ishwargov/PlexShare) is maintained by the **Leadership Team**.
 - The repositories immediately down the hierarchy are *direct* forks of the main repository and are maintained by **team leads**.
 - The repositories further down are *direct forks* of the team leads' repositories and are maintained by the corresponding **team members**.

In particular:
### Team Members
 - Fork the repository of their respective team leads.
 - Create an issue in their lead's repository for every feature implementation, if possible.
 - Make pull requests (PRs) in their lead's repository, associated with any correspondingly defined issues.
 - Perform *sufficient unit testing* before making PRs.

### Team Leads
 - Fork the main repository.
 - Review code before accepting PRs from fellow team members.
 - Create an issue in the main repository for every feature implementation, if possible.
 - Make pull requests (PRs) in the main repository, associated with any correspondingly defined issues.
 - Perform *sufficient regression testing* before making PRs.

### Leadership
 - Review code before accepting PRs from fellow team leads (and make final decisions).

## Project Management Details

[Azure Boards](https://dev.azure.com/IIT-PKD/Software-Engineering)