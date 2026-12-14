# SEN 2101: SOFTWARE ENGINEERING PRINCIPLES

# TOPIC 1: INTRODUCTION TO SOFTWARE ENGINEERING

## 1.1 Meaning of Software Engineering

Software engineering is the systematic, disciplined and measurable approach used in the development, operation, testing and maintenance of software systems.

It applies engineering principles to software development to ensure that software is reliable, efficient, secure, maintainable and capable of meeting user requirements.

Software engineering involves more than writing code. It includes understanding a problem, gathering requirements, designing a solution, implementing it, testing it and maintaining it after deployment.

## 1.2 Meaning of Software

Software refers to a collection of computer programs, procedures, data and related documentation that instructs a computer to perform specific tasks.

Software can be classified into:

1. **System software:** Manages computer hardware and provides a platform for applications. Examples include Windows and Linux.
2. **Application software:** Helps users perform specific tasks. Examples include Microsoft Word, banking applications and hospital management systems.
3. **Programming software:** Provides tools used by developers to create other software. Examples include compilers, code editors and debuggers.
4. **Embedded software:** Controls devices such as vehicles, washing machines and medical equipment.

## 1.3 Programming versus Software Engineering

Programming mainly involves writing instructions that a computer can execute.

Software engineering is broader because it covers the complete software development process, including planning, requirements analysis, design, programming, testing, deployment and maintenance.

Programming is therefore one important activity within software engineering.

## 1.4 The Software Crisis

The software crisis refers to the difficulties experienced in developing and maintaining software systems as their size and complexity increased.

Common problems include:

- Projects exceeding their budgets.
- Delayed software delivery.
- Software that does not meet user requirements.
- Frequent system failures.
- Poor software quality.
- Difficulties maintaining existing systems.
- Inadequate documentation.

Software engineering emerged as a disciplined approach to address these challenges.

## 1.5 Characteristics of Good Software

Good software should have the following characteristics:

1. **Reliability:** Performs its intended functions consistently without unexpected failure.
2. **Efficiency:** Uses resources such as memory, processing power and time effectively.
3. **Usability:** Is easy for users to understand and operate.
4. **Maintainability:** Can be modified, corrected and improved when necessary.
5. **Security:** Protects information and prevents unauthorized access.
6. **Scalability:** Can handle increased users, data or workloads.
7. **Portability:** Can operate across different environments with minimal modification.

## 1.6 Importance of Software Engineering

Software engineering is important because it:

- Improves software quality.
- Reduces development risks.
- Supports effective project management.
- Encourages proper documentation.
- Makes software easier to maintain.
- Helps developers meet user requirements.
- Improves collaboration among development teams.

## 1.7 Professional Ethics in Software Engineering

Software engineers have professional responsibilities to users, employers, clients and society.

Important ethical principles include:

- **Confidentiality:** Protecting private information belonging to clients and users.
- **Competence:** Accepting work that one has the necessary skills to perform.
- **Honesty:** Providing accurate information about software capabilities and limitations.
- **Respect for intellectual property:** Avoiding unauthorized use of copyrighted software and other people's work.
- **Privacy:** Protecting personal information collected by software systems.
- **Public interest:** Ensuring that software does not unnecessarily harm individuals or society.

Professional guidance can be found in the ACM Code of Ethics and the IEEE Code of Ethics.

## 1.8 Practical Example

Consider a clinic that wants to replace its manual appointment book with a computerized appointment scheduling system.

A software engineer must understand the clinic's problems, identify user requirements, design the system, develop the application, test its functionality and maintain it.

Simply writing code without understanding how the clinic operates could result in a system that does not solve the actual problem.

## Topic 1 Summary

Software engineering applies systematic engineering principles throughout the software lifecycle. It aims to produce software that satisfies user requirements while maintaining quality, reliability, security and efficiency.

---

# TOPIC 2: SOFTWARE DEVELOPMENT PROCESS MODELS

## 2.1 Meaning of a Software Development Process

A software development process is a structured set of activities followed when creating and maintaining a software system.

It provides a framework that guides developers from the identification of a problem to the delivery and maintenance of a solution.

## 2.2 Software Development Life Cycle (SDLC)

The Software Development Life Cycle is a structured process used to develop software systems.

The main stages include:

### 1. Planning and Feasibility Study

