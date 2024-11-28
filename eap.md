# EAP: Architecture Specification and Prototype

ManageMe aims to provide a simple, intuitive platform that empowers individuals and teams to effectively manage projects, organize tasks, and collaborate seamlessly across devices.

## A7: Web Resources Specification

> This document outlines the architecture of the web application to be developed, detailing the resource catalog, the attributes of each resource, and the structure of JSON responses. It follows the OpenAPI specification and is written in YAML format.

### 1. Overview

> This section provides an overview of the entire web application to be implemented, identifying and briefly describing the modules. The web resources included in the vertical prototype are specified in detail within the individual documentation for each module in the OpenAPI specification.

|  |  |
|--|--|
| M01: Authentication and User Management | Web resources for user authentication and profile management. Includes user registration, login/logout, credential recovery, and the ability to view and edit personal profile details. |
| M02: Projects and Tasks | Web resources for project and task management. Includes features for creating projects, viewing project details, managing tasks within projects, and performing searches for projects. |
| M03: Administration | Web resources for administrative functionalities. Includes admin login/logout, admin dashboard, and tools for managing system-level features. |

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

> Link to the `a7_openapi.yaml` file in the group's repository.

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
  - name: 'M01: Authentication and User Management'
  - name: 'M02: Projects and Tasks'
  - name: 'M03: Administration'

paths:
  /login:
    get:
      operationId: 'R101'
      summary: 'R101: Login form'
      description: 'Displays the login form for users.'
      tags:
        - 'M01: Authentication and User Management'
      responses:
        '200':
          description: 'Login form displayed'
    post:
      operationId: 'R102'
      summary: 'R102: Authenticate user'
      description: 'Authenticates the user and starts a session.'
      tags:
        - 'M01: Authentication and User Management'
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
          description: 'User authenticated'
        '401':
          description: 'The provided credentials do not match our records'

  /logout:
    get:
      operationId: 'R103'
      summary: 'R103: Logout user'
      description: 'Ends the user session.'
      tags:
        - 'M01: Authentication and User Management'
      responses:
        '200':
          description: 'User logged out'
    post:
      operationId: 'R104'
      summary: 'R104: Logout user'
      description: 'Ends the user session.'
      tags:
        - 'M01: Authentication and User Management'
      responses:
        '200':
          description: 'User logged out'

  /register:
    get:
      operationId: 'R105'
      summary: 'R105: Show registration form'
      description: 'Displays the registration form for new users.'
      tags:
        - 'M01: Authentication and User Management'
      responses:
        '200':
          description: 'Registration form displayed'
    post:
      operationId: 'R106'
      summary: 'R106: Register user'
      description: 'Registers a new user.'
      tags:
        - 'M01: Authentication and User Management'
      requestBody:
        required: true
        content:
          application/x-www-form-urlencoded:
            schema:
              type: object
              properties:
                name:
                  type: string
                email:
                  type: string
                password:
                  type: string
      responses:
        '201':
          description: 'User registered'
        '400':
          description: 'Invalid input'

  /profile:
    get:
      operationId: 'R107'
      summary: 'R107: Show profile'
      description: 'Displays user profile information.'
      tags:
        - 'M01: Authentication and User Management'
      responses:
        '200':
          description: 'Profile displayed'

  /profile/update:
    put:
      operationId: 'R108'
      summary: 'R108: Update profile'
      description: 'Updates user profile details.'
      tags:
        - 'M01: Authentication and User Management'
      requestBody:
        required: true
        content:
          application/x-www-form-urlencoded:
            schema:
              type: object
              properties:
                name:
                  type: string
                email:
                  type: string
      responses:
        '200':
          description: 'Profile updated'

  /profile/remove-image:
    delete:
      operationId: 'R109'
      summary: 'R109: Remove profile image'
      description: 'Deletes the user profile image.'
      tags:
        - 'M01: Authentication and User Management'
      responses:
        '204':
          description: 'Profile image removed'
  
  /home:
    get:
      operationId: 'R110'
      summary: 'R110: Show user details'
      description: 'Displays the user details (username and email).'
      tags:
        - 'M01: Authentication and User Management'
      responses:
        '200':
          description: 'User details displayed'

  /admin/dashboard:
    get:
      operationId: 'R301'
      summary: 'R301: Admin dashboard'
      description: 'Displays the admin dashboard.'
      tags:
        - 'M03: Administration'
      responses:
        '200':
          description: 'Admin dashboard displayed'

  /supersecretlogin:
    get:
      operationId: 'R302'
      summary: 'R302: Admin login form'
      description: 'Displays the admin login form.'
      tags:
        - 'M03: Administration'
      responses:
        '200':
          description: 'Admin login form displayed'
    post:
      operationId: 'R303'
      summary: 'R303: Admin login'
      description: 'Authenticates the admin user.'
      tags:
        - 'M03: Administration'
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

  /admin/logout:
    post:
      operationId: 'R304'
      summary: 'R304: Admin logout'
      description: 'Ends the admin user session.'
      tags:
        - 'M03: Administration'
      responses:
        '200':
          description: 'Admin logged out'

  /projects:
    post:
      operationId: 'R201'
      summary: 'R201: Create new project'
      description: 'Stores a new project in the system.'
      tags:
        - 'M02: Projects and Tasks'
      requestBody:
        required: true
        content:
          application/x-www-form-urlencoded:
            schema:
              type: object
              properties:
                title:
                  type: string
                description:
                  type: string
      responses:
        '201':
          description: 'Project created'

  /projects/{project}:
    get:
      operationId: 'R202'
      summary: 'R202: View project'
      description: 'Displays details of a specific project.'
      tags:
        - 'M02: Projects and Tasks'
      parameters:
        - in: path
          name: project
          required: true
          schema:
            type: integer
      responses:
        '200':
          description: 'Project details displayed'
    delete:
      operationId: 'R203'
      summary: 'R203: Delete project'
      description: 'Deletes a specific project.'
      tags:
        - 'M02: Projects and Tasks'
      parameters:
        - in: path
          name: project
          required: true
          schema:
            type: integer
      responses:
        '204':
          description: 'Project deleted'

  /projects/create:
    get:
      operationId: 'R204'
      summary: 'R204: Create project form'
      description: 'Displays the form to create a new project.'
      tags:
        - 'M02: Projects and Tasks'
      responses:
        '200':
          description: 'Project creation form displayed'

  /projects/{project}/tasks:
    get:
      operationId: 'R205'
      summary: 'R205: View tasks'
      description: 'Displays tasks under a project.'
      tags:
        - 'M02: Projects and Tasks'
      parameters:
        - in: path
          name: project
          required: true
          schema:
            type: integer
      responses:
        '200':
          description: 'Tasks displayed'
    post:
      operationId: 'R206'
      summary: 'R206: Create task'
      description: 'Adds a new task to the project.'
      tags:
        - 'M02: Projects and Tasks'
      parameters:
        - in: path
          name: project
          required: true
          schema:
            type: integer
      requestBody:
        required: true
        content:
          application/x-www-form-urlencoded:
            schema:
              type: object
              properties:
                title:
                  type: string
                description:
                  type: string
      responses:
        '201':
          description: 'Task created'

  /projects/{project}/tasks/create:
    get:
      operationId: 'R207'
      summary: 'R207: Create task form'
      description: 'Displays the form to create a new task under a project.'
      tags:
        - 'M02: Projects and Tasks'
      parameters:
        - in: path
          name: project
          required: true
          schema:
            type: integer
      responses:
        '200':
          description: 'Task creation form displayed'

  /my-projects:
    get:
      operationId: 'R208'
      summary: 'R208: My projects'
      description: 'Displays the projects owned by the authenticated user.'
      tags:
        - 'M02: Projects and Tasks'
      responses:
        '200':
          description: 'User projects displayed'

  /search-projects:
    get:
      operationId: 'R209'
      summary: 'R209: Search projects'
      description: 'Search for projects based on criteria.'
      tags:
        - 'M02: Projects and Tasks'
      responses:
        '200':
          description: 'Search results displayed'

  /tasks/{task}:
    put:
      operationId: 'R210'
      summary: 'R210: Update task'
      description: 'Updates details of a task.'
      tags:
        - 'M02: Projects and Tasks'
      parameters:
        - in: path
          name: task
          required: true
          schema:
            type: integer
      requestBody:
        required: true
        content:
          application/x-www-form-urlencoded:
            schema:
              type: object
              properties:
                title:
                  type: string
                description:
                  type: string
      responses:
        '200':
          description: 'Task updated'
    delete:
      operationId: 'R211'
      summary: 'R211: Delete task'
      description: 'Deletes a task from the project.'
      tags:
        - 'M02: Projects and Tasks'
      parameters:
        - in: path
          name: task
          required: true
          schema:
            type: integer
      responses:
        '204':
          description: 'Task deleted'

  /tasks/{task}/edit:
    get:
      operationId: 'R212'
      summary: 'R212: Edit task form'
      description: 'Displays the form to edit a task.'
      tags:
        - 'M02: Projects and Tasks'
      parameters:
        - in: path
          name: task
          required: true
          schema:
            type: integer
      responses:
        '200':
          description: 'Task edit form displayed'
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


