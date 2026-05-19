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

<img width="1381" height="441" alt="careermap_deploy drawio" src="https://github.com/user-attachments/assets/e9e0bfc7-2960-4a62-ba06-b1174bba168c" />

Description:

- Users on PC/mobile access the app via HTTP.
- The Django project runs on a Linux VM (GCP). (_**Note:**_ _The project currently runs in django server on localhost. The plan is to deploy it on GCP Server in the future_)
- OS tools: Python, pip, git.
- Project deps from requirements.txt: Django, matplotlib, pandas.
- Apps: roadmap, auth, accounts.
- DB: SQLite3.
- External over HTTP: Bootstrap (UI).

### 1.2 Component Diagram

<img/>
<img width="1292" height="527" alt="image" src="https://github.com/user-attachments/assets/a1e661f5-d873-4e6d-b5a7-dcb80d2f6f89" />

Description:

- Auth: module responsible for user authentication within the system. It manages credential validation and controls access to the functionalities available to each user.
- Roadmap: main module of the system where the student's academic roadmap is generated and displayed. In this module, available specializations, course descriptions, course credits, and semester credits are shown, and the necessary requirements to build the roadmap are validated. It also allows users to search for general academic information and suggests focus areas based on the user’s preferences.
- Accounts: module responsible for managing user preferences within the system. In this module, the user can select and enter their academic preferences, which are later used by the system to suggest focus areas and personalize the academic roadmap.

### 1.2 Data Model

<img width="1351" height="699" alt="DB drawio (1)" src="https://github.com/user-attachments/assets/85dc0672-b9be-45a9-9c5c-006280775822" />

auth → User

accounts → UserProfile, Interest, CareerPreference

roadmap → Specialization, Course, Roadmap, RoadmapSemester, course_specialization, course_prerequisite, course_corequisite, roadmap_semester_course

### auth
El modelo `User` tiene una relación **1 a 1** con `UserProfile`, y relaciones **1 a N** con `Interest`, `CareerPreference` y `Roadmap`, ya que un usuario puede tener múltiples intereses, preferencias y roadmaps generados.

### accounts
`UserProfile` extiende al usuario con una relación **1 a 1**. `Interest` y `CareerPreference` se relacionan **N a 1** con `User`. Adicionalmente, `CareerPreference` tiene una relación **N a 1** con `Specialization`, indicando que una preferencia apunta a una especialización específica.

### roadmap
`Specialization` y `Course` se relacionan a través de la tabla intermedia `course_specialization` (**M a N**). `Course` se relaciona consigo mismo mediante `course_prerequisite` y `course_corequisite` (**M a N reflexivas**). `Roadmap` se relaciona **N a 1** con `User` y `Specialization`. `RoadmapSemester` se relaciona **N a 1** con `Roadmap`, y a través de `roadmap_semester_course` (**M a N**) con `Course`, representando los cursos asignados a cada semestre del roadmap.



## 2. Mockups

- https://www.magicpatterns.com/c/2dngyalmgtafjtopsncrlz/preview

Note: You can log in to the app using any email address (it must include an “@”) and a password.

- <img width="1397" height="836" alt="image" src="https://github.com/user-attachments/assets/dc95b344-c9e5-439e-90b1-9e38e2435312" />

- <img width="1416" height="835" alt="image" src="https://github.com/user-attachments/assets/8a5e315f-d015-4428-ae6f-bbad2d138cce" />

- <img width="1398" height="834" alt="image" src="https://github.com/user-attachments/assets/3ba841ad-ff13-49bc-91e3-abff938e9ba9" />

## What?

The roadmap view is the central feature of the application. It displays a **timeline with nine semesters**, where each semester contains a set of course cards. Each card includes the course name, course code and number of credits. Courses are arranged vertically within each semester so the student can easily see their academic progression.

To help students understand course dependencies, the interface includes **visual indicators for prerequisites and corequisites**. For example, an orange indicator represents a prerequisite and a purple indicator represents a corequisite. When a student clicks on a course card, a detail view opens showing the course description along with its prerequisites and corequisites.

The system also allows students to **select their career preferences**. In this section, students can choose their interests, preferred technologies and career goals. These options are presented using selectable chips and radio buttons. Based on this information, the platform provides **recommendations such as suggested focus areas, relevant technologies and key courses** related to the student's interests.

---

## Where?