The development team identifies the problem, defines project objectives and determines whether the proposed system is practical.

The team considers technical, economic, operational, legal and scheduling factors.

### 2. Requirements Analysis

The development team gathers information from stakeholders to understand what the system should do.

Requirements are classified into functional and non-functional requirements.

### 3. System Design

The requirements are translated into a technical plan.

Design activities include database design, interface design, system architecture and selection of technologies.

### 4. Implementation

Developers write the actual program code using appropriate programming languages, frameworks and development tools.

### 5. Testing

The system is examined to identify defects and confirm that it meets the specified requirements.

### 6. Deployment

The completed system is installed and made available to its intended users.

### 7. Maintenance

The system is monitored, corrected and improved after deployment.

## 2.3 Software Development Process Models

A process model describes how software development activities are organized and performed.

### A. Waterfall Model

The Waterfall Model follows a sequential approach in which development progresses through defined stages.

Each phase is generally completed before the next phase begins.

**Advantages:**
- Easy to understand and manage.
- Provides clear documentation.
- Suitable for projects with stable requirements.

**Disadvantages:**
- Changes can be expensive.
- Users may only see the completed system late in development.
- Errors in early requirements may affect later stages.

### B. V-Model

The V-Model is an extension of the Waterfall approach that connects each development stage with a corresponding testing activity.

For example, requirements analysis is associated with acceptance testing, while system design is associated with system testing.

**Advantages:**
- Encourages early test planning.
- Provides clear verification and validation activities.
- Suitable for systems with strict quality requirements.

**Disadvantages:**
- Changes can be difficult to accommodate.
- Less flexible when requirements change frequently.

### C. Incremental Model

The Incremental Model develops software in smaller functional sections called increments.

Each increment adds new capabilities until the complete system is developed.

**Advantages:**
- Users receive useful functionality early.
- Feedback can guide later development.
- Easier to manage smaller sections.

**Disadvantages:**
- Requires careful system planning.
- Integration between increments can become difficult.

### D. Spiral Model

The Spiral Model combines iterative development with risk analysis.

Each development cycle involves planning, risk assessment, development and evaluation.

**Advantages:**
- Identifies risks early.
- Supports changing requirements.
- Suitable for large and complex projects.

**Disadvantages:**
- Can be expensive.
- Requires expertise in risk assessment.
- Management can be complex.

### E. Prototyping Model

The Prototyping Model involves creating an early version of the system to help users understand and evaluate the proposed solution.

Feedback is collected and used to improve the prototype before the final system is developed.

**Advantages:**
- Encourages user involvement.
- Helps clarify unclear requirements.
- Identifies usability problems early.

**Disadvantages:**
- Users may mistake the prototype for the final system.
- Poorly managed prototypes can create unrealistic expectations.
- Repeated changes can increase costs.

### F. Rapid Application Development (RAD)

RAD emphasizes quick development through prototyping, reusable components and continuous user feedback.

**Advantages:**
- Supports faster development.
- Encourages user participation.
- Allows frequent improvements.

**Disadvantages:**
- Requires skilled developers.
- Depends on active user involvement.
- May not suit very large or highly complex systems.

### G. Agile Model

Agile is an iterative and incremental approach that emphasizes collaboration, flexibility, continuous feedback and frequent software delivery.

Work is divided into smaller development cycles.

Scrum is one framework commonly used to organize Agile projects.

**Advantages:**
- Adapts to changing requirements.
- Encourages regular feedback.
- Delivers working software frequently.
- Promotes teamwork.

**Disadvantages:**
- Requires continuous communication.
- Scope can change frequently.
- Estimating the final cost and completion date can be difficult.

## 2.4 Comparison of Software Development Models

| Model | Main Characteristic | Suitable Situation |
|---|---|---|
| Waterfall | Sequential development | Stable requirements |
| V-Model | Development linked to testing | Strict quality requirements |
| Incremental | Software delivered in sections | Early delivery needed |
| Spiral | Risk-driven development | Complex, high-risk projects |
| Prototyping | Early working model | Unclear requirements |
| RAD | Rapid development | Short development timelines |
| Agile | Iterative development | Frequently changing requirements |

## 2.5 Factors Influencing the Selection of a Process Model

The selection of a software development model depends on:

