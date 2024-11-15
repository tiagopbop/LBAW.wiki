# EAP: Architecture Specification and Prototype

> Project vision.

## A7: Web Resources Specification

> This document outlines the architecture of the web application to be developed, detailing the resource catalog, the attributes of each resource, and the structure of JSON responses. It follows the OpenAPI specification and is written in YAML format.

### 1. Overview

> This section provides an overview of the entire web application to be implemented, identifying and briefly describing the modules. The web resources included in the vertical prototype are specified in detail within the individual documentation for each module in the OpenAPI specification.

|||
|-|-|
|M01: Authentication and Individual Profile | hehe |
|M02: Projects | Web resources associated with the project catalog. search, review, favourite projects(edit etc) |
|M03: Posts and replies | hehe |
|M04: Favourited projects| hehe |
|M05: User Administration and Static pages | hehe |

### 2. Permissions

> This section defines the permissions used by each module, necessary to access its data and features.

||||
|-|-|-|
|**PUB** | Public | User without privileges|
|**USR** | Authenticated_User | Authenticated User|
|**MBR**| Project_member | Authenticated User that is a member of a project|
|**MAN**|Project_manager| Authenticated User that is a manager of a project|
|**OWN** | Project_Owner |Authenticated User that is the owner of a project|
|**ADM** | Admin | System admin|


### 3. OpenAPI Specification

> OpenAPI specification in YAML format to describe the vertical prototype's web resources.

> Link to the `a7_openapi.yaml` file in the group's repository.

```yaml
openapi: 3.0.0

...
```

---

## A8: Vertical prototype

> Brief presentation of the artifact goals.

### 1. Implemented Features

#### 1.1. Implemented User Stories

> Identify the user stories that were implemented in the prototype.

| User Story reference | Name | Priority | Responsible | Description |
|----------------------|------|----------|-------------|-------------|
| US01 | Name of the user story | Priority of the user story | Main responsible by the implementation | Description of the user story |

...

#### 1.2. Implemented Web Resources

> Identify the web resources that were implemented in the prototype.

> Module M01: Module Name

| Web Resource Reference | URL |
|------------------------|-----|
| R01: Web resource name | URL to access the web resource |

...

> Module M02: Module Name

...

### 2. Prototype

> Command to start the Docker image from the group's Container Registry. User credentials necessary to test all features. Link to the source code in the group's Git repository.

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