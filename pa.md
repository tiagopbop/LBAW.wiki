# PA: Product and Presentation

ManageMe aims to provide a simple, intuitive platform that empowers individuals and teams to effectively manage projects, organize tasks, and collaborate seamlessly across devices.

## A9: Product

We built a project management website called ManageMe. With this site you are able to colaborate with others seamlessly and look at other peoples' projects if they choose to make them public.

### 1. Installation

https://gitlab.up.pt/lbaw/lbaw2425/lbaw24146/-/tree/PA_component_delievery?ref_type=tags

#### Command to start the Docker image:

* login: `docker login gitlab.up.pt::5050`
* upload: `./upload_image.sh`
* run: `docker run -d --name lbaw24146 -p 8001:80`

### 2. Usage

#### 2.1. Administration Credentials

Administration URL: localhost8001/supersecretlogin

| Username | Password |
|----------|----------|
| admin123 | password123 |

#### 2.2. User Credentials

| Type | email | Password |
|------|-------|----------|
| owner of 5 projects | nasus@gmail.com | Boom123\_ |
| member of 3 projects | pepe1@gmail.com | Boom123\_ |

### 3. Application Help

We have a F.A.Q page with various frequently asked questions that help the user navigate the website.

### 4. Input Validation

> Describe how input data was validated, and provide examples to scenarios using both client-side and server-side validation.

When someone tries to register or login with an email that doesn't have an @, for example, an error pops up asking the user to include it.(client-side)\
![image](uploads/1621514c214c96d62a11efe69fe14362/image.png)\
When someone tries to add an authenticated user that is already part of the project an error pops up(server-side).\
![image](uploads/7e2f41f938e6f135f3b5284b7927e886/image.png)

### 5. Check Accessibility and Usability

Accessibility: https://gitlab.up.pt/lbaw/lbaw2425/lbaw24146/-/blob/Testes/Teste%20de%20acessibilidade.pdf<br>
Usability: https://gitlab.up.pt/lbaw/lbaw2425/lbaw24146/-/blob/Testes/Teste%20de%20usabilidade.pdf

### 6. HTML & CSS Validation

HTML: https://gitlab.up.pt/lbaw/lbaw2425/lbaw24146/-/blob/Testes/valida%C3%A7%C3%A3o%20de%20html.pdf?ref_type=heads\
<br>CSS: https://gitlab.up.pt/lbaw/lbaw2425/lbaw24146/-/blob/Testes/Valida%C3%A7%C3%A3o%20de%20css.pdf?ref_type=heads

### 7. Revisions to the Project

1-search users was change to medium priority (was high).

### 8. Implementation Details

#### 8.1. Libraries Used

The only library used was bootstrap that was used to make the website look better.

#### 8.2 User Stories