- Project size and complexity.
- Budget and available resources.
- Stability of requirements.
- Project delivery time.
- Technical risks.
- User involvement.
- Team experience.
- Security and regulatory requirements.

## 2.6 Practical Example

For a clinic appointment scheduling system, the development team could use Agile.

The first development cycle could introduce patient registration. The next could introduce appointment booking, followed by appointment management and notifications.

Users would evaluate each completed feature and provide feedback before the next cycle.

## Topic 2 Summary

Software development process models provide different approaches to organizing software projects. The best model depends on the project's requirements, complexity, risks, resources and expected delivery time.

---

# TOPIC 3: SOFTWARE REQUIREMENTS ENGINEERING

## 3.1 Meaning of Requirements Engineering

Requirements engineering is the process of identifying, gathering, analyzing, documenting, validating and managing the requirements of a software system.

It helps developers understand what users expect from a system before implementation begins.

Poorly understood requirements can result in software that fails to solve the intended problem.

## 3.2 Meaning of a Stakeholder

A stakeholder is any individual or organization that is affected by, uses, funds, develops or has an interest in a software system.

Examples include:

- Customers.
- System users.
- Project managers.
- Software developers.
- System administrators.
- Government regulators.
- Business owners.

## 3.3 Requirements Elicitation Techniques

Requirements elicitation refers to collecting information from stakeholders to understand what the proposed system should achieve.

Common techniques include:

### 1. Interviews

The analyst asks stakeholders questions to understand their needs, expectations and problems.

### 2. Questionnaires

Structured questions are distributed to several users to collect information efficiently.

### 3. Observation

The analyst observes how people perform their daily activities to identify problems and understand existing processes.

### 4. Document Analysis

Existing documents, reports, forms and procedures are examined to understand current operations.

### 5. Workshops

Stakeholders meet to discuss requirements, resolve disagreements and agree on system expectations.

### 6. Prototyping

A preliminary version of the system is developed to obtain feedback and clarify requirements.

## 3.4 Types of Software Requirements

Requirements are commonly classified into functional and non-functional requirements.

### A. Functional Requirements

Functional requirements describe what a system must do.

They specify the services, operations and functions that the system must provide.

Examples for a clinic appointment scheduling system:

- The system shall allow patients to register.
- The system shall allow patients to log in.
- The system shall allow patients to book appointments.
- The system shall allow patients to cancel appointments.
- The system shall allow receptionists to manage appointment schedules.
- The system shall generate appointment confirmations.

### B. Non-Functional Requirements

Non-functional requirements describe how well a system should perform and the conditions under which it must operate.

Examples include:

1. **Performance:** The system should respond to user requests within an acceptable time.
2. **Security:** Only authorized users should access restricted information.
3. **Usability:** The interface should be easy to understand.
4. **Reliability:** The system should operate consistently.
5. **Availability:** The system should be accessible when required.
6. **Maintainability:** Developers should be able to update the system efficiently.
7. **Scalability:** The system should support an increasing number of users.

## 3.5 User Requirements and System Requirements

**User requirements** describe system expectations in language that users and other stakeholders can understand.

**System requirements** provide more detailed technical descriptions of the functions, constraints and services that developers must implement.

For example:

- User requirement: Patients should be able to book appointments online.
- System requirement: The application shall allow an authenticated patient to select an available appointment slot and submit a booking request.

## 3.6 Software Requirements Specification (SRS)

A Software Requirements Specification is a formal document that describes the requirements of a software system.

It provides a reference for developers, testers, project managers and stakeholders.

A good SRS should be:

- Correct.
- Complete.
- Consistent.
- Clear and unambiguous.
- Verifiable.
- Modifiable.
- Traceable.

An SRS commonly includes:

1. Introduction and purpose.
2. System scope.
3. Overall system description.
4. Functional requirements.
5. Non-functional requirements.
6. External interface requirements.
7. System constraints.
8. Assumptions and dependencies.

## 3.7 Use Cases

A use case describes how an actor interacts with a system to achieve a particular goal.

An actor is a person, organization or external system that interacts with the application.

For example, in a clinic appointment scheduling system:

**Actor:** Patient  
**Use case:** Book appointment

The patient logs in, selects an available date and time, submits the booking request and receives confirmation.

## 3.8 User Stories

A user story is a short description of a system feature written from the user's perspective.

A common format is:

"As a [type of user], I want [a feature], so that [a benefit]."

