# Intelligent Academic Path Optimizer

An application designed to build out an academic curriculum for Pace University students

> **Note on sprint structure:** Because CS691 runs on a compressed summer schedule, **Sprint 2 and Sprint 3 have been merged into a single combined sprint.** Deliverable 3 and Deliverable 4 artifacts are therefore produced together; each is listed under its own heading below so that every checklist item remains individually traceable.

## Project Description

The Intelligent Academic Path Optimizer is an application designed to streamline the academic advising workflow. It makes use of AI to facilitate decision-making when generating a conflict-free academic schedule for students. By utilizing the constraint satisfaction problem algorithms and predictive modeling, the application dynamically outputs the most efficient path to graduation based on specific student parameters.

Academic advising currently works in a manner that adversely affects academic advisors' bandwidth and also forces students to rely on the limited availability of single academic advisors when deciding which classes to take. The intelligent academic path optimizer optimizes this flow so that students can select classes more quickly and in a more informed manner, while also benefiting academic advisors who can then shift their focus to high-level academic and career advice.

## Team Members

| **Anndeen Daley** – Data Engineer/Database Administrator | **Tara Edney** – Frontend Visualization Engineer | **Bella Gerken** – AI/NLP Integration Engineer |
| --- | --- | --- |
| ![](https://raw.githubusercontent.com/htmw/CS691-Summer2026-Team1/main/Documents/portraits/anndeen-daley.jpg) | ![](https://raw.githubusercontent.com/htmw/CS691-Summer2026-Team1/main/Documents/portraits/tara-edney.jpg) | ![](https://github.com/htmw/CS691-Summer2026-Team1/raw/main/Documents/portraits/bella-gerken.jpeg) |
| **Younes Roumila** – Backend Optimization Engineer/Algorithm Lead | **James Simpson** – Product Owner/Scrum Master/QA | **Charles Varga** – DevOps Engineer/Technical Architect/QA |
| ![](https://raw.githubusercontent.com/htmw/CS691-Summer2026-Team1/main/Documents/portraits/younes-roumila.jpg) | ![](https://raw.githubusercontent.com/htmw/CS691-Summer2026-Team1/main/Documents/portraits/james-simpson.png) | ![](https://raw.githubusercontent.com/htmw/CS691-Summer2026-Team1/main/Documents/portraits/charles-varga.JPG) |
| **Henry Wong** – Advisor | | |
| ![](https://raw.githubusercontent.com/htmw/CS691-Summer2026-Team1/main/Documents/portraits/Henry-Wong.png.webp) | | |

## Project Design

The Intelligent Academic Path Optimizer is built as a web application with a clear separation between a presentation layer, an application/optimization layer, and a data and AI layer.

- **Frontend (presentation layer):** A React single-page application styled with HTML and CSS provides the user interface. Students select their major and level (undergraduate or graduate), enter their academic needs through a text input, and view the recommended course sequence. A feedback mechanism lets users flag incorrect or hallucinated AI output.
- **Backend (application/optimization layer):** A Python web server handles requests, user account creation, and the core scheduling logic. The optimizer models course selection as a Constraint Satisfaction Problem (CSP), combining curriculum rules and prerequisites with predictive modeling to produce a conflict-free, most-efficient path to graduation.
- **AI/NLP integration:** Google Gemini (via Google AI Studio) interprets free-text student needs and supports decision-making when generating recommendations.
- **Data & infrastructure:** Course and curriculum data along with generated artifacts are stored in AWS S3. The application is deployed to a web server, with source control and CI managed through GitHub.

> _Note: See the Architecture Diagram section below for the Conceptual, Sequence, Class, and Use Case diagrams._

## Languages and Tools
<table>
  <tr>
    <td align="center" width="25%">
      HTML<br>
      <img width="45" height="45" alt="HTML5_logo" src="https://github.com/user-attachments/assets/8d954675-4cf5-4ea4-9eed-7b6d9cdad175" />
    </td>
    <td align="center" width="25%">
      CSS<br>
      <img width="52" height="52" alt="CSS3_logo" src="https://github.com/user-attachments/assets/67df289c-e7a2-4382-a107-344fd33fc9c0" />
    </td>
    <td align="center" width="25%">
      React<br>
      <img width="50" height="45.53" alt="react_logo" src="https://github.com/user-attachments/assets/603891bf-f611-4c4a-bf70-38f2c3f56afb" />
    </td>
    <td align="center" width="25%">
      JavaScript<br>
      <img width="50" height="50" alt="javascript_logo" src="https://github.com/user-attachments/assets/7589d243-2496-4b98-9b6e-91d25298fb93" />
    </td>
  </tr>
  <tr>
    <td align="center" width="25%">
      Python<br>
      <img width="50" height="50" alt="python_logo" src="https://github.com/user-attachments/assets/b12095ef-d448-42b0-8aff-bc9f633cdec6" />
    </td>
    <td align="center" width="25%">
      Gemini (Google AI Studio)<br>
      <img width="50" height="50" alt="google_gemini_logo" src="https://github.com/user-attachments/assets/3b333623-f4de-48d0-8ea9-0deffb2621a6" />
    </td>
    <td align="center" width="25%">
      AWS<br>
      <img width="50" height="50" alt="2944772" src="https://github.com/user-attachments/assets/24e51195-c957-499c-b975-3303a48f9eb1" />
    </td>
    <td align="center" width="25%">
      GitHub<br>
      <img width="50" height="50" alt="github_logo" src="https://github.com/user-attachments/assets/b07fa279-b37a-40c1-a856-a5bf02fd3d52" />
    </td>
  </tr>
</table>


_Icons: refer to https://devicon.dev_

## Intelligent Academic Path Optimizer Final Artifacts

### Final MVP Demo

- **Watch MVP Demo Video** — [YouTube](https://youtu.be/mPa3wUSDoNY)
- **Download MVP Demo Video** — [GitHub](https://github.com/htmw/CS691-Summer2026-Team1/blob/main/Documents/Sprint2/IAPO%20-%20Sprint%202%20Live%20Demo.mp4)

### Application Manuals

#### User Manual

- **View User Manual as PDF** — [GitHub](https://github.com/htmw/CS691-Summer2026-Team1/blob/main/Documents/Sprint2/User%20Manual.pdf)
- **Download User Manual as Word Document** — [GitHub](https://github.com/htmw/CS691-Summer2026-Team1/blob/main/Documents/Sprint2/User%20Manual.docx)

#### Deployment Manual

- **View Deployment Manual as PDF** — [GitHub](https://github.com/htmw/CS691-Summer2026-Team1/blob/main/Documents/Sprint2/Deployment%20Manual.pdf)
- **Download Deployment Manual as Word Document** — [GitHub](https://github.com/htmw/CS691-Summer2026-Team1/blob/main/Documents/Sprint2/Deployment%20Manual.docx)

#### API Documentation

- **View API Documentation as PDF** — [GitHub](https://github.com/htmw/CS691-Summer2026-Team1/blob/main/Documents/Sprint2/API%20References.pdf)
- **Download API Documentation as Word Document** — [GitHub](https://github.com/htmw/CS691-Summer2026-Team1/blob/main/Documents/Sprint2/API%20References.docx)

#### Intelligent Academic Path Optimizer Technical Paper

- **View Technical Paper as PDF** — [GitHub](https://github.com/htmw/CS691-Summer2026-Team1/blob/main/Documents/Sprint2/Technical%20Paper.pdf)
- **Download Technical Paper as Word Document** — [GitHub](https://github.com/htmw/CS691-Summer2026-Team1/blob/main/Documents/Sprint2/Technical%20Paper.docx)

## CS691 Deliverables

### Presentations (Sprint Reviews)

#### Sprint 0

- **1a) Watch Deliverable 1 Presentation Video** — [YouTube](https://youtube.com/watch?v=bgK02ubcpDo&feature=youtu.be)
- **Download Deliverable 1 Presentation Video** — [GitHub](https://github.com/htmw/CS691-Summer2026-Team1/blob/main/Documents/Sprint0/Sprint%200%20Presentation%20DOWNSCALED%20.mp4)
- **1b) Deliverable 1 Presentation Slide as PowerPoint** — [GitHub](https://github.com/htmw/CS691-Summer2026-Team1/blob/main/Documents/Sprint0/Intelligent.Academic.Path.Optimizer.-.FINAL.pptx)
- **Deliverable 1 Presentation Slide as PDF** — [GitHub](https://github.com/htmw/CS691-Summer2026-Team1/blob/main/Documents/Sprint0/Intelligent%20Academic%20Path%20Optimizer.pptx.pdf)

#### Sprint 1

- **2a) Watch Deliverable 2 Presentation Video** — [YouTube](https://www.youtube.com/watch?v=ovlv6IYbElw)
- **Download Deliverable 2 Presentation Video** — [GitHub](https://github.com/htmw/CS691-Summer2026-Team1/blob/main/Documents/Sprint1/Sprint%201%20Presentation%20%26%20Retrospective.mp4)
- **2b) Deliverable 2 Presentation Slide as PowerPoint** — [GitHub](https://github.com/htmw/CS691-Summer2026-Team1/blob/main/Documents/Sprint1/Copy%20of%20EDIT_Sprint%201%20Presentation%20%26%20Retrospective.pptx)
- **Deliverable 2 Presentation Slide as PDF** — [GitHub](https://github.com/htmw/CS691-Summer2026-Team1/blob/main/Documents/Sprint1/Sprint%201%20Presentation%20%26%20Retrospective.pdf)
- **2c) Prototype** — [GitHub](https://github.com/htmw/CS691-Summer2026-Team1/blob/main/Documents/Sprint1/AI%20demo%20video%20-%20Bella.mp4) · [Youtube](https://www.youtube.com/watch?v=san80JdOArs)
- **2d) Demo** — [GitHub](https://github.com/htmw/CS691-Summer2026-Team1/blob/main/Documents/Sprint1/Sprint1FrontEndPresent.mp4) · [YouTube](https://www.youtube.com/watch?v=4yv4dSYWvjY)
- **2e) Sprint 1 Source Code** — [GitHub repository](https://github.com/htmw/CS691-Summer2026-Team1)

#### Sprint 2

> _Sprint 2 and Sprint 3 were merged into a single combined sprint. The Deliverable 3 artifacts below are drawn from that combined sprint._

- **3a) Watch Deliverable 3 Presentation Video** — [YouTube](https://youtu.be/VP7xTcQq7sQ)
- **Download Deliverable 3 Presentation Video** — [GitHub](https://github.com/htmw/CS691-Summer2026-Team1/blob/main/Documents/Sprint2/IAPO%20Sprint%202%20Presentation.mp4)
- **3b) Deliverable 3 Presentation Slide as PowerPoint** — [GitHub](https://github.com/htmw/CS691-Summer2026-Team1/blob/main/Documents/Sprint2/Sprint%202%20Presentation.pptx)
- **Deliverable 3 Presentation Slide as PDF** — [GitHub](https://github.com/htmw/CS691-Summer2026-Team1/blob/main/Documents/Sprint2/Sprint%202%20Presentation.pdf)
- **4c) MVP Demo** — [YouTube](https://youtu.be/mPa3wUSDoNY) · [GitHub](https://github.com/htmw/CS691-Summer2026-Team1/blob/main/Documents/Sprint2/IAPO%20-%20Sprint%202%20Live%20Demo.mp4)
- **4d) MVP Source Code** — [v1.0.0](https://github.com/htmw/CS691-Summer2026-Team1/releases/tag/v1.0.0)

### Sprint Burndown Charts and Completed Tasks

- **Sprint 0 Burndown Chart and Completed Tasks** — [GitHub](https://github.com/htmw/CS691-Summer2026-Team1/blob/main/Documents/Sprint0/Sprint%200%20Tasks%20%26%20Burn%20Rate.xlsx)
- **Sprint 1 Burndown Chart and Completed Tasks** — [GitHub](https://github.com/htmw/CS691-Summer2026-Team1/blob/main/Documents/Sprint1/Sprint%201%20Tasks%20%26%20Burn%20Rate.xlsx)
- **Sprint 2 Burndown Chart and Completed Tasks** — [GitHub](https://github.com/htmw/CS691-Summer2026-Team1/blob/main/Documents/Sprint2/Burndown%20%26%20Completed%20Tasks.xlsx)

### Sprint Planning

- **Sprint 1 Planning (recording)** — [Download (GitHub)](https://github.com/htmw/CS691-Summer2026-Team1/blob/main/Documents/Sprint1/IAPO%20Sprint%201%20Planning%20Session.mp4) · [YouTube](https://www.youtube.com/watch?v=o9L7gahv2Tk) · [Slides (PPTX)](https://github.com/htmw/CS691-Summer2026-Team1/blob/main/Documents/Sprint1/Sprint%201%20Planning%20%26%20Meeting.pptx)
- **Sprint 2 Planning (recording)** — [Download (GitHub)](https://github.com/htmw/CS691-Summer2026-Team1/blob/main/Documents/Sprint2/Sprint%202%20Planning-20260717_200538-Meeting%20Recording.mp4) · [YouTube](https://www.youtube.com/watch?v=HC-akCiAtB4) · [Slides (PPTX)](https://github.com/htmw/CS691-Summer2026-Team1/blob/main/Documents/Sprint2/Sprint%202%20Planning%20Meeting.pptx)

### Retrospectives

- **Sprint 1 Retrospective (recording)** — [Download (GitHub)](https://github.com/htmw/CS691-Summer2026-Team1/blob/main/Documents/Sprint1/Sprint%201%20Presentation%20%26%20Retrospective.mp4) · [YouTube](https://www.youtube.com/watch?v=ovlv6IYbElw)
- **Sprint 2 Retrospective (recording)** — [Download (GitHub)](https://github.com/htmw/CS691-Summer2026-Team1/blob/main/Documents/Sprint2/IAPO%20-%20Sprint%202%20Retrospective.mp4) · [YouTube](https://youtu.be/dgDyAbiZTH8)

### Team Working Agreement

The team maintains a working agreement covering meeting cadence and location, expectations for committing work on time, how missed commitments are handled, and how teammates hold one another accountable so that work is not left to a single person right before a deadline.

- **Team Working Agreement as Word Document** — [GitHub](https://github.com/htmw/CS691-Summer2026-Team1/blob/main/Documents/Sprint0/Team%20Working%20Agreement.docx)
- **Team Working Agreement as PDF** — [GitHub](https://github.com/htmw/CS691-Summer2026-Team1/blob/main/Documents/Sprint0/Team%20Working%20Agreement.pdf)

### Architecture Diagram

- **Conceptual Diagram** — [GitHub](https://github.com/htmw/CS691-Summer2026-Team1/blob/main/Documents/Sprint1/IAPO%20Comprehensive%20Systems%20Architecture.png)
- **Sequence Diagram** — [GitHub](https://github.com/htmw/CS691-Summer2026-Team1/blob/main/Documents/Sprint1/Sequence_Diagram.png)
- **Use Case Diagram** — [GitHub](https://github.com/htmw/CS691-Summer2026-Team1/blob/main/Documents/Sprint2/use_case_diagram.png)
- **Entity Relationship (ER) Diagram** _(supplementary)_ — [GitHub](https://github.com/htmw/CS691-Summer2026-Team1/blob/main/Documents/Sprint1/ER%20Diagram.png)

## Additional Project Artifacts

### Product Personas (at least 3)

- **Persona 1 — William Court, Student** — [GitHub](https://github.com/htmw/CS691-Summer2026-Team1/blob/main/Documents/Sprint0/Personas/Student.pdf)
- **Persona 2 — Isabelle Johnson, Advisor** — [GitHub](https://github.com/htmw/CS691-Summer2026-Team1/blob/main/Documents/Sprint0/Personas/Advisor.pdf)
- **Persona 3 — Michael Rodriguez, Administrator** — [GitHub](https://github.com/htmw/CS691-Summer2026-Team1/blob/main/Documents/Sprint0/Personas/Administrator.pdf)

### User Stories w/ Acceptance Criteria

- **View User Stories Spreadsheet as PDF** — [GitHub](https://github.com/htmw/CS691-Summer2026-Team1/blob/main/Documents/Sprint2/sprint2_user_stories_ai_bella.pdf)
- **View User Stories Spreadsheet as Excel Workbook** — [GitHub](https://github.com/htmw/CS691-Summer2026-Team1/blob/main/Documents/Sprint2/sprint2_user_stories_ai_bella.xlsx)

### Acceptance Criteria

- **View Acceptance Criteria Spreadsheet as PDF** — [GitHub](https://github.com/htmw/CS691-Summer2026-Team1/blob/main/Documents/Sprint2/sprint2_acceptance_criteria_ai_bella.pdf)
- **View Acceptance Criteria Spreadsheet as Excel Workbook** — [GitHub](https://github.com/htmw/CS691-Summer2026-Team1/blob/main/Documents/Sprint2/sprint2_acceptance_criteria_ai_bella.xlsx)

### Application Test Cases

- **View Test Cases Spreadsheet as PDF** — [GitHub](https://github.com/htmw/CS691-Summer2026-Team1/blob/main/Documents/Sprint2/sprint2_test_cases_ai_bella.pdf)
- **View Test Cases Spreadsheet as Excel Workbook** — [GitHub](https://github.com/htmw/CS691-Summer2026-Team1/blob/main/Documents/Sprint2/sprint2_test_cases_1_ai_bella.xlsx)

### AI Disclosure

- Claude Cowork was used to organize the Wiki page into a format that meets checklist requirements. The model used was Claude Opus 5.
- Claude was used to generate the use case diagram. The model used was Claude Opus 5.
- Lucidchart was used to generate the conceptual diagram.
- Wispr Flow was used as a dictation tool to write out parts of the wiki page and parts of the technical paper at an increased typing speed.