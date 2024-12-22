# PA: Product and Presentation

ManageMe aims to provide a simple, intuitive platform that empowers individuals and teams to effectively manage projects, organize tasks, and collaborate seamlessly across devices.

## A9: Product

> Brief presentation of the product developed.

### 1. Installation

> Link to the release with the final version of the source code in the group's Git repository.\
> Include the full Docker command to start the image available at the group's GitLab Container Registry using the production database.

### 2. Usage

#### 2.1. Administration Credentials

Administration URL: localhost8001/supersecretlogin

| Username | Password |
|----------|----------|
| admin123 | password123 |

#### 2.2. User Credentials

| Type | Username | Password |
|------|----------|----------|
| owner of 5 projects | user 1 | password |
| member of 5 projects | user 1 | password |

### 3. Application Help

We have a F.A.Q page with various frequently asked questions that help the user navigate the website.

### 4. Input Validation

> Describe how input data was validated, and provide examples to scenarios using both client-side and server-side validation.

When someone tries to register or login with an email that doesn't have an @, for example, an error pops up asking the user to include it.(client-side)?

### 5. Check Accessibility and Usability

 Accessibility(not available): https://gitlab.up.pt/lbaw/lbaw2425/lbaw24146/-/blob/Testes/Teste%20de%20acessibilidade.pdf<br>
 Usability: https://gitlab.up.pt/lbaw/lbaw2425/lbaw24146/-/blob/Testes/Teste%20de%20usabilidade.pdf

### 6. HTML & CSS Validation

 HTML: https://gitlab.up.pt/lbaw/lbaw2425/lbaw24146/-/blob/Testes/valida%C3%A7%C3%A3o%20de%20html.pdf?ref_type=heads<br>
 CSS: https://gitlab.up.pt/lbaw/lbaw2425/lbaw24146/-/blob/Testes/Valida%C3%A7%C3%A3o%20de%20css.pdf?ref_type=heads

### 7. Revisions to the Project

> Describe the revisions made to the project since the requirements specification stage.

### 8. Implementation Details

#### 8.1. Libraries Used

The only library used was bootstrap that was used to make the website look better.
SCREENSHOT

#### 8.2 User Stories

> This subsection should include all high and medium priority user stories, sorted by order of implementation. Implementation should be sequential according to the order identified below.
>
> If there are new user stories, also include them in this table. The owner of the user story should have the name in **bold**. This table should be updated when a user story is completed and another one started.