Example:

"As a patient, I want to book appointments online so that I do not have to visit the clinic just to reserve a consultation time."

Acceptance criteria describe the conditions that must be met for the user story to be considered complete.

## 3.9 Requirements Validation

Requirements validation checks whether documented requirements accurately represent stakeholder needs.

It considers:

- Validity.
- Completeness.
- Consistency.
- Feasibility.
- Verifiability.

Common validation techniques include reviews, prototyping and test-case generation.

## 3.10 Requirements Management

Requirements management involves controlling and tracking requirements throughout the development process.

Requirements may change because of new user needs, legal obligations, technical limitations or business changes.

A change management process helps evaluate, approve, document and communicate these changes.

A requirements traceability matrix can link each requirement to its design elements, implementation activities and test cases.

## 3.11 Feasibility Study

A feasibility study determines whether a proposed software project can realistically be completed.

The main types include:

1. **Technical feasibility:** Determines whether the required technology and technical skills are available.
2. **Economic feasibility:** Examines whether the expected benefits justify the costs.
3. **Operational feasibility:** Determines whether the system will work within the organization's operations.
4. **Legal feasibility:** Examines whether the system complies with relevant laws and regulations.
5. **Schedule feasibility:** Determines whether the project can be completed within the available time.

## Topic 3 Summary

Requirements engineering ensures that developers understand what stakeholders need. It reduces misunderstandings and provides a foundation for system design, implementation and testing.

---

# TOPIC 4: SOFTWARE DESIGN AND SYSTEM MODELLING

## 4.1 Meaning of Software Design

Software design is the process of transforming software requirements into a technical plan that guides implementation.

It describes how the system will be structured, how its components will interact and how information will be stored and processed.

## 4.2 Importance of Software Design

Software design:

- Provides a clear development direction.
- Reduces implementation errors.
- Improves system organization.
- Supports maintainability.
- Encourages component reuse.
- Helps identify design problems before coding.

## 4.3 Levels of Software Design

### A. High-Level Design

High-level design describes the overall system architecture, major components and their relationships.

It focuses on the general structure of the application.

### B. Low-Level Design

Low-level design explains the internal details of individual components, including algorithms, methods, classes and data structures.

## 4.4 Software Architecture

Software architecture describes the major structural components of a system and how they interact.

Common architectural styles include:

1. **Layered architecture:** Organizes the system into layers with different responsibilities.
2. **Client-server architecture:** Clients request services from a central server.
3. **Microservices architecture:** Divides an application into smaller independent services.
4. **Event-driven architecture:** Components communicate through events.
5. **Monolithic architecture:** The application is developed and deployed as one integrated unit.

## 4.5 Design Principles

Important software design principles include:

- **Abstraction:** Focuses on essential features while hiding unnecessary details.
- **Modularity:** Divides software into smaller manageable components.
- **Encapsulation:** Groups data and related operations while controlling access.
- **Information hiding:** Prevents internal implementation details from being unnecessarily exposed.
- **Separation of concerns:** Assigns different responsibilities to different components.
- **Reusability:** Encourages the use of existing components in other systems.

## 4.6 Cohesion and Coupling

**Cohesion** refers to how closely related the responsibilities within a module are.

High cohesion is desirable because a module should focus on a clear responsibility.

**Coupling** refers to the level of dependency between different modules.

Low coupling is desirable because changes in one module should have minimal impact on others.

A well-designed system generally aims for high cohesion and low coupling.

## 4.7 System Modelling

System modelling involves creating simplified representations of a software system to understand its structure and behaviour.

The Unified Modeling Language (UML) is commonly used for this purpose.

Common UML diagrams include:

### 1. Use Case Diagram

Shows actors and the functions they perform within a system.

### 2. Class Diagram

Shows classes, attributes, methods and relationships between classes.

### 3. Sequence Diagram

Shows how objects communicate through messages in a particular sequence.

### 4. Activity Diagram

Represents workflows and the sequence of activities within a process.

### 5. State Machine Diagram

Shows the different states of an object and the events that cause transitions between them.

### 6. Component Diagram

Shows the major software components and their dependencies.

### 7. Deployment Diagram

Shows how software components are deployed across hardware or execution environments.

## 4.8 Database Design

Database design involves organizing information so that it can be stored, retrieved and managed efficiently.

