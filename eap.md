# EAP: Architecture Specification and Prototype

ManageMe aims to provide a simple, intuitive platform that empowers individuals and teams to effectively manage projects, organize tasks, and collaborate seamlessly across devices.

## A7: Web Resources Specification

> This document outlines the architecture of the web application developed, detailing the resource catalog, the attributes of each resource, and the structure of JSON responses. It follows the OpenAPI specification and is written in YAML format.

### 1. Overview

> This section provides an overview of the entire web application to be implemented, identifying and briefly describing the modules. The web resources included in the vertical prototype are specified in detail within the individual documentation for each module in the OpenAPI specification.

|  |  |
|--|--|
| M01: Home | Web resources for displaying user details. |
| M02: Admin | Web resources for administrative functionalities. Includes admin login/logout, admin dashboard, and tools for managing system-level features. |
| M03: Profile | Web resources for user profile management. Includes the ability to view and edit personal profile details. |
| M04: Authentication | Web resources for user authentication. Includes user registration, login/logout, and credential recovery. |
| M05: Projects | Web resources for project management. Includes features for creating projects, viewing project details, and performing searches for projects. |
| M06: Tasks | Web resources for task management. Includes features for creating tasks, viewing task details, and performing searches for tasks. |

### 2. Permissions

> This section defines the permissions used by each module, necessary to access its data and features.

|  |  |  |
|--|--|--|
| **PUB** | Public | User without privileges |
| **USR** | Authenticated_User | Authenticated User |
| **MBR** | Project_member | Authenticated User that is a member of a project |
| **MNG** | Project_manager | Authenticated User that is a manager of a project |
| **OWN** | Project_Owner | Authenticated User that is the owner of a project |
| **ADM** | Admin | System admin |

### 3. OpenAPI Specification

> OpenAPI specification in YAML format to describe the vertical prototype's web resources.

> https://gitlab.up.pt/lbaw/lbaw2425/lbaw24146/-/blob/up202208602-main-patch-52530/a7_openapi.yaml?ref_type=heads

```yaml
openapi: 3.0.0

info:
  version: '1.0'
  title: 'ManageMe Web API'
  description: 'API Specification for ManageMe Project Management Platform'

servers:
  - url: http://lbaw.fe.up.pt
    description: Production server

tags:
  - name: 'M01: Home'
  - name: 'M02: Admin'
  - name: 'M03: Profile'
  - name: 'M04: Authentication'
  - name: 'M05: Projects'
  - name: 'M06: Tasks'

paths:
  /home:
    get:
      operationId: 'R101'
      summary: 'R101: Show user details'
      description: 'Displays the user details (username and email).'
      tags:
        - 'M01: Home'
      responses:
        '200':
          description: 'User details displayed'

  /admin/unsuspended_users:
    get:
      operationId: 'R201'
      summary: 'R201: Unsuspended users'
      description: 'Displays a list of unsuspended users.'
      tags:
        - 'M02: Admin'
      responses:
        '200':
          description: 'List of unsuspended users displayed'

  /admin/suspended_users:
    get:
      operationId: 'R202'
      summary: 'R202: Suspended users'
      description: 'Displays a list of suspended users.'
      tags:
        - 'M02: Admin'
      responses:
        '200':
          description: 'List of suspended users displayed'

  /admin/pleas_dashboard:
    get:
      operationId: 'R203'
      summary: 'R203: Pleas dashboard'
      description: 'Displays the pleas dashboard.'
      tags:
        - 'M02: Admin'
      responses:
        '200':
          description: 'Pleas dashboard displayed'

  /supersecretlogin:
    get:
      operationId: 'R204'
      summary: 'R204: Admin login form'
      description: 'Displays the admin login form.'
      tags:
        - 'M02: Admin'
      responses:
        '200':
          description: 'Admin login form displayed'
    post:
      operationId: 'R205'
      summary: 'R205: Admin login'
      description: 'Authenticates the admin user.'
      tags:
        - 'M02: Admin'
      requestBody:
        required: true
        content:
          application/x-www-form-urlencoded:
            schema:
              type: object
              properties:
                email:
                  type: string
                  format: email
                password:
                  type: string
                  format: password
              required:
                - email
                - password
      responses:
        '200':
          description: 'Admin authenticated'
        '401':
          description: 'The provided credentials do not match our records'
```

---

## A8: Vertical prototype