> Module M01: Authentication and Individual Profile

| Web Resource Reference | URL |
|------------------------|-----|
|R101: Login Form |GET /login |
|R102: Authenticate user |POST /login|
|R103: Logout user| GET /logout|
|R104: Logout user| POST /logout|
|R105: Register Form |GET /register |
|R106: Register Action |POST /register|
|R107: View Profile |GET /users/{id} |
|R108: Update Profile |PUT/profile/update|
|R109: remove profile image|DELETE/ Profile/remove-image|
|R110: Show user details|GET/home|




> Module M02: Projects and Tasks

| Web Resource Reference | URL |
|------------------------|-----|
|R201:create new project|POST/projects|
|R202:view project|GET/projects/{project}|
|R203:delete project|DELETE/projects/{project}|
|R204:create project form|GET/projects/create|
|R205:view tasks|GET/projects/{project}/tasks|
|R206:create task|POST/projects/{project}/tasks|
|R207:create task form|GET/projects/{project}/tasks/create|
|R208:my projects|GET/my-projects|
|R209:search projects|GETsearch-projects|
|R210:update task|PUT/tasks/{task}|
|R211:delete task|DELETE/tasks/{task}|
|R212:edit task form|GET/tasks/{task}/edit|





>Module M03: User Administration and Static pages

| Web Resource Reference | URL |
|------------------------|-----|
|R301:admin dashboard|GET/admin/dashboard|
|R302:admin login form|GET/supersecretlogin|
|R303:admin login|POST/supersecretlogin|
|R304:admin logout|POST/adimn/logout|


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