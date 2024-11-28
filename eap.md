# EAP: Architecture Specification and Prototype

ManageMe aims to provide a simple, intuitive platform that empowers individuals and teams to effectively manage projects, organize tasks, and collaborate seamlessly across devices.

## A7: Web Resources Specification

> This document outlines the architecture of the web application to be developed, detailing the resource catalog, the attributes of each resource, and the structure of JSON responses. It follows the OpenAPI specification and is written in YAML format.

### 1. Overview

> This section provides an overview of the entire web application to be implemented, identifying and briefly describing the modules. The web resources included in the vertical prototype are specified in detail within the individual documentation for each module in the OpenAPI specification.

|  |  |
|--|--|
| M01: Authentication and Individual Profile | Web resources associated with user authentication and profile management. Includes the following system features: user registration, login/logout, credential recovery, and the ability to view and edit personal profile information. |
| M02: Projects and Tasks | Web resources dedicated to managing the project catalog. This includes features for creating, searching, and filtering projects, as well as viewing detailed project information. Users can edit project details, review projects, and add projects to their list of favorites. |
| M03: Posts and replies | Web resources related to discussions within projects. Includes features for creating posts, replying to posts, editing replies, and managing forum-like interactions among project members. |
| M04: User Administration and Static pages | Web resources associated with user management and static content. Includes features to search and suspend user accounts and projects and access static pages such as dashboard, about, contact, and FAQ. |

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

...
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
| US10 | Submit assigned task as complete | High | As a Project Member, I want to be able to submit a task I was assigned, so that a member of the project managers team or the owner can review my work and set the task officially as complete. | Rafael |implemented|
| US11 | Search and browse tasks | High | As a Project Member, I want to be able to browse and search the active tasks, so that I can know what’s going on with the project outside of the tasks assigned to me. | Rafael |implemented|
| US12 | Invite/Add user to project | High | As a Project Manager, I want to be able to invite new people to the project, so that I can distribute tasks among the members and get work done. | Tiago Pinheiro |implemented|
| US13 | Complete assigned tasks | High | As a Project Manager, I want to be able to review submitted tasks by the assigned members, so that I can review their work and determine if it’s correct and set the task as complete. | Tiago Pinheiro |implemented|
| US14 | Create task | High | As a Project Manager, I want to be able to create new tasks, so that the other project managers or myself can assign them to members. | Rafael |implemented|
| US15 | Manage tasks | High | As a Project Manager, I want to be able to manage the different created tasks, so that the tasks’ information can always be organized and updated. | Rafael |implemented|
| US16 | Delete an owned project | High | As a Project Owner, I want to be able to delete one of my projects, so that I can organize myself and dispose of abandoned/failed projects. | Tiago Pinheiro |implemented|
| US17 | Administrator accounts | High | As an Administrator, I want to be able to have an account distinguished from Visitors and authenticated users, so that I can make myself known as an administrator and ease my administration of the site. | Tiago Pinheiro |implemented|
| US18 | Administer User accounts | High | As an Administrator, I want to be able to have full control over user accounts, so that I can check them and control potential offensive or disrupting accounts. | Tiago Pinheiro |implemented|
 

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
| US10 | Submit assigned task as complete | High | As a Project Member, I want to be able to submit a task I was assigned, so that a member of the project managers team or the owner can review my work and set the task officially as complete. | Rafael |
| US11 | Search and browse tasks | High | As a Project Member, I want to be able to browse and search the active tasks, so that I can know what’s going on with the project outside of the tasks assigned to me. | Rafael |
| US12 | Invite/Add user to project | High | As a Project Manager, I want to be able to invite new people to the project, so that I can distribute tasks among the members and get work done. | Tiago Pinheiro |
| US13 | Complete assigned tasks | High | As a Project Manager, I want to be able to review submitted tasks by the assigned members, so that I can review their work and determine if it’s correct and set the task as complete. | Tiago Pinheiro |
| US14 | Create task | High | As a Project Manager, I want to be able to create new tasks, so that the other project managers or myself can assign them to members. | Rafael |
| US15 | Manage tasks | High | As a Project Manager, I want to be able to manage the different created tasks, so that the tasks’ information can always be organized and updated. | Rafael |
| US16 | Delete an owned project | High | As a Project Owner, I want to be able to delete one of my projects, so that I can organize myself and dispose of abandoned/failed projects. | Tiago Pinheiro |
| US17 | Administrator accounts | High | As an Administrator, I want to be able to have an account distinguished from Visitors and authenticated users, so that I can make myself known as an administrator and ease my administration of the site. | Tiago Pinheiro |
| US18 | Administer User accounts | High | As an Administrator, I want to be able to have full control over user accounts, so that I can check them and control potential offensive or disrupting accounts. | Tiago Pinheiro |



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