<!-- AQUÍ INICIA EL CONTENEDOR DEL ENTREGABLE 1 -->

<!-- ------------------------------------------ -->

<details>

<summary><strong>Deliverable 1 - Project Definition and Software Requirements Specification</strong></summary>

# Deliverable 1 - Project Definition and Software Requirements Specification

## 1. Introduction

### 1.1 Product Perspective

CareerMap is a structured information web application for systems engineering students that provides clear information about each stage of their careers and personalized recommendations on professional specialization options. CareerMap is a solution built with the Django and Bootstrap frameworks.

### 1.2 Product Functions

- Generate a course roadmap by semester.
- View specializations, career paths, and focus areas.
- Filter general information.
- Register, Log-in and Log-out.
- Enter, edit and delete career preferences.
- List suggested courses.
- Suggest focus areas based on student preferences.
- Display course credits and total credits per semester.
- Display prerequisites, corequisites and language requirements for each course.
- Validate that the course sequence meets the requirements.

### 1.3 User Characteristics

The main audience is systems engineering students at EAFIT University. Specifically, those who are between their third and eighth semesters, who already have technical knowledge but have not yet defined their area of specialization.

### 1.4 Limitations

- **Integration:** The application does not integrate with the university’s academic or enrollment systems; all academic progress and planning data is entered manually by the user.
- **Data Scope:** The system only supports the official curriculum and emphasis lines of the Systems Engineering program; changes to curricula or support for other programs are outside the scope of this project.
- **Security:** The application does not store or process sensitive academic or personal data; security controls are limited to basic access protection.
- **Availability & Performance:** The application is designed for limited concurrent usage and is not optimized for large-scale concurrent access; performance guarantees are provided only for a small number of simultaneous users.

## 2. Specific Requirements

### 2.1 Functions

| ID  | Functional requirement | Priority | Sprint |
|-----|------------------------|----------|:------:|
| RF1 | IF the user accesses the academic module, THEN THE SYSTEM MUST display the specializations, professional pathways, and areas of focus in a simple manner |Must| S2 |
| RF2 | IF the user consults a course, THEN THE SYSTEM MUST display the course prerequisites and corequisites in an ordered and chronological manner|Must| S1 |
| RF3 | IF the user reviews their academic plan, THEN THE SYSTEM SHOULD list suggested courses in an ordered and chronological manner |Should| S3 |
| RF4 | IF the user explores academic options, THEN THE SYSTEM COULD display research groups (seedbeds) according to the user’s area of preference |Could| S4 |
| RF5 | IF the user consults general information, THEN THE SYSTEM MUST allow filtering of the information for greater clarity |Must| S1 |
| RF6 | IF the user selects a preference regarding their career, THEN THE SYSTEM SHOULD display the complete roadmap for that preference in timeline style | Must | S1 |
| RF7 | IF the user defines their professional goals, THEN THE SYSTEM MUST allow the selection of career preferences based on what has already been completed or reviewed |Must| S2 |
| RF8 | BEFORE the user accesses personalized functionalities, THE SYSTEM MUST allow login to the application |Must| S2 |
| RF9 | IF the user consults a course, THEN THE SYSTEM MUST display the course credits |Must| S1 |
| RF10 | IF the user views an academic semester, THEN THE SYSTEM MUST display the total number of credits per semester in numeric form |Must| S1 |
| RF11 | IF the user enters their preferences, THEN THE SYSTEM MUST suggest areas of focus based on those preferences |Must| S2 |
| RF12 | IF the user configures their profile, THEN THE SYSTEM MUST allow the student to enter their preferences for greater personalization |Must| S2 |
| RF13 | IF the user creates their academic profile, THEN THE SYSTEM SHOULD allow the student to enter their current semester to validate the academic process |Should| S3 |
| RF14 | IF the user completes their academic planning, THEN THE SYSTEM COULD allow exporting the study plan in PDF format for easier viewing |Could| S4 |
| RF15 | WHEN the system generates the academic plan, THE SYSTEM MUST validate that the course sequence complies with the academic requirements to allow enrollment in the different courses |Must| S1 |
| RF16 | IF the user consults a course, THEN THE SYSTEM COULD display the course language requirement for validation purposes |Could| S4 |
| RF17 | IF the user selects a course, THEN THE SYSTEM MUST display the course description to provide prior knowledge of the course |Must| S2 |
| RF18 | IF the user reviews their academic profile, THEN THE SYSTEM SHOULD display technology recommendations according to the user’s preferences |Should| S3 |
| RF19 | IF the user defines career preferences, THEN THE SYSTEM COULD recommend companies related to those preferences |Could| S4 |
| RF20 | IF the user consults a specialization, THEN THE SYSTEM COULD display the cost of the specialization in Colombian currency |Could| S4 |
| RF21 | WHILE the user navigates the platform, THE SYSTEM COULD display career news and updates clearly and comprehensively |Could| S4 |
| RF22 | IF the user wants to modify their profile, THEN THE SYSTEM SHOULD allow the user to edit career preferences to improve profile personalization |Should| S3 |
| RF23 | IF the user decides to delete information, THEN THE SYSTEM SHOULD allow the user to delete career preferences to improve profile personalization |Should| S3 |
| RF24 | IF the user updates their profile, THEN THE SYSTEM MUST allow the student to edit their interests to enhance profile personalization |Must| S2 |
| RF25 | IF the user manages their profile, THEN THE SYSTEM MUST allow the user to delete the student’s interests to improve profile personalization |Must| S2 |
| RF26 | IF the user progresses academically, THEN THE SYSTEM MUST allow the student to edit their current semester to ensure the information aligns with the profile |Should| S3 |
| RF27 | IF the user explores academic opportunities, THEN THE SYSTEM COULD display exchange program options |Could| S4 |