| US Identifier | Name | Module | Priority | Team Members | State |
|---------------|------|--------|----------|--------------|-------|
| US01 | Full-Text search | Module|High |  **Rafael** |implemented|
| US02 | Registration | Module|High | **Tiago Pinheiro** |implemented|
| US03 | Login | Module|High |  **Tiago Pinheiro** |implemented|
| US04 | Logout | Module|High | **Diogo** |implemented|
| US05 | Create a project | Module|High  | **Tiago Rocha** |implemented|
| US06 | View my profile | Module|High |  **Diogo** |implemented|
| US07 | Check my projects | Module|High |  **Tiago Rocha** |implemented|
| US08 | Edit my profile | Module|High |  **Rafael** |implemented|
| US09 | View tasks’ details | Module|High |  **Tiago Rocha** |implemented|
| US10 | Search and browse tasks | Module|High |  **Rafael** |implemented|
| US11 | Invite/Add user to project | Module|High |  **Tiago Pinheiro** |implemented|
| US12 | Create task | Module|High |  **Rafael** |implemented|
| US13 | Manage tasks | Module|High | **Rafael** |implemented|
| US14 | Delete an owned project | Module|High |  **Tiago Pinheiro** |implemented|
| US15 | Administrator accounts | Module|High |  **Tiago Pinheiro** |implemented|
| US16 | Administer User accounts | Module|High | **Tiago Pinheiro** |implemented|
| US001 | Full-Text search users | Module|Medium | ** Rafael ** |implemented|
| US002 | Search over Multiple Attributes | Module|Medium |  **Rafael** |implemented|
| US003 | Search Filters | Module|Medium |  **Rafael** |implemented|
| US004 | See Home | Module|Medium |  **Tiago Rocha** |implemented|
| US005 | See about | Module|Medium |  **Tiago Rocha** |implemented|
| US006 | Consult Contacts | Module|Medium |  **Tiago Rocha** |implemented|
| US007 | Consult FAQ | Module|Medium |  **Tiago Rocha** |implemented|
| US008 | Placeholders in Form Inputs | Module|Medium | ** Rafael** |implemented|
| US009 | Contextual Error Messages | Module|Medium |  **Diogo** |implemented|
| US010 | Contextual Help | Module|Medium |  **Diogo** |implemented|
| US103 | Recover Password | Module|Medium |  **Tiago Pinheiro** |implemented|
| US206 | Delete account | Module|Medium |  **Tiago Pinheiro** |implemented|
| US207 | Mark projects as favorites | Module|Medium |  **Tiago Rocha** |implemented|
| US208 | Profile picture support |Module| Medium |  **Tiago Rocha** |implemented|
| US209 | View personal notifications | Module|Medium |  **Diogo** |implemented|
| US210 | Following |Module| Medium |  **Diogo** |implemented|
| US211 | Follower | Module|Medium |  **Diogo** |implemented|
| US212 | Unfollow | Module|Medium |  **Diogo** |implemented|
| US303 | Submit assigned task as complete | Module|Medium |  **Rafael** |implemented|
| US304 | Leave project | Module|Medium | **Tiago Pinheiro** |implemented|
| US305 | View project team | Module|Medium | **Tiago Pinheiro** |implemented|
| US306 | View project team’s members profiles | Module|Medium |  **Tiago Pinheiro** |implemented|
| US307 | Notification - Assigned to task | Module|Medium |  **Tiago Rocha** |implemented|
| US308 | Notification - Change in project manager’s team | Module|Medium |  **Tiago Rocha** |implemented|
| US309 | Notification - Completed task | Module|Medium |  **Tiago Rocha** |implemented|
| US310 | Comment on tasks | Module|Medium | **Tiago Rocha** |implemented|
| US404 | Complete assigned tasks | Module|Medium |  **Tiago Pinheiro** |implemented|
| US405 | Edit project details | Module|Medium |  **Tiago Rocha** |implemented|
| US406 | Assign tasks to members | Module|Medium |  **Rafael** |implemented|
| US407 | Notification - Accepted invite to project | Module|Medium |  **Tiago Rocha** |implemented|
| US408 | Delete projects' forum messages | Module|Medium |  **Tiago Rocha** |implemented|
| US502 | Assign new manager | Module|Medium | **Diogo** |implemented|
| US503 | Remove members from the project | Module|Medium |  **Diogo** |implemented|
| US603 | Delete user account | Module|Medium | **Tiago Pinheiro** |implemented|
| US604 | Suspend and unsuspend user accounts | Module|Medium |  **Tiago Rocha** |implemented|
| US605 | Browse projects | Module|Medium |  **Diogo** |implemented|
| US606 | View project details | Module|Medium |  **Diogo** |implemented|
| US607 | Suspend and unsuspend projects | Module|Medium |  **Tiago Rocha** |implemented|
| US608 | Delete project | Module|Medium |  **Tiago Rocha** |implemented|

## A10: Presentation

> This artifact corresponds to the presentation of the product.

### 1. Product presentation

> Brief presentation of the product and its main features (2 paragraphs max).
>
> Slides used during the presentation should be added, as a PDF file, to the group's repository and linked to here.

### 2. Video presentation

> Screenshot of the video plus the link to the lbawYYgg.mp4 file.

> * Upload the lbawYYgg.mp4 file to Moodle.
> * The video must not exceed 2 minutes.

---

## Revision history

Changes made to the first submission:

1. Item 1
2. ..

---

GROUPYYgg, DD/MM/20YY

* Tiago de Pinho Bastos de Oliveira Pinheiro, up202207890@fe.up.pt (Editor)
* Diogo Paulo Gomes Dias Leite Neves, up202108460@fe.up.pt
* Rafael Costa Pires, up202208602@fe.up.pt
* Tiago Grilo Ribeiro Rocha, up202206232@fe.up.pt