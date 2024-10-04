# ER: Requirements Specification Component

> Project vision.

## A1: ManageMe

ManageMe is an online platform that's being developed by a small group of students at FEUP as a product targeted at groups or individuals that seek to manage their projects in a simple and intuitive way.
 
The main goal of the project is the development of a web-based information system for project management. This would be a tool that can be used by an individual seeking to manage a personal project, a group of friends preparing a trip, or an organized team working on a business project.  Each project can be private, or publicly visible.

The app allows users to interact with projects in a dynamic way, allowing them to create tasks, organize their priorities, set due dates and other important details. This effectively lets the user understand the scope of their project and work within it. Additionally, to help with projects involving multiple people, there will also be the option to create a discussion forum for them to further enhance communication between the members

Anyone on the platform can look at public projects without needing an account, in an open source sense, however, only users with an account can actually interact with projects to which they were invited to. An user who creates a project is considered the project's Owner, they have every possible ability to manage every facet of it, and will be the only user in the project to have the ability to delete it, or to transfer ownership to another user. This same user can then grant special privileges to other users who are part of the project.

Without any of these special privileges, an user in a project that isn't theirs virtually cannot manage it, using it only as a medium to obtain information. They can still use the discussion forum however, if one's available.

Lastly, there will also be a separate administrator role on the platform. The admin accounts will be used uni and exclusively for managing and moderating the platform itself and the content in it, making them independent from the actual user accounts.

The interface of the application will have an adaptive and customizable design, ensuring a smooth experience on every device. There will also be a focus on easy navigation, so users can find their projects easily and find other projects that match their interests. 

References:.
Trello
Github Projects

---


## A2: Actors and User stories

This artifact contains the specification of the actors and their user stories, serving as agile documentation of the project’s requirements.


### 1. Actors

> Diagram identifying actors and their relationships.
<p> 
<img align="center" src="uploads/ce06f980767a13ed84c890dd4fa35d68/image.webp" />
</p>

| Identifier      | Description                                                                      | 
| --------------- | -------------------------------------------------------------------------------- |
| User            | Generic user that can view any public project                                    |
| Visitor         | Unauthenticated user that can register itself (sign-up) or login in the system |
| Reader          | Authenticated user that can view any public project and private projects that it's part of. It can create projects as well as edit and delete its own account                   |
| Project Member  | Authenticated user that is part of a project. Can be given tasks, that can be commented and set as submitted. Can also browse and send messages in the project's forum                  |
| Project Manager | Project member that has been given special privelages to edit invite members, manage and complete tasks and even edit the project's details|
| Project Owner   | Authenticated user that is also the owner of a project. Can manage the permissions of any member, remove and invite them and even delete the project                  |
| Administrator   | Authenticated user that is responsible for the management of users and for some specific supervisory and moderation functions             |
| OAuth API       | External OAuth API that can be used to register or authenticate into the system                   |



### 2. User Stories

> User stories organized by actor.  
> For each actor, a table containing a line for each user story, and for each user story: an identifier, a name, a priority, and a description (following the recommended pattern).

#### 2.1. Actor 1
| header | header | header | header |
| ------ | ------ | ------ | ------ |
|        |        |        |        |
|        |        |        |        |

#### 2.2. Actor 2

#### 2.N. Actor n


### 3. Supplementary Requirements

> Section including business rules, technical requirements, and restrictions.  
> For each subsection, a table containing identifiers, names, and descriptions for each requirement.

#### 3.1. Business rules

#### 3.2. Technical requirements

#### 3.3. Restrictions


---


## A3: Information Architecture

> Brief presentation of the artifact goals.


### 1. Sitemap

> Sitemap presenting the overall structure of the web application.  
> Each page must be identified in the sitemap.  
> Multiple instances of the same page (e.g. student profile in SIGARRA) are presented as page stacks.


### 2. Wireframes

> Wireframes for, at least, two main pages of the web application.
> Do not include trivial use cases (e.g. about page, contacts).


#### UIxx: Page Name

#### UIxx: Page Name


---


## Revision history

Changes made to the first submission:
1. Item 1
1. ...

***
GROUPYYgg, DD/MM/20YY

* Group member 1 name, email (Editor)
* Group member 2 name, email
* ...