### 2.2 Usability Requirements

| ID | Requirement |
|:--:|-------------|
| US-01 | The web app shall allow a new user to generate an academic roadmap in less than 5 minutes without external assistance |
| US-02 | The web app shall load each page in less than 3 seconds under normal internet conditions |
| US-03 | The web app shall provide confirmation messages when a user saves, edits, or deletes career preferences |
| US-04 | The web app shall display an error message indicating the incorrect input field and the required correction |
| US-05 | The web app shall adapt its interface responsively when accessed from a mobile device without loss of functionality |

### 2.3 Logical Database Requirements (LDR)

| ID | Requirement |
|:--:|-------------|
| LDR-01 | THE SYSTEM SHALL store user profile information including name, email, current semester, and selected career preferences |
| LDR-02 | THE SYSTEM SHALL maintain a database of courses including course code, name, credits, description, prerequisites, corequisites, and language requirements  |
| LDR-03 | THE SYSTEM SHALL define a one-to-many relationship between specializations and courses, where one specialization can include multiple courses  |
| LDR-04 | THE SYSTEM SHALL ensure that course prerequisites must exist in the database before being assigned to another course  |
| LDR-05 | THE SYSTEM SHALL store user preference data persistently until the user explicitly deletes or modifies it  |

### 2.4 Design Constraints (DC)

| ID | Constraint |
|:--:|------------|
| DC-01 | The system shall be developed using the Django framewor  |
| DC-02 | The system shall use Bootstrap for the user interface design |
| DC-03 | The system shall be deployed in a web environment compatible with modern browsers (Chrome, Firefox, Edge)  |
| DC-04 | The system shall store data using a relational database management system  |
| DC-05 | The project shall be managed and documented using GitHub |

## 3. Video

### Link: https://youtu.be/tpzekuQx8mg?si=e41DEBoSKQN1urd9

</details>

<!-- ------------------------------------------ -->

<!-- AQUÍ INICIA EL CONTENEDOR DEL ENTREGABLE 2 -->

<details>

<summary><strong>Deliverable 2 - Solution Design + Functionality Preview</strong></summary>

# Deliverable 2 - Solution Design + Functionality Preview

