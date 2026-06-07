# Minimum Viable Product - Intelligent Academic Path Optimizer

## Problem Statement
The way academic advising currently works at most academic institutions is that a student selects a major and then gets assigned an academic advisor, which they have to contact whenever the advisor is available. The advisor has to discuss these students' academic needs and then help them select ideal courses for their semesters at school. Not only that, the academic advisor has to do the same for several other students which they have been assigned.

## Target User/Customer 
This poses a challenge both for the student and the academic advisor. In the case of the academic advisor, it can overwhelm their bandwidth very quickly. In the case of the student, the student often has to reach back out to the advisor and wait for them to become available for any additional advice that they may need. The Intelligent Academic Path Optimizer, abbreviated as IAPO, serves to address this issue.

## Proposed Solution
The Intelligent Academic Path Optimizer is a proposed application which will streamline the academic advising workflow. The app is designed to use AI to facilitate decision making when generating a conflict-free academic schedule for students. By utilizing the Constraint Satisfaction Problem algorithms and predictive modeling, the application will dynamically output the most efficient path to graduation based on specific student parameters.

## Core Features
As part of the Minimum Viable Product, the app is expected to have the following mandatory features:
- A user-friendly interface in which the user can interact with the AI tied to the app to receive feedback based on the input 
- A text input in which students can specify their particular academic needs to the AI
- A clearly visible feedback mechanism which users can utilize to inform developers about the AI, particularly in cases when it generates incorrect information or hallucinates
- A means for users to select the major that they are pursuing and at which level, be it undergraduate or graduate
- Output from the AI which consists of the classes that the students should take based on specified major as well as any text input for specific academic needs in the prompt, and in which semesters these students should take specific classes

## Out of Scope
This app is currently being trained exclusively on Pace University's curriculum for graduate-level computer science. It can technically be expanded to other majors in the distant future as well. However, right now only Pace University's academic curriculum for graduate studies in CS is in scope. Furthermore, the point of this app is specifically to provide students with a built-out curriculum for their studies. It is not to provide high-level academic advice. That responsibility will remain with the academic advisors.

## Success Metrics
The success of the MVP will be determined by the frequency of utilization of the app by students and academic advisors. We will expect increased usage of the app during class registration periods, followed by a drop-off after the registration deadline for classes. Success will also be measured by repeat use, so if students or academic advisors stop using the app after the first few registration periods in which we expect usage of the app, then that is a potential indication of failure.

## Assumptions and Risks
In the MVP rollout, we will be introducing this app to a small set of potential users, which include students and academic advisors. Because this app will rely on an API key from Google AI Studio, which is currently in the Free tier, we will be assuming that the small set of initial users will not utilize the API excessively. The potential consequence for this is that the AI becomes completely unavailable temporarily as a result of excessive API usage. For this reason, if this app were to be expanded to a larger user base, the API would need to be upgraded to a paid tier which allows increased utilization.

## Timeline and Milestones
### Sprint 0 - May 21 to June 14
- Minimum viable product defined (Charles/Tara)
- Create user personas (Bella/Anndeen)
- Create team roles (All)
- Establish weekly meetings (All)
- Setup GitHub and Wiki page (Charles)
- Deliverable 1 - Put together in PPT and video (James)
- Create Schedule (Younes/James)
- Create user stories (All)
### Sprint 1 - June 14 to July 13
- Design app (Frontend)
- Create homepage (Frontend)
- Setup Email JavaScript (Frontend)
- Stylize website (Frontend)
- Deploy to web server (Frontend)
- Create Python web server (Backend)
- Connect to AWS S3 (Backend)
- Implement user account creation (Backend)
- Setup AI integration (Backend)
- Create Agile Board (SCRUM Master)
### Sprint 2 - July 13 to August 12
- Connect frontend to backend (frontend and backend team)