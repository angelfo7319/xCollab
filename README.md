
# xCollab | Workflow Management System

![PHP](https://img.shields.io/badge/PHP-777BB4?style=for-the-badge&logo=php&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)

## Project Overview

xCollab is a web-based task and workflow management application designed to improve team organization, productivity, accountability, and collaboration.

The project involved maintaining, debugging, and improving an existing application developed by previous software engineering teams. The primary objective was to resolve existing system errors, improve database relationships, enhance application functionality, and provide a more efficient user experience.

## Project Information

- **Institution:** SUNY New Paltz
- **Course:** CPS 485 – Projects
- **Semester:** Fall 2024
- **Team ID:** 3t-f24
- **Developers:** Joseph Arias and Angel Flores
- **Project Type:** Collaborative Software Engineering Project

## Technologies Used

### Frontend
- HTML5
- CSS3
- JavaScript
- W3.CSS
- AJAX

### Backend
- PHP
- MySQL
- SQL
- phpMyAdmin
- PHPMailer

### Software Engineering Concepts
- Client-server architecture
- Relational database design
- Session management
- Role-based access control
- Dynamic content routing
- Legacy code maintenance
- Debugging and functional testing
- System architecture and sequence diagrams

## Application Features

The original application included the following features.

### Job and Task Management

- Create and manage jobs and individual tasks.
- Assign tasks to users.
- Establish deadlines and instructions.
- Track active, paused, and completed jobs.
- View jobs through list, board, and graph interfaces.
- Manage job and task templates.
- Archive completed jobs and tasks.

### User Management

- Administrator, supervisor, and employee account roles.
- User creation and management.
- User search and filtering.
- Account validation and session management.
- Automatic logout after inactivity.

### Messaging System

- Create and send internal messages.
- View inbox and sent messages.
- Archive and delete messages.
- Search messages by sender, recipient, subject, or content.

### Additional Application Components

- Dynamic form management.
- File management.
- Company and industry management.
- Account settings.
- Calendar navigation.

## Development Objectives

The development team focused on improving an existing codebase rather than building an entirely new application.

Key areas of improvement included:

- Repairing administrative user management tools.
- Improving job, task, and template functionality.
- Enhancing graphical workflow visualization.
- Improving database relationships and data integrity.
- Introducing primary keys, foreign keys, and auto-incrementing identifiers.
- Improving application navigation.
- Identifying and resolving existing software defects.

## System Architecture

The application follows a client-server architecture consisting of three primary layers:

1. **Presentation Layer:** HTML, CSS, and JavaScript provide the user interface and interactive components.
2. **Application Layer:** PHP processes requests, manages sessions, routes application content, and handles business logic.
3. **Data Layer:** MySQL stores user accounts, jobs, tasks, messages, and related application records.

Detailed system architecture and sequence diagrams are available in the final project presentation.

## Database Design

The project focused on improving relational database structure and maintaining relationships between application entities.

Examples include:

| Entity | Primary Key | Relationship |
|---|---|---|
| Users | UID | Stores user account information |
| Jobs | Job_ID | Associated with users through UID |
| Steps | Task_ID | Associated with jobs through Job_ID |

Database improvements focused on primary keys, foreign keys, auto-incrementing identifiers, and SQL data retrieval through relational joins.

## Testing and Quality Assurance

Functional testing was conducted during the original development process to evaluate application behavior.

Test scenarios included:

- Creating, viewing, and deleting messages.
- Filtering jobs by active, paused, and completed status.
- Updating individual task statuses.
- Creating and assigning new tasks.
- Creating and searching for user accounts.
- Verifying application navigation and interface updates.

Testing procedures and application screenshots are documented in the final presentation.

## Final Project Presentation

The final academic presentation provides a more comprehensive overview of the original application and development process.

[View Final Project Presentation](./Final%20Presentation%20%281%29.pptx)

The presentation includes:

- Project objectives and problem statement.
- System architecture diagram.
- Application sequence diagram.
- Relational database design.
- Application screenshots.
- Functional testing procedures.
- Technologies used.
- Development challenges and lessons learned.

## Security and Repository Availability

This repository is a public portfolio edition of the original academic project.

Security-sensitive files and configuration information are excluded from the public distribution to prevent the exposure of confidential information, including:

- Database usernames and passwords.
- SMTP authentication credentials.
- Email account passwords and private recipient information.
- Institution-specific server configurations.
- Internal deployment information.
- Sensitive configuration and credential files.

Third-party library files, redundant development files, and unnecessary dependencies are also excluded where appropriate.

The original project utilized institution-hosted infrastructure and dependencies that are not fully reproduced in this repository.

The available source code represents an earlier development snapshot. Therefore, some features demonstrated in the final presentation may not be present or fully functional in this public version.

This repository is intended for educational documentation and technical portfolio review rather than production deployment.

## Development Challenges

Working with an existing application introduced several technical challenges:

- Understanding an unfamiliar legacy codebase.
- Maintaining functionality across different coding styles.
- Identifying deprecated and redundant files.
- Resolving database relationship and integrity issues.
- Debugging interactions between frontend and backend components.
- Improving navigation and dynamic file references.

These challenges provided practical experience in software maintenance, collaborative development, debugging, and working with existing software systems.

## Future Improvements

- Implement prepared SQL statements throughout the application.
- Store sensitive credentials using environment variables.
- Strengthen authentication and authorization mechanisms.
- Introduce automated unit and integration testing.
- Standardize project structure and coding conventions.
- Modernize dependency management.
- Improve application documentation and deployment portability.

## Acknowledgments

This project was developed collaboratively as part of the Fall 2024 CPS 485 Projects course at SUNY New Paltz.

Credit is also given to previous development teams who contributed to the original xCollab application and to the maintainers of the open-source libraries utilized throughout the project.