## 1. Architecture & Data

### 1.1 Deployment diagram

<img/>

Description:

- 
- 
-

### 1.2 Component Diagram

<img/>

Description:

- 
- 
-

### 1.2 Data Model

<img/>

Description:

- 

Entities:

- 
-
-

Relationships:

-
- 

## 2. Mockups

- https://www.magicpatterns.com/c/2dngyalmgtafjtopsncrlz/preview

- <img width="1397" height="836" alt="image" src="https://github.com/user-attachments/assets/dc95b344-c9e5-439e-90b1-9e38e2435312" />

- <img width="1416" height="835" alt="image" src="https://github.com/user-attachments/assets/8a5e315f-d015-4428-ae6f-bbad2d138cce" />

- <img width="1398" height="834" alt="image" src="https://github.com/user-attachments/assets/3ba841ad-ff13-49bc-91e3-abff938e9ba9" />

## What? — Main Content Groups

### RF15 – Validate course sequence (prerequisites / corequisites)
- Visual indicators on each course card  
  - Orange dot = prerequisite  
  - Purple dot = corequisite  
- Course detail view with sections showing prerequisites and corequisites as clickable chips.

### RF28 – Automatically generate the academic roadmap
- Horizontal timeline with **9 semesters**, generated dynamically based on the selected specialization.
- Specialization courses (semesters 6–9) are automatically inserted depending on the chosen specialization.

### RF6 – Show roadmap by semester
- 9 semester columns connected by a horizontal timeline.
- Course cards stacked vertically inside each semester.
- Each card shows:
  - Course name
  - Course code
  - Credits
  - Status

### RF7 – Select career preferences
- Form with multi-select chips for interests and technologies.
- Radio buttons for career goals.
- Dynamic panel showing personalized recommendations.

### RF11 – Suggest focus areas based on preferences
- Side panel with results including:
  - Suggested focus area
  - Recommended technology stack
  - Key courses.

### RF12 – Enter student preferences
- Three input sections:
  - Interests (chips)
  - Technologies (chips)
  - Career goal (radio buttons)

---

## Where? — Information Structure

The page header contains the **title, subtitle, and the selected specialization badge** to give context to the user. The **main area** is the central workspace where the primary content appears. In the roadmap screen, it displays a **horizontal scrollable timeline with semester columns and course cards**. In the preferences screen, it shows a **form that occupies most of the page and contains the three sections: interests, technologies, and career goals**. A **side panel on the right side** is used to display additional information such as **recommended focus areas, technology stack, and key courses**, remaining visible while the user interacts with the main content.

---

## How? — User Interaction

### RF6 – Semester roadmap
→ The user navigates horizontally using ◀ ▶ buttons or scroll to explore the 9 semesters.

### RF28 – Automatically generate roadmap
→ The user goes to *Specializations* → clicks **"Explore Path"** → the app saves `selectedSpecialization` → the user is redirected to the Roadmap → semesters 6–9 are automatically filled with courses from that specialization.

### RF15 – Validate prerequisites / corequisites
→ The user clicks a course card in the roadmap → the course detail view opens → prerequisites and corequisites appear as clickable chips that navigate to related courses.

### RF7 – Select preferences
→ The user selects or deselects interests and technologies by clicking chips → selects a career goal with a radio button → clicks **"Save Preferences"**.

### RF11 – Suggest focus areas
→ After saving preferences → a loading animation appears → the right panel updates with personalized recommendations (focus area, technology stack, courses).

### RF12 – Enter preferences
→ Progressive 3-step form in the same view:
1. Interests  
2. Technologies  
3. Career goal  

Then the user clicks **Save**.


## 3. Repository

### Link:

- https://github.com/juanjosediazrodriguez/P1-roadmap-grupo5.git

## 4. Video

### Link:

- 


</details>

<!-- ------------------------------------------ -->

<!-- AQUÍ INICIA EL CONTENEDOR DEL ENTREGABLE 3 -->



<!-- ------------------------------------------ -->