The Vertical Prototype includes the implementation of the high priority features, with the objective of presenting a functional prototype, while letting us become more familiar with the laravel code structure.

### 1. Implemented Features

#### 1.1 High priority user stories

| Identifier | Name | Priority | Description | Assigned |Status|
|----------------------|------|----------|-------------|-------------|------|
| US01 | Full-Text search | High | As a User, I want to have access to a full-text search option so that I can search for projects related to what I’m looking for. | Rafael |implemented|
| US02 | Registration | High | As a Visitor, I want to register myself into the system, so that I can authenticate myself. | Tiago Pinheiro |implemented|
| US03 | Login | High | As a Visitor, I want to authenticate into the system, so that I can create and join projects. | Tiago Pinheiro |implemented|
| US04 | Logout | High | As a Authenticated User, I want to be able to logout of my currently authenticated account, so that I can login with a different one or to simply protect my account further. | Diogo |implemented|
| US05 | Create a project | High | As an Authenticated User, I want to be able to create a new project, so that I can start working on it and perhaps invite people to the workspace. | Diogo |implemented|
| US06 | View my profile | High | As an Authenticated User, I want to be able to visualize my own profile, so that I can check if it’s presentable and how I want it to be. | Diogo |implemented|
| US07 | Check my projects | High | As an Authenticated User, I want to be able to check the projects I own or am a part of, so that I can organize myself and keep up with the projects I have ahead of myself. | Diogo |implemented|
| US08 | Edit my profile | High | As an Authenticated User, I want to be able to edit my profile, so that I can change it in case I don’t like how it currently is. | Rafael |implemented|
| US09 | View tasks’ details | High | As a Project Member, I want to be able to check on active tasks’ details, so that I can know what to expect and what to do for the project. | Rafael |implemented|
| US10 | Search and browse tasks | High | As a Project Member, I want to be able to browse and search the active tasks, so that I can know what’s going on with the project outside of the tasks assigned to me. | Rafael |implemented|
| US11 | Invite/Add user to project | High | As a Project Manager, I want to be able to invite new people to the project, so that I can distribute tasks among the members and get work done. | Tiago Pinheiro |implemented|
| US12 | Create task | High | As a Project Manager, I want to be able to create new tasks, so that the other project managers or myself can assign them to members. | Rafael |implemented|
| US13 | Manage tasks | High | As a Project Manager, I want to be able to manage the different created tasks, so that the tasks’ information can always be organized and updated. | Rafael |implemented|
| US14 | Delete an owned project | High | As a Project Owner, I want to be able to delete one of my projects, so that I can organize myself and dispose of abandoned/failed projects. | Tiago Pinheiro |implemented|
| US15 | Administrator accounts | High | As an Administrator, I want to be able to have an account distinguished from Visitors and authenticated users, so that I can make myself known as an administrator and ease my administration of the site. | Tiago Pinheiro |implemented|
| US16 | Administer User accounts | High | As an Administrator, I want to be able to have full control over user accounts, so that I can check them and control potential offensive or disrupting accounts. | Tiago Pinheiro |implemented|
 

#### 1.2. Implemented User Stories

| Identifier | Name | Priority | Description | Assigned |
|----------------------|------|----------|-------------|-------------|
| US01 | Full-Text search | High | As a User, I want to have access to a full-text search option so that I can search for projects related to what I’m looking for. | Rafael |
| US02 | Registration | High | As a Visitor, I want to register myself into the system, so that I can authenticate myself. | Tiago Pinheiro |
| US03 | Login | High | As a Visitor, I want to authenticate into the system, so that I can create and join projects. | Tiago Pinheiro |
| US04 | Logout | High | As a Authenticated User, I want to be able to logout of my currently authenticated account, so that I can login with a different one or to simply protect my account further. | Diogo |
| US05 | Create a project | High | As an Authenticated User, I want to be able to create a new project, so that I can start working on it and perhaps invite people to the workspace. | Diogo |
| US06 | View my profile | High | As an Authenticated User, I want to be able to visualize my own profile, so that I can check if it’s presentable and how I want it to be. | Diogo |
| US07 | Check my projects | High | As an Authenticated User, I want to be able to check the projects I own or am a part of, so that I can organize myself and keep up with the projects I have ahead of myself. | Diogo |
| US08 | Edit my profile | High | As an Authenticated User, I want to be able to edit my profile, so that I can change it in case I don’t like how it currently is. | Rafael |
| US09 | View tasks’ details | High | As a Project Member, I want to be able to check on active tasks’ details, so that I can know what to expect and what to do for the project. | Rafael |
| US10 | Search and browse tasks | High | As a Project Member, I want to be able to browse and search the active tasks, so that I can know what’s going on with the project outside of the tasks assigned to me. | Rafael |
| US11 | Invite/Add user to project | High | As a Project Manager, I want to be able to invite new people to the project, so that I can distribute tasks among the members and get work done. | Tiago Pinheiro |
| US12 | Create task | High | As a Project Manager, I want to be able to create new tasks, so that the other project managers or myself can assign them to members. | Rafael |
| US13 | Manage tasks | High | As a Project Manager, I want to be able to manage the different created tasks, so that the tasks’ information can always be organized and updated. | Rafael |
| US14 | Delete an owned project | High | As a Project Owner, I want to be able to delete one of my projects, so that I can organize myself and dispose of abandoned/failed projects. | Tiago Pinheiro |
| US15 | Administrator accounts | High | As an Administrator, I want to be able to have an account distinguished from Visitors and authenticated users, so that I can make myself known as an administrator and ease my administration of the site. | Tiago Pinheiro |
| US16 | Administer User accounts | High | As an Administrator, I want to be able to have full control over user accounts, so that I can check them and control potential offensive or disrupting accounts. | Tiago Pinheiro |