Important concepts include:

- Entities.
- Attributes.
- Primary keys.
- Foreign keys.
- Relationships.
- Normalization.
- Data integrity.

For example, a clinic appointment system may contain Patient, Doctor and Appointment entities.

## Topic 4 Summary

Software design transforms requirements into a structured technical solution. It uses architectural principles, design techniques and system models to guide software implementation.

---

# TOPIC 5: SOFTWARE IMPLEMENTATION AND PROGRAMMING PRACTICES

## 5.1 Meaning of Software Implementation

Software implementation is the stage in which developers translate system designs into executable code using programming languages and development tools.

It involves developing individual components and integrating them into a functioning application.

## 5.2 Programming Languages

A programming language is a formal language used to write instructions that a computer can execute.

Programming languages can be grouped into:

1. **Low-level languages:** Closely related to computer hardware, such as assembly language.
2. **High-level languages:** Designed to be easier for humans to read and write, such as Java, Python and C#.

## 5.3 Programming Paradigms

A programming paradigm is an approach or style used to organize and write computer programs.

### A. Procedural Programming

Organizes programs into procedures or functions that perform specific tasks.

### B. Object-Oriented Programming

Organizes software around objects that contain data and behaviour.

Its major principles include:

- Encapsulation.
- Inheritance.
- Polymorphism.
- Abstraction.

### C. Functional Programming

Emphasizes functions, expressions and minimizing changes to program state.

## 5.4 Coding Standards

Coding standards are guidelines that developers follow when writing and organizing source code.

They encourage:

- Consistent naming conventions.
- Proper indentation.
- Meaningful comments.
- Modular code.
- Error handling.
- Readable documentation.

## 5.5 Version Control

Version control is a system used to track changes made to files and source code over time.

Git is a widely used distributed version control system.

GitHub provides a platform for hosting Git repositories and collaborating on software projects.

Common Git operations include:

- `git init` – Initializes a repository.
- `git add` – Stages changes.
- `git commit` – Saves a snapshot of changes.
- `git push` – Uploads local commits to a remote repository.
- `git pull` – Retrieves and integrates remote changes.
- `git clone` – Copies a remote repository.

## 5.6 Code Review

Code review is the process of examining source code to identify defects, improve quality and ensure that coding standards are followed.

It encourages knowledge sharing and helps detect problems before software is released.

## 5.7 Software Integration

Software integration involves combining individual components or modules into one functioning system.

Integration requires checking that components communicate correctly and exchange information as expected.

## Topic 5 Summary

Software implementation converts system designs into working applications. Good programming practices, version control, code reviews and integration help improve software quality and collaboration.

---

# TOPIC 6: SOFTWARE TESTING AND QUALITY ASSURANCE

## 6.1 Meaning of Software Testing

Software testing is the process of evaluating software to identify defects and determine whether it satisfies specified requirements.

Testing helps establish confidence that the system works as expected.

## 6.2 Importance of Software Testing

Software testing:

- Identifies defects.
- Improves reliability.
- Checks whether requirements have been met.
- Helps protect sensitive information.
- Improves user satisfaction.
- Reduces the risk of system failure.

## 6.3 Types of Software Testing

### A. Unit Testing

Tests individual functions, methods or components independently.

### B. Integration Testing

Tests whether different components work correctly when combined.

### C. System Testing

Tests the complete integrated application.

### D. Acceptance Testing

Determines whether the system meets user and business expectations.

### E. Regression Testing

Checks whether changes have introduced new defects or affected previously working functionality.

### F. Performance Testing

Evaluates how the system behaves under different workloads.

### G. Security Testing

Examines the system for vulnerabilities and weaknesses that could expose data or allow unauthorized access.

### H. Usability Testing

Evaluates how easily users can understand and operate the system.

## 6.4 Black-Box and White-Box Testing

**Black-box testing** examines system functionality without requiring knowledge of the internal source code.

**White-box testing** examines internal code structures, logic, conditions and execution paths.

## 6.5 Verification and Validation

Verification checks whether the software is being developed according to its specified requirements and design.

Validation checks whether the completed system meets actual user needs.

A simple distinction is:

- Verification: Are we building the product correctly?
- Validation: Are we building the correct product?

## 6.6 Software Quality Assurance