The interface is organized with a **header, a main workspace and an optional side panel**. The header contains the page title and information about the currently selected specialization so the student always knows which path they are exploring. The main area is where most of the interaction happens. For example, in the roadmap screen it displays the horizontal semester timeline with all the course cards. In the preferences page, the same space is used for the form where students enter their interests, technologies and career goals. When recommendations are generated, a **panel on the right side of the screen** shows the suggested focus areas, technologies and courses while the user continues interacting with the main content.

---

## How?

Students can explore the roadmap by **scrolling horizontally through the semesters**. This allows them to move easily from the first semesters to the later ones where specialization courses appear.

To generate a roadmap, the student first goes to the **Specializations section** and selects one of the available options. After choosing a specialization, the system redirects the user to the roadmap page and automatically fills the later semesters with the courses related to that specialization.

When the student clicks on a course card, a **course detail view** opens. This view shows additional information about the course and lists its prerequisites and corequisites, which can also be clicked to navigate to related courses.

Finally, in the preferences section, students can select their interests and technologies and choose a career goal. Once they save their preferences, the system processes this information and displays **personalized recommendations** such as suggested focus areas, technologies and important courses to consider.

## 3. Repository

### Link:

- https://github.com/juanjosediazrodriguez/P1-roadmap-grupo5.git

## 4. Video

### Link:

- https://youtu.be/CLyfxrjDzHQ


</details>

<!-- ------------------------------------------ -->

<!-- AQUÍ INICIA EL CONTENEDOR DEL ENTREGABLE 3 -->

<details>

<summary><strong>Deliverable 3 - MVP Preview</strong></summary>

# Deliverable 3 - MVP

## 1. Architecture & Data

### 1.1 Deployment diagram

<img width="1381" height="441" alt="careermap_deploy_V2 drawio" src="https://github.com/user-attachments/assets/8b98a239-1f80-46dd-9c43-0c504d67a8cc" />

### Changes in this sprint (vs. Deliverable 2):

- The “auth” app was removed because we decided to use Django's built-in “Authentication & Authorization” system instead during this sprint to manage user accounts. 
- The Track and Emphasis Line models were added to the database.
- A small correction: the old “roadmap” model is now called “RoadmapState,” as it appears in the current project.

### 1.2 Component Diagram

<img width="1200" height="569" alt="Component Diagram  drawio (2)" src="https://github.com/user-attachments/assets/d2e99a97-e3c7-4953-84c7-51edf2ec5211" />

### Module descriptions (brief):

- The roadmap component centralizes the visualization and generation of the undergraduate academic plan, organizing courses by semester and displaying information such as credits and course descriptions. Additionally, it uses the logic defined in views.py to build the roadmap, validate academic relationships, and present the information interactively.
- The accounts component manages user authentication and personalization, including registration, login, logout, and the management of academic preferences.

### Changes in this sprint:

- The names of the functional requirements (FRs) were corrected according to the implemented functionalities, including those directly implemented within views.py.
- The remaining FRs for Sprint 3 were added.
- The auth component was removed.

### 1.3 Data Model

<img width="1351" height="699" alt="DB drawio (1)" src="https://github.com/user-attachments/assets/85dc0672-b9be-45a9-9c5c-006280775822" /><br>


Authentication & Authorization (Django) → User

accounts → UserProfile, Interest, CareerPreference

roadmap → Specialization, Course, Roadmap, RoadmapSemester, course_specialization, course_prerequisite, course_corequisite, roadmap_semester_course

### Authentication & Authorization (Django)
The `User` model has a **one-to-one** relationship with `UserProfile`, and **one-to-many** relationships with `Interest`, `CareerPreference`, and `Roadmap`, since a user can have multiple interests, preferences, and generated roadmaps.

### accounts
`UserProfile` extends the user with a **1-to-1** relationship. `Interest` and `CareerPreference` have **N-to-1** relationships with `User`. Additionally, `CareerPreference` has an **N-to-1** relationship with `Specialization`, indicating that a preference points to a specific specialization.

### roadmap
`Specialization` and `Course` are related through the intermediate table `course_specialization` (**M to N**). `Course` is related to itself via `course_prerequisite` and `course_corequisite` (**reflexive M to N**). `Roadmap` has an **N-to-1** relationship with `User` and `Specialization`. `RoadmapSemester` has an **N-to-1** relationship with `Roadmap`, and through `roadmap_semester_course` (**M-to-N**) with `Course`, representing the courses assigned to each semester of the roadmap.

### Changes in this sprint:

No major changes were made, but to mention a few minor adjustments:

- Courses can now also be part of a track or emphasis line.
- In the last sprint, User was proposed to be part of auth, but it is now managed directly from the Django database: Authentication & Authorization.

## 2. Corporate Image

### Brand elements (now applied across templates):

### Name: CareerMap EAFIT

### Logo:

<img width="344" height="85" alt="CareerMap_logo_v2" src="https://github.com/user-attachments/assets/8d28eefd-61c6-497b-a425-28763aedee58" />
 
### Slogan: “The map for those who want to go far.”
 
### Palette:

  - Primary institutional blue: #0057B8
  - Deep blue: #003B7A
  - Technological cyan: #00B8D9
  - Achievement green: #22C55E
  - Accent orange: #F97316
  - Base white: #FFFFFF
  - Light background gray: #F5F7FA
  - Text gray: #1F2937

### Integrated in the main interface:

<img width="1381" height="441" alt="CareerMap with Logo" src="https://github.com/user-attachments/assets/ee2a73d0-4c36-403e-a3ea-cbd9d9b92c7a" />

### UI usage: 
Bootstrap 5 components for navigation and responsive layout, clean cards to display courses by semester, detail modals for prerequisites and corequisites, drag-and-drop interaction to reorganize the roadmap, and compact forms for authentication and preference management.


## 4. Video

### Link: 

- https://youtu.be/Tt8gR6DHRf0

#### Note: The video has been sped up a bit for time reasons, but if you want to watch it at its original speed, set the playback speed to 0.85.

</details>

<!-- ------------------------------------------ -->

<!-- AQUÍ INICIA EL CONTENEDOR DEL ENTREGABLE 4 -->

<details>

<summary><strong>Deliverable 4 - PMV + Documentation</strong></summary>

# Deliverable 4 PMV + Documentation
## 1. Project requirements

| Requirement identifier | Requirement Description | Developed (Yes / No) | Sprint |
|------------------------|-------------------------|----------------------|---------|
|#RF5 - Search general information | IF the user consults general information, THEN THE SYSTEM MUST allow searching of the information for greater clarity. |Yes|1|
|#RF9 - Display course credits|IF the user consults a course, THEN THE SYSTEM MUST display the course credits.|Yes|1|
|#RF10 - Display total credits per semester| IF the user views an academic semester, THEN THE SYSTEM MUST display the total number of credits per semester in numeric form.|Yes|1|
|#RF17 - Display course description | IF the user selects a course, THEN THE SYSTEM MUST display the course description to provide prior knowledge of the course. |Yes|1|
|#RF1 - View specializations, career paths, and focus areas|IF the user accesses the academic module, THEN THE SYSTEM MUST display the specializations, professional pathways, and areas of focus in a simple manner |Yes|1|
|#RF7 - Select career preferences|IF the user defines their professional goals, THEN THE SYSTEM MUST allow the selection of career preferences based on what has already been completed or reviewed|Yes|2|
|#RF11 - Suggest focus areas based on student preferences|IF the user enters their preferences, THEN THE SYSTEM MUST suggest areas of focus based on those preferences|Yes|2|
|#RF12 - Enter student preferences|IF the user configures their profile, THEN THE SYSTEM MUST allow the student to enter their preferences for greater personalization|Yes|2|
|#RF6 - Display a course roadmap by semester|#RF6 - Display a course roadmap by semester|Yes|2|
|#RF15 - Validate that the course sequence meets the requirements (pre-requirements and co-requirements)|WHEN the system generates the academic plan, THE SYSTEM MUST validate that the course sequence complies with the academic requirements to allow enrollment in the different courses.|Yes|2|
|#RF28 - Generate an academic roadmap automatically|IF the user enters their career preferences and current semester, THEN THE SYSTEM MUST generate an academic roadmap by semester, considering prerequisites, credits, and graduation requirements|Yes|2|
|#RF3 - List suggested courses|IF the user reviews their academic plan, THEN THE SYSTEM SHOULD list suggested courses in an ordered and chronological manner|Yes|3|
|#RF13 - Enter the student’s current semester|IF the user creates their academic profile, THEN THE SYSTEM SHOULD allow the student to enter their current semester to validate the academic process|Yes|3|
|#RF22 - Edit career preferences|IF the user wants to modify their profile, THEN THE SYSTEM SHOULD allow the user to edit career preferences to improve profile personalization|Yes|3|
|#RF23 - Delete career preferences|IF the user decides to delete information, THEN THE SYSTEM SHOULD allow the user to delete career preferences to improve profile personalization|Yes|3|
|#RF26 - Edit the student’s current semester|IF the user progresses academically, THEN THE SYSTEM MUST allow the student to edit their current semester to ensure the information aligns with the profile|Yes|3|
|#RF25 - Delete student interests|IF the user manages their profile, THEN THE SYSTEM MUST allow the user to delete the student’s interests to improve profile personalization|Yes|3|
|#RF24 - Edit student interests|IF the user updates their profile, THEN THE SYSTEM MUST allow the student to edit their interests to enhance profile personalization|Yes|3|
|#RF8 - Application login|BEFORE the user accesses personalized functionalities, THE SYSTEM MUST allow login to the application|Yes|3|
|#RF20 - Display specialization costs|IF the user consults a specialization, THEN THE SYSTEM COULD display the cost of the specialization in Colombian currency|Yes|4|
|#RF16 - Display language requirement for each course|IF the user consults a course, THEN THE SYSTEM COULD display the course language requirement for validation purposes|Yes|4|
|#RF14 - Export the degree curriculum (study plan)|IF the user completes their academic planning, THEN THE SYSTEM COULD allow exporting the study plan in PDF format for easier viewing|Yes|4|
|#RF4 - Display research groups (seedbeds)|IF the user explores academic options, THEN THE SYSTEM COULD display research groups (seedbeds) according to the user’s area of preference|Yes|4|
|#RF27 - Display exchange program options|IF the user explores academic opportunities, THEN THE SYSTEM COULD display exchange program options|No|4|
|#RF21 - Display career news and updates|WHILE the user navigates the platform, THE SYSTEM COULD display career news and updates clearly and comprehensively|No|4|
|#RF19 - Recommend companies based on career preferences|IF the user defines career preferences, THEN THE SYSTEM COULD recommend companies related to those preferences|No|4|