#### 1.3. Implemented Web Resources


> Module M01: Home

| Web Resource Reference | URL |
|------------------------|-----|
| R101: Show user details | GET /home |

> Module M02: Admin

| Web Resource Reference | URL |
|------------------------|-----|
| R201: Unsuspended users | GET /admin/unsuspended_users |
| R202: Suspended users | GET /admin/suspended_users |
| R203: Pleas dashboard | GET /admin/pleas_dashboard |
| R204: Admin login form | GET /supersecretlogin |
| R205: Admin login | POST /supersecretlogin |
| R206: Admin logout | POST /admin/logout |
| R207: Suspend user | PATCH /admin/user/{id}/suspend |

> Module M03: Profile

| Web Resource Reference | URL |
|------------------------|-----|
| R301: Show profile | GET /profile |
| R302: Update profile | PUT /profile/update |
| R303: Remove profile image | DELETE /profile/remove-image |

> Module M04: Authentication

| Web Resource Reference | URL |
|------------------------|-----|
| R401: Login form | GET /login |
| R402: Authenticate user | POST /login |
| R403: Logout user | GET /logout |
| R404: Logout user | POST /logout |
| R405: Show registration form | GET /register |
| R406: Register user | POST /register |

> Module M05: Projects

| Web Resource Reference | URL |
|------------------------|-----|
| R501: Create project form | GET /projects/create |
| R502: Create new project | POST /projects |
| R503: View project | GET /projects/{project} |
| R504: Delete project | DELETE /projects/{project} |
| R505: My projects | GET /my-projects |
| R506: Search projects | GET /search-projects |
| R507: Invite to project | POST /projects/{project}/invite |

> Module M06: Tasks

| Web Resource Reference | URL |
|------------------------|-----|
| R601: View tasks | GET /projects/{project}/tasks |
| R602: Create task | POST /projects/{project}/tasks |
| R603: Update task | PUT /tasks/{task} |
| R604: Delete task | DELETE /tasks/{task} |
| R605: Create task form | GET /projects/{project}/tasks/create |
| R606: Edit task form | GET /tasks/{task}/edit |
| R607: Search tasks | GET /tasks/search |


### 2. Prototype

 Command to start the Docker image:
 
login:

docker login gitlab.up.pt::5050

upload:

./upload_image.sh

run:

docker run -d --name lbaw24146 -p 8001:80
 
  
user credentials:

username:
nasus@gmail.com

user password:
Boom123_

admin login: localhost/supersecretlogin

user:admin123
password:password123


Link to the source code:
https://gitlab.up.pt/lbaw/lbaw2425/lbaw24146/-/tree/laravel-code?ref_type=heads

---

## Revision history

Changes made to the first submission:

1. Item 1
2. ..

---

GROUP24146, 11/10/2024

* Diogo Paulo Gomes Dias Leite Neves, up202108460@fe.up.pt
* Rafael Costa Pires, up202208602@fe.up.pt
* Tiago de Pinho Bastos de Oliveira Pinheiro, up202207890@fe.up.pt (Editor)
* Tiago Grilo Ribeiro Rocha, up202206232@fe.up.pt