Software Quality Assurance (SQA) refers to planned activities and processes used to ensure that software development follows established quality standards.

It focuses on preventing defects by improving development processes.

Software testing is one activity within the broader quality assurance process.

## 6.7 Defects, Errors and Failures

- **Error:** A human mistake made during development or another activity.
- **Defect:** A flaw in software or its documentation.
- **Failure:** An observable situation in which the software does not perform as expected.

An error may introduce a defect, which may cause a failure during execution.

## Topic 6 Summary

Software testing evaluates the functionality, quality and reliability of an application. Quality assurance focuses on improving the processes used to prevent defects and produce dependable software.

---

# TOPIC 7: SOFTWARE PROJECT MANAGEMENT

## 7.1 Meaning of Software Project Management

Software project management involves planning, organizing, coordinating and controlling resources and activities required to complete a software project.

It ensures that development work is completed within agreed time, cost and quality expectations.

## 7.2 Objectives of Software Project Management

The main objectives include:

- Delivering software on time.
- Controlling project costs.
- Managing development resources.
- Maintaining software quality.
- Reducing project risks.
- Coordinating team activities.
- Meeting stakeholder expectations.

## 7.3 Project Planning

Project planning involves defining the project scope, objectives, activities, resources, responsibilities and schedule.

A project plan provides direction for the development team.

## 7.4 Project Scheduling

Project scheduling identifies the activities required to complete a project and estimates their duration and sequence.

Common scheduling tools include:

### A. Gantt Chart

A Gantt chart displays project activities against a timeline.

It helps project managers monitor progress and identify delays.

### B. PERT Chart

The Program Evaluation and Review Technique represents project activities and their dependencies.

It helps estimate the time required to complete activities.

### C. Critical Path Method

The Critical Path Method identifies the longest sequence of dependent activities that determines the minimum project completion time.

## 7.5 Project Estimation

Project estimation involves predicting the time, cost, effort and resources required to complete a software project.

Estimation techniques include:

- Expert judgment.
- Historical data.
- Analogy-based estimation.
- Function point analysis.
- Algorithmic estimation models.

## 7.6 Risk Management

Risk management involves identifying, analyzing, prioritizing and controlling potential events that may negatively affect a project.

Examples of software project risks include:

- Loss of important project data.
- Shortage of skilled developers.
- Changing requirements.
- Cybersecurity incidents.
- Budget overruns.
- Delays in software delivery.

Risk management activities include:

1. Risk identification.
2. Risk analysis.
3. Risk prioritization.
4. Risk response planning.
5. Risk monitoring.

## 7.7 Team Management

Software projects often involve developers, testers, analysts, designers and project managers.

Effective teamwork requires clear communication, defined responsibilities, collaboration and accountability.

## 7.8 Agile Project Management

Agile project management organizes development work into short iterations and encourages continuous collaboration.

In Scrum, common roles include:

- Product Owner.
- Scrum Master.
- Developers.

Common Scrum events include:

- Sprint Planning.
- Daily Scrum.
- Sprint Review.
- Sprint Retrospective.

## Topic 7 Summary

Software project management coordinates people, activities, time, cost and risks to ensure successful software delivery.

---

# TOPIC 8: SOFTWARE MAINTENANCE AND EVOLUTION

## 8.1 Meaning of Software Maintenance

Software maintenance refers to modifying and updating software after it has been delivered to users.

Maintenance is necessary because software must continue to operate effectively as user needs, technology and operating environments change.

## 8.2 Types of Software Maintenance

### A. Corrective Maintenance

Fixes defects discovered after software deployment.

Example: Correcting an error that prevents patients from booking appointments.

### B. Adaptive Maintenance

Modifies software to work in a changed environment.

Example: Updating an application to support a new operating system or database version.

### C. Perfective Maintenance

Improves system functionality, performance or usability.

Example: Adding appointment reminders to an existing system.

### D. Preventive Maintenance

Makes changes to reduce the possibility of future failures.

Example: Refactoring poorly structured code to make future maintenance easier.

## 8.3 Software Evolution

Software evolution refers to the continuous modification and improvement of software to meet changing requirements.

A system may evolve as an organization grows, introduces new services or adopts new technologies.

## 8.4 Legacy Systems

A legacy system is an older software system that remains important to an organization.

Legacy systems may continue operating because they support essential business processes.

Common challenges include:

- Outdated technology.
- Limited documentation.
- Difficult maintenance.
- Security weaknesses.
- Compatibility problems.
- Shortage of developers familiar with the system.

## 8.5 Software Refactoring

Refactoring involves improving the internal structure of existing code without changing its intended external behaviour.

It helps improve readability, maintainability and code organization.

## 8.6 Software Documentation

Software documentation provides information about system requirements, design, implementation, operation and maintenance.

Examples include:

- User manuals.
- Technical documentation.
- API documentation.
- Installation guides.
- Maintenance records.

## Topic 8 Summary

Software maintenance ensures that applications remain useful, secure and reliable after deployment. Software evolution allows systems to adapt to changing business and technological requirements.

---

# TOPIC 9: SOFTWARE SECURITY AND RELIABILITY

## 9.1 Meaning of Software Security

Software security involves designing, developing, testing and maintaining applications in ways that protect them from unauthorized access, misuse, attacks and data breaches.

Security should be considered throughout the software development lifecycle rather than added only after development.

## 9.2 Common Software Security Threats

### A. SQL Injection

SQL injection occurs when an attacker manipulates database queries through improperly handled input.

Developers can reduce this risk by using parameterized queries and appropriate input validation.

### B. Cross-Site Scripting (XSS)

Cross-Site Scripting involves injecting malicious scripts into web pages viewed by other users.

Output encoding and appropriate input handling help reduce this risk.

### C. Broken Authentication

Occurs when weaknesses in authentication mechanisms allow unauthorized users to access accounts.

### D. Broken Access Control

Occurs when users can access information or perform actions beyond their authorized permissions.

### E. Malware

Malware refers to malicious software designed to damage systems, steal information or perform unauthorized activities.

## 9.3 Security Principles

Important security principles include:

1. **Confidentiality:** Ensuring information is only accessible to authorized individuals.
2. **Integrity:** Protecting information from unauthorized modification.
3. **Availability:** Ensuring systems and information remain accessible when required.
4. **Authentication:** Confirming the identity of users.
5. **Authorization:** Determining what authenticated users are allowed to do.
6. **Accountability:** Maintaining records that help establish responsibility for system activities.

## 9.4 Secure Software Development

Secure software development involves integrating security practices throughout the development process.

These practices include:

- Secure coding.
- Input validation.
- Strong authentication.
- Access control.
- Encryption.
- Security testing.
- Dependency management.
- Regular updates.
- Secure configuration.

## 9.5 Software Reliability

Software reliability refers to the ability of a system to operate without failure for a specified period under specified conditions.

Reliability can be improved through testing, error handling, fault tolerance, monitoring and preventive maintenance.

## 9.6 Data Protection

Software systems should protect personal and organizational information.

In Kenya, the Data Protection Act, 2019 provides a legal framework for the processing of personal data.

Software developers should consider privacy, appropriate data collection, access controls and secure storage when designing applications.

## Topic 9 Summary

Software security and reliability are essential qualities of dependable software. Security controls protect information and systems, while reliability practices reduce unexpected failures.

---

# TOPIC 10: SOFTWARE ENGINEERING TOOLS, TRENDS AND EMERGING TECHNOLOGIES

## 10.1 Software Engineering Tools

Software engineering tools support activities throughout the development lifecycle.

Examples include:

| Activity | Tools |
|---|---|
| Requirements management | Jira, Azure DevOps |
| System modelling | Draw.io, StarUML |
| Programming | Visual Studio Code, IntelliJ IDEA |
| Version control | Git, GitHub |
| Database management | MySQL, PostgreSQL |
| Testing | JUnit, Selenium |
| Project management | Trello, Jira |
| Continuous integration | GitHub Actions, Jenkins |

## 10.2 Computer-Aided Software Engineering (CASE)

CASE tools are software applications that support software development activities.

They can assist with requirements analysis, system modelling, design, coding, testing and documentation.

CASE tools are commonly classified into:

- **Upper CASE tools:** Support early development activities such as planning, requirements analysis and design.
- **Lower CASE tools:** Support implementation, testing and maintenance.
- **Integrated CASE tools:** Support multiple stages of the software development lifecycle.

## 10.3 DevOps

DevOps is an approach that encourages collaboration between software development and IT operations teams.

It aims to improve software delivery through automation, continuous integration, continuous delivery and monitoring.