| US Identifier | Name | Module | Priority | Team Members | State |
|---------------|------|--------|----------|--------------|-------|
| US01 | Full-Text search | Module | High | **Rafael** | implemented |
| US02 | Registration | Module | High | **Tiago Pinheiro** | implemented |
| US03 | Login | Module | High | **Tiago Pinheiro** | implemented |
| US04 | Logout | Module | High | **Diogo** | implemented |
| US05 | Create a project | Module | High | **Tiago Rocha** | implemented |
| US06 | View my profile | Module | High | **Diogo** | implemented |
| US07 | Check my projects | Module | High | **Tiago Rocha** | implemented |
| US08 | Edit my profile | Module | High | **Rafael** | implemented |
| US09 | View tasks’ details | Module | High | **Tiago Rocha** | implemented |
| US10 | Search and browse tasks | Module | High | **Rafael** | implemented |
| US11 | Invite/Add user to project | Module | High | **Tiago Pinheiro** | implemented |
| US12 | Create task | Module | High | **Rafael** | implemented |
| US13 | Manage tasks | Module | High | **Rafael** | implemented |
| US14 | Delete an owned project | Module | High | **Tiago Pinheiro** | implemented |
| US15 | Administrator accounts | Module | High | **Tiago Pinheiro** | implemented |
| US16 | Administer User accounts | Module | High | **Tiago Pinheiro** | implemented |
| US17 | Search users | Module | Medium | **Rafael** | implemented |
| US18 | Search over Multiple Attributes | Module | Medium | **Rafael** | implemented |
| US19 | Search Filters | Module | Medium | **Rafael** | implemented |
| US20 | See Home | Module | Medium | **Tiago Rocha** | implemented |
| US21 | See about | Module | Medium | **Tiago Rocha** | implemented |
| US22 | Consult Contacts | Module | Medium | **Tiago Rocha** | implemented |
| US23 | Consult FAQ | Module | Medium | **Tiago Rocha** | implemented |
| US24 | Placeholders in Form Inputs | Module | Medium | **Rafael** | implemented |
| US25 | Contextual Error Messages | Module | Medium | **Diogo** | implemented |
| US26 | Contextual Help | Module | Medium | **Diogo** | implemented |
| US27 | Recover Password | Module | Medium | **Tiago Pinheiro** | implemented |
| US28 | Delete account | Module | Medium | **Tiago Pinheiro** | implemented |
| US29 | Mark projects as favorites | Module | Medium | **Tiago Rocha** | implemented |
| US30 | Profile picture support | Module | Medium | **Tiago Rocha** | implemented |
| US31 | View personal notifications | Module | Medium | **Diogo** | implemented |
| US32 | Following | Module | Medium | **Diogo** | implemented |
| US33 | Follower | Module | Medium | **Diogo** | implemented |
| US34 | Unfollow | Module | Medium | **Diogo** | implemented |
| US35 | Submit assigned task as complete | Module | Medium | **Rafael** | implemented |
| US36 | Leave project | Module | Medium | **Tiago Pinheiro** | implemented |
| US37 | View project team | Module | Medium | **Tiago Pinheiro** | implemented |
| US38 | View project team’s members profiles | Module | Medium | **Tiago Pinheiro** | implemented |
| US39 | Notification - Assigned to task | Module | Medium | **Tiago Rocha** | implemented |
| US40 | Notification - Change in project manager’s team | Module | Medium | **Tiago Rocha** | implemented |
| US41 | Notification - Completed task | Module | Medium | **Tiago Rocha** | implemented |
| US42 | Comment on tasks | Module | Medium | **Tiago Rocha** | implemented |
| US43 | Complete assigned tasks | Module | Medium | **Tiago Pinheiro** | implemented |
| US44 | Edit project details | Module | Medium | **Tiago Rocha** | implemented |
| US45 | Assign tasks to members | Module | Medium | **Rafael** | implemented |
| US46 | Notification - Accepted invite to project | Module | Medium | **Tiago Rocha** | implemented |
| US47 | Delete projects' forum messages | Module | Medium | **Tiago Rocha** | implemented |
| US48 | Assign new manager | Module | Medium | **Diogo** | implemented |
| US49 | Remove members from the project | Module | Medium | **Diogo** | implemented |
| US50 | Delete user account | Module | Medium | **Tiago Pinheiro** | implemented |
| US51 | Suspend and unsuspend user accounts | Module | Medium | **Tiago Rocha** | implemented |
| US51 | Browse projects | Module | Medium | **Diogo** | implemented |
| US52 | View project details | Module | Medium | **Diogo** | implemented |
| US53 | Suspend and unsuspend projects | Module | Medium | **Tiago Rocha** | implemented |
| US54 | Delete project | Module | Medium | **Tiago Rocha** | implemented |

## A10: Presentation

This artifact contains the presentation and the video for the final delivery

### 1. Product presentation

ManageMe aims to provide a simple, intuitive platform that empowers individuals and teams to effectively manage projects, organize tasks, and collaborate seamlessly across devices. Some of its features include creating projects with tasks and a forum, changing your profile and following other users, notifications to keep you updated, browsing users and public projects and a forgotten password feature.\
https://gitlab.up.pt/lbaw/lbaw2425/lbaw24146/-/blob/Apresenta%C3%A7%C3%A3o/Manage%20Me.pdf

### 2. Video presentation

![thumbnail](uploads/14077aaf09f2c71040e44758fd254420/thumbnail.webp)
https://gitlab.up.pt/lbaw/lbaw2425/lbaw24146/-/blob/Apresenta%C3%A7%C3%A3o/lbaw24146.mp4

---

## Revision history

Changes made to the first submission:

1. implemented usage guide
2. implemented sorted user stories
3. Listed libraries
4. Listed revisions to the Project
5. Explained application Help
6. Demonstrated input Validation
7. Checked Accessibility and Usability
8. Validated HTML & CSS
9. Product presentation done
10. Video and thumbnail added
---

GROUP24146, 22/12/2024

* Tiago de Pinho Bastos de Oliveira Pinheiro, up202207890@fe.up.pt (Editor)
* Diogo Paulo Gomes Dias Leite Neves, up202108460@fe.up.pt
* Rafael Costa Pires, up202208602@fe.up.pt
* Tiago Grilo Ribeiro Rocha, up202206232@fe.up.pt