## 2. System design

### 2.1. Deployment View

<img width="1382" height="541" alt="DiagramaDespliegueV3 drawio (2)" src="https://github.com/user-attachments/assets/9e4272dc-7303-402a-99a5-e1978c4ed906" />



#### **What's New:**

- New platform hosting the project: AWS Server
- Added dependency on the Google - gemini
- Added programming language used: JavaScript
- Added library used: Google - genai

### 2.2. Implementation View

<img width="1200" height="569" alt="ComponentDiagram drawio" src="https://github.com/user-attachments/assets/12dc994c-09e0-4bb3-856e-6c888e3c3fcf" />

#### **What's New:**

- The size of the roadmap component has been increased
- Sprint 4 requirements have been added

### 2.3. Data Model

<img width="1200" height="569" alt="datamodel drawio" src="https://github.com/user-attachments/assets/9bb4ae0a-ec9c-40ce-9bd7-552a4448db88" />

#### **What's New:**

- An updated version of the original model, with clearer definitions of cardinalities and the `User` table from Django.
- A more accurate representation of the existing intermediate tables
- The tables are divided into their components based on their colors: Green->accounts; Orange->roadmap; Blue->Django

## 3. Usability analysis

| Comment / Observation | Possible improvement action | Improvement implementation (Yes / No) |
|-----------------------|-----------------------------|----------------------------------------|
| It would be helpful to have a user guide to better understand how to use each menu option. | Implement a small guide within the academic map. | No |
| When creating a password, it says that 8 characters are allowed, but 8 numbers are not accepted. | Improve the instructions for completing the field. | No |
| It would be useful if course prerequisites were highlighted when moving courses between semesters. | When moving a course that has prerequisites, highlight it in orange for better student visibility. | Yes |
| It would be good if the cost of specializations appeared. | Add a section showing the total cost of the specializations. | Yes |
| Being able to modify semester courses to customize the curriculum would be useful. | Make the roadmap interactive for better student personalization. | Yes |
| It would be helpful to receive recommendations for courses to select, since there are many options available. | Provide recommendations for professional pathways, focus areas, and specializations according to the selected preferences. | Yes |
| It would be useful if eligible cards could be moved between semesters without selecting an option first. | Allow cards to be moved between semesters without the need to choose an option beforehand. | No |
| It would be good if the system explained when or on what the university’s bilingualism policy depends. | Add information about language prerequisites required for certain courses and graduation requirements. | Yes |

## 4. Video

### Link: https://youtu.be/lLnKh15r5EY