## 10.4 Cloud Computing

Cloud computing provides computing resources and services over the internet.

Software development teams can use cloud services for hosting applications, storing data, running databases and deploying systems.

Examples include Microsoft Azure, Amazon Web Services and Google Cloud.

## 10.5 Artificial Intelligence in Software Engineering

Artificial intelligence can support software engineering activities such as:

- Code completion.
- Automated testing.
- Defect detection.
- Documentation generation.
- Log analysis.
- Software maintenance.
- Requirements analysis.

AI-generated output must still be reviewed and tested by developers because it can contain errors, security weaknesses or inaccurate information.

## 10.6 Continuous Integration and Continuous Delivery

**Continuous Integration (CI)** involves frequently integrating code changes into a shared repository and automatically running checks or tests.

**Continuous Delivery (CD)** involves preparing software changes so they can be released reliably.

Continuous Deployment goes further by automatically releasing changes that pass the required pipeline checks.

## 10.7 Microservices

Microservices architecture divides an application into smaller independent services.

Each service handles a particular business responsibility and communicates with other services through defined interfaces.

This can improve independent development and deployment, although it also introduces operational and communication complexity.

## Topic 10 Summary

Modern software engineering uses development tools, cloud platforms, automation, AI and DevOps practices to improve development efficiency, collaboration and software delivery.

---

# OVERALL UNIT SUMMARY

Software Engineering Principles provides the foundation for understanding how software systems are planned, analyzed, designed, implemented, tested, deployed and maintained.

The unit emphasizes that successful software development requires more than programming knowledge. It also requires requirements analysis, design principles, project management, testing, security, documentation and professional ethics.

A software engineer must understand both the technical and human aspects of software development to create systems that solve real problems.

---

## Section B: Application Questions

1. A hospital wants to replace its manual patient registration process with a computerized system. Explain how software engineering principles can be applied to develop the system.

2. A development team is building an online appointment scheduling application. Identify five functional requirements and five non-functional requirements.

3. A software project has unclear requirements and users frequently request changes. Recommend a suitable development model and justify your choice.

4. Explain how unit testing, integration testing and system testing can be applied when developing a banking application.

5. A company discovers that its existing software is becoming difficult to maintain. Explain how software maintenance and refactoring can improve the system.

6. Explain how a software development team can use Git and GitHub to collaborate effectively.

7. Discuss five security measures that should be implemented in an online payment system.

8. Explain the importance of software project risk management.

9. Compare the Waterfall and Agile development models.

10. Explain how requirements engineering reduces software project failure.

---

# KEY TERMS

| Term | Meaning |
|---|---|
| Software Engineering | Systematic development and maintenance of software |
| SDLC | Software Development Life Cycle |
| Stakeholder | Person or organization affected by a system |
| Functional Requirement | Describes what a system must do |
| Non-Functional Requirement | Describes how well a system should operate |
| SRS | Software Requirements Specification |
| UML | Unified Modeling Language |
| API | Application Programming Interface |
| IDE | Integrated Development Environment |
| CASE | Computer-Aided Software Engineering |
| SQA | Software Quality Assurance |
| CI/CD | Continuous Integration and Continuous Delivery |
| Refactoring | Improving internal code structure without changing intended behaviour |
| Version Control | Tracking changes to files and source code |
| DevOps | Practices that improve collaboration between development and operations |

---

# REFERENCES

1. Sommerville, I. (2016). *Software Engineering* (10th ed.). Pearson.
2. Pressman, R. S., & Maxim, B. R. (2020). *Software Engineering: A Practitioner's Approach* (9th ed.). McGraw-Hill.
3. Fowler, M. (2004). *UML Distilled: A Brief Guide to the Standard Object Modeling Language* (3rd ed.). Addison-Wesley.
4. ACM. *ACM Code of Ethics and Professional Conduct*. https://www.acm.org/code-of-ethics
5. IEEE. *IEEE Code of Ethics*. https://www.ieee.org/about/corporate/governance/p7-8.html
6. OWASP. *OWASP Top Ten*. https://owasp.org/www-project-top-ten/
7. Git Documentation. https://git-scm.com/doc
8. Scrum Guides. *The Scrum Guide*. https://scrumguides.org/

---

**End of SEN 2101 Complete Unit Study Notes**
