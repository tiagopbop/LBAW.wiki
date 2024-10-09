# ER: Requirements Specification Component

> Project vision

ManageMe aims to provide a simple, intuitive platform that empowers individuals and teams to effectively manage projects, organize tasks, and collaborate seamlessly across devices.

## A1: ManageMe

ManageMe is an online platform that's being developed by a small group of students at FEUP as a product targeted at groups or individuals that seek to manage their projects in a simple and intuitive way.

The main goal of the project is the development of a web-based information system for project management. This idea was motivated by the fact that existing tools are always incomplete and lacking either clarity or organization. This would be a tool that can be used by an individual seeking to manage a personal project, a group of friends preparing a trip, or an organized team working on a business project. Each project can be private, or publicly visible.

The app allows users to interact with projects in a dynamic way, allowing them to create tasks, organize their priorities, set due dates and other important details. This effectively lets the user understand the scope of their project and work within it. Additionally, to help with projects involving multiple people, there will also be the option to create a discussion forum for them to further enhance communication between the members

Anyone on the platform can look at public projects and keep up their progress without needing an account, however, only users with an account can directly follow a project or be part of it. Users can register and login with their information or by using their Google account. A user who creates a project is considered the project's Owner, they have every possible ability to manage every facet of it, and will be the only user in the project to have the ability to delete it, or to transfer ownership to another user. This same user can then grant special privileges to the project's Members, making them Project Managers, that can invite people and assign tasks. Without any of these special privileges, a user in a project that isn't theirs virtually cannot manage it, using it only as a medium to obtain information and complete tasks assigned to them. They can also use the discussion forum however, if one's available.

Lastly, there will also be a separate administrator role on the platform. The admin accounts will be used uni and exclusively for managing and moderating the platform itself and the content in it, making them independent from the actual user accounts.

The interface of the application will have an adaptive and customizable design, ensuring a smooth experience on every device. There will also be a focus on easy search and navigation, so users can find their projects easily and find other projects that match their interests.

References: Trello, Libreboard and Github Projects

---

## A2: Actors and User stories

This artifact contains the specification of the actors and their user stories, serving as agile documentation of the project’s requirements.

### 1. Actors

> Diagram identifying actors and their relationships.

![https://cdn.discordapp.com/attachments/1291842392726704190/1293625921521188906/image.png?ex=67080e86&is=6706bd06&hm=7bf991c1b2a58928f76876dcbec2a0d9c9515c0d36240de1215a74888c1d9727&](https://cdn.discordapp.com/attachments/1291842392726704190/1293625921521188906/image.png?ex=67080e86&is=6706bd06&hm=7bf991c1b2a58928f76876dcbec2a0d9c9515c0d36240de1215a74888c1d9727&)

> ManageMe actors.

| Identifier | Description |
|------------|-------------|
| User | Generic user that can view any public project |
| Visitor | Unauthenticated user that can register itself (sign-up) or login in the system |
| Reader | Authenticated user that can view any public project and private projects that it's part of. It can create projects as well as edit and delete its own account |
| Project Member | Authenticated user that is part of a project. Can be given tasks, that can be commented and set as submitted. Can also browse and send messages in the project's forum |
| Project Manager | Project member that has been given special privelages to edit invite members, manage and complete tasks and even edit the project's details |
| Project Owner | Authenticated user that is also the owner of a project. Can manage the permissions of any member, remove and invite them and even delete the project |
| Administrator | Authenticated user that is exclusively responsible for the management of users and for some specific supervisory and moderation functions |
| OAuth API | External OAuth API that can be used to register or authenticate into the system |

### 2. User Stories

> User stories organized by actor.\
> For each actor, a table containing a line for each user story, and for each user story: an identifier, a name, a priority, and a description (following the recommended pattern).

#### 2.1. User

| Identifier | Name | Priority | Description | Assigned |
|------------|------|----------|-------------|----------|
| US001 | Exact Match search | High | As a User, I want to have access to an exact match search option so that I can search for specific things that I’m looking for. | Rafael |
| US002 | Full-Text search | High | As a User, I want to have access to a full-text search option so that I can search for things related to what I’m looking for. | Rafael |
| US003 | Search over Multiple Attributes | Medium | As a User, I want to search over multiple attributes so that I can select all of the project categories that might interest me. | Rafael |
| US004 | Search Filters | Medium | As a User, I want to have search filters so that I can narrow down the results that appear to fit my desires. | Rafael |
| US005 | See Home | Medium | As a User, I want to access the home page so that I can have an organized and easy way to access anything. | Tiago Rocha |
| US006 | See about | Medium | As a User, I want to access the about page, so that I can see a description of both the website and its creators. | Tiago Rocha |
| US007 | Consult Contacts | Medium | As a User, I want to access contacts, so that I can come in touch with the platform creators. | Tiago Rocha |
| US008 | Consult FAQ | Medium | As a User, I want to access the FAQ, so that I can get quick answers to common questions. | Tiago Rocha |
| US009 | Placeholders in Form Inputs | Medium | As a User, I want placeholders in text boxes that require my input, so that I get an idea of the format of what I want to input. | Rafael |
| US010 | Contextual Error Messages | Medium | As a User, I want to receive error messages that fit the context of the error, so that I know what I did wrong on a procedure. | Diogo |
| US011 | Contextual Help | Medium | As a user, I want features on the site’s UI that give me contextual help, so that I can more easily figure out how to make the most of the site’s features without needing to look into other sites for help. | Diogo |
| US012 | Ordering of results | Low | As a User, I want to be able to choose to order the results from my search, so that I can obtain what I was searching for quicker. | Tiago Rocha |

#### 2.2. Visitor

| Identifier | Name | Priority | Description | Assigned |
|------------|------|----------|-------------|----------|
| US101 | Registration | High | As a Visitor, I want to register myself into the system, so that I can authenticate myself. | Tiago Pinheiro |
| US102 | Login | High | As a Visitor, I want to authenticate into the system, so that I can create and join projects. | Tiago Pinheiro |
| US103 | Recover Password | Medium | As a Visitor, I want to be able to recover my password, or change it via email, so that I can sign-in, in case I forget it. | Tiago Pinheiro |
| US104 | OAuth API Registration | Low | As a Visitor, I want to register a new account linked to my Google account, so that I do not need to create a whole new account to use the platform. | Tiago Pinheiro |
| US105 | OAuth API Login | Low | As a Visitor, I want to sign-in through my Google account, so that I can authenticate myself into the system. | Tiago Pinheiro |

#### 2.3. Reader

| Identifier | Name | Priority | Description | Assigned |
|------------|------|----------|-------------|----------|
| US201 | Logout | High | As a Reader, I want to be able to logout of my currently authenticated account, so that I can login with a different one or to simply protect my account further. | Diogo |
| US202 | Create a project | High | As a Reader, I want to be able to create a new project, so that I can start working on it and perhaps invite people to the workspace. | Diogo |
| US203 | View my profile | High | As a Reader, I want to be able to visualize my own profile, so that I can check if it’s presentable and how I want it to be. | Diogo |
| US204 | Check my projects | High | As a Reader, I want to be able to check the projects I own or am a part of, so that I can organize myself and keep up with the projects I have ahead of myself. | Diogo |
| US205 | Edit my profile | High | As a Reader, I want to be able to edit my profile, so that I can change it in case I don’t like how it currently is. | Rafael |
| US206 | Accept email invitation | Medium | As a Reader, I want to be able to accept invitations through my email, so that I can join different projects easily. | Tiago Pinheiro |
| US207 | Delete account | Medium | As a Reader, I want to be able to delete my account permanently, so that I can create another one or simply erase my data from the site. | Tiago Pinheiro |
| US208 | Mark projects as favorites | Medium | As a Reader, I want to be able to mark some projects as my favorite ones, so that I can separate which ones I like more or that I am currently working on. | Tiago Rocha |
| US209 | Profile picture support | Medium | As a Reader, I want to be able to submit a personal profile picture, so that I can present myself exactly as I want. | Tiago Rocha |
| US210 | View personal notifications | Medium | As a Reader, I want to be able to check my notifications, so that I can keep up with what's happening with my account and/or any projects I own or am a part of. | Diogo |
| US211 | Following | Medium | As a Reader, I want to be able to follow other Readers, so that I can check their profiles and projects more easly. | Diogo |
| US212 | Follower | Medium | As a Reader, I want to be able to check who is following me, so that I know who's interested in my projects. | Diogo |
| US213 | Unfollow | Medium | As a Reader, I want to be able to unfollow Readers I currently follow, so that I can remove people whose projects no longer interest me. | Diogo |
| US214 | Manage project invitations | Low | As a Reader, I want to be able to manage my received project invitations, so that I decide which ones to accept and which to decline. | Rafael |
| US215 | Appeal for unblock | Low | As a Reader, I want to be able to send an appeal to an administrator about a block I received, so that I can have the chance to be unblocked, after having learnt from my mistakes. | Diogo |
| US216 | Block other Readers | Low | As a Reader, I Want to be able to block other Readers, so that they can't follow me | Diogo |

### 2.4. Project Member

| Identifier | Name | Priority | Description | Assigned |
|------------|------|----------|-------------|----------|
| US301 | View tasks’ details | High | As a Project Member, I want to be able to check on active tasks’ details, so that I can know what to expect and what to do for the project. | Rafael |
| US302 | Submit assigned task as complete | High | As a Project Member, I want to be able to submit a task I was assigned, so that a member of the project managers team or the owner can review my work and set the task officially as complete. | Rafael |
| US303 | Search and browse tasks | High | As a Project Member, I want to be able to browse and search the active tasks, so that I can know what’s going on with the project outside of the tasks assigned to me. | Rafael |
| US304 | Leave project | Medium | As a Project Member, I want to be able to leave the project, so that I can stop working on it and organize which projects I want to belong to. | Tiago Pinheiro |
| US305 | View project team | Medium | As a Project Member, I want to be able to check the current members of the project, so that I can know who I will be working with. | Tiago Pinheiro |
| US306 | View project team’s members profiles | Medium | As a Project Member, I want to be able to check the current project members’ profile, so that I can further know who I am working with. | Tiago Pinheiro |
| US307 | Notification - Assigned to task | Medium | As a Project Member, I want to be able to receive a notification when being assigned to a new or active task, so that I can start working on it as soon as I can. | Tiago Rocha |
| US308 | Notification - Change in project manager’s team | Medium | As a Project Member, I want to be able to receive a notification when the current team of managers either receives a new member or loses one, so that I can keep up with who’s on it. | Tiago Rocha |
| US309 | Notification - Completed task | Medium | As a Project Member, I want to be able to receive a notification when a task is officially set as complete, so that I am kept up to date with the project’s progress. | Tiago Rocha |
| US310 | Comment on tasks | Medium | As a Project Member, I want to be able to comment on active tasks, so that I can express my opinion or doubts about something related to the task. | Tiago Rocha |
| US311 | Browse the project message forum | Low | As a Project Member, I want to be able to browse the project’s message forum, so that I can read any message left by other members and sometimes help them. | Rafael |
| US312 | Post messages on the message forum | Low | As a Project Member, I want to be able to post myself a message on the project’s message forum, so that I can share my thoughts or doubts on some topic. | Rafael |
| US313 | Edit message on the message forum | Low | As a Project Member, I want to be able to edit a message I sent, so that I can rephrase or correct myself on something I found wrong. | Rafael |
| US314 | Delete message on the message forum | Low | As a Project Member, I want to be able to delete a post made by myself, so that I can keep the post area clean and avoid redundant or unnecessary posts. | Rafael |
| US315 | View project timeline | Low | As a Project Member, I want to be able to check the project’s timeline, so that I can reflect on what has been done and what could be improved or done further. | Tiago Pinheiro |
| US316 | Set task progress | Low | As a Project Member, I want to be able to set my progress within a task, so that I can better manage my time and inform others of my progress. | Diogo |

### 2.5. Project Manager

| Identifier | Name | Priority | Description | Assigned |
|------------|------|----------|-------------|----------|
| US401 | Invite/Add user to project | High | As a Project Manager, I want to be able to invite new people to the project, so that I can distribute tasks among the members and get work done. | Tiago Pinheiro |
| US402 | Complete assigned tasks | High | As a Project Manager, I want to be able to review submitted tasks by the assigned members, so that I can review their work and determine if it’s correct and set the task as complete. | Tiago Pinheiro |
| US403 | Create task | High | As a Project Manager, I want to be able to create new tasks, so that the other project managers or myself can assign them to members. | Rafael |
| US404 | Manage tasks | High | As a Project Manager, I want to be able to manage the different created tasks, so that the tasks’ information can always be organized and updated. | Rafael |
| US405 | Edit project details | Medium | As a Project Manager, I want to be able to edit the project’s details, so that I can update it in case some information is outdated or does not seem appropriate anymore. | Tiago Rocha |
| US406 | Assign tasks to members | Medium | As a Project Manager, I want to be able to assign new tasks to members, so that the team can get to work on new steps of the project in an organized and efficient way. | Rafael |
| US407 | Notification - Accepted invite to project | Medium | As a Project Manager, I want to be able to receive a notification when a previously invited person accepts the invite and joins the team, so that I can greet them and talk to them about the project and future work. | Tiago Rocha |
| US408 | Delete projects' forum messages | Medium | As a Project Manager, I want to be able to delete messages from the projects' forum, so that I can eliminate any messages that are offensive, hurtful or disrupting to the rest of the members. | Tiago Rocha |
| US409 | Task deadline | Low | As a Project Manager, I want to be able to set deadlines to tasks, so that the Project Members finish them within time. | Tiago Pinheiro |
| US410 | Invite to project by Email | Low | As a Project Manager, I want to be able to invite new people to the project by email, so that I have an extra means of communication and further reachability to potential new members. | Tiago Rocha |

### 2.6. Project Owner

| Identifier | Name | Priority | Description | Assigned |
|------------|------|----------|-------------|----------|
| US501 | Delete an owned project | High | As a Project Owner, I want to be able to delete one of my projects, so that I can organize myself and dispose of abandoned/failed projects. | Tiago Pinheiro |
| US502 | Assign new manager | Medium | As a Project Owner, I want to be able to assign a new project manager out of the project members available, so that I can create a bigger team of managers to help me give away tasks easier. | Diogo |
| US503 | Remove members from the project | Medium | As a Project Owner, I want to be able to remove a member from the project, so that I can remove idle people or people that do not work well with me or the team as a whole. | Diogo |
| US504 | Archiving projects | Medium | As a Project Owner, I want to be able to archive the project, so that I can deny it further editing once it’s finished. | Diogo |
| US505 | Manage members’ permissions | Low | As a Project Owner, I want to be able to manage my project’s members’ permissions, so that I can organize the workplace according to each necessary task. | Diogo |

### 2.7. Administrator

| Identifier | Name | Priority | Description | Assigned |
|------------|------|----------|-------------|----------|
| US601 | Add Administrators | High | As an Administrator, I want to be able to upgrade another account to administrator level, so that I can split the work of managing the site with others that I trust. | Tiago Pinheiro |
| US602 | Administrator accounts | High | As an Administrator, I want to be able to have an account distinguished from Visitors and Readers, so that I can make myself known as an administrator and ease my administration of the site. | Tiago Pinheiro |
| US603 | Administer User accounts | High | As an Administrator, I want to be able to have full control over user accounts, so that I can check them and control potential offensive or disrupting accounts. | Tiago Pinheiro |
| US604 | Delete user account | Medium | As an Administrator, I want to be able to delete user accounts, so that I can eliminate accounts that are offensive, hurtful or disrupting to the rest of the users, on an extreme and last resort. | Tiago Pinheiro |
| US605 | Suspend and unsuspend user accounts | Medium | As an Administrator, I want to be able to suspend or unsuspend user accounts, so that I can control disruptive accounts without necessarily eliminating them and bring back those I see fit for being allowed back onto the site. | Tiago Rocha |
| US606 | Browse projects | Medium | As an Administrator, I want to be able to browse different created projects, so that I can check for any fraudulent or immoral projects. | Diogo |
| US607 | View project details | Medium | As an Administrator, I want to be able to check a specific project’s details, so that I can check if any suspicion I had of fraudulent or immoral activities is correct, as well as for other technical reasons. | Diogo |
| US608 | Suspend and unsuspend projects | Medium | As an Administrator I want to be able to suspend or unsuspend projects, so that I can control disruptive projects without necessarily eliminating them and bring back those I see fit for being allowed back onto the site. | Tiago Rocha |
| US609 | Delete project | Medium | As an Administrator, I want to be able to delete projects, so that I can eliminate projects that are offensive, hurtful or disrupting to the rest of the users, on an extreme and last resort. | Tiago Rocha |
| US610 | Delete projects' forum messages | Low | As an Administrator, I want to be able to delete messages from the projects' forum, so that I can eliminate any messages that are offensive, hurtful or disrupting to the rest of the users. | Rafael |

### 3. Supplementary Requirements

> Section including business rules, technical requirements, and restrictions.\
> For each subsection, a table containing identifiers, names, and descriptions for each requirement.

#### 3.1. Business rules

| Identifier | Name | Description |
|------------|------|-------------|
| BR01 | Administration | Admin accounts cannot create or edit projects |
| BR02 | Visitors | Visitors can only search for and view public projects |
| BR03 | Deletion | Upon account deletion, shared user data is kept but is made anonymous |
| BR04 | Dates | Besides the optional ending time for a task, every task must have a date related to when it was opened. The ending date must be after the starting date |
| BR05 | Comments | Any user in the project can comment wherever it’s possible to leave a comment including for their own posts (e.g.: their own user stories) |

#### 3.2. Technical requirements

| Identifier | Name | Description |
|------------|------|-------------|
| TR01 | Availability | The system must always be available |
| TR02 | Accessibility | The system must ensure that everyone can access the pages |
| **TR03** | **Usability** | **The system should be simple enough so consumers from most ages can have a great experience. <br><br>As ManageMe is designed to take the spot of “The default project managing app”, from its faulty competitors, it is critical that it can be used by users from most ages, with or without any degree of experience.** |
| TR04 | Performance | The system must have a short response time to help users maximize their productivity |
| **TR05** | **Portability** | **The server-side system must work on all platforms.<br><br>ManageMe is mostly used for groups. As such it should work on all platforms independently.** |
| TR06 | Robustness | The system must be prepared to handle and continue operating when runtime errors occur |
| TR07 | Scalability | The system must be prepared to deal with the growth in the number of users and their actions |
| TR08 | Security | The system shall protect information from unauthorized access through the use of an authentication and verification system |
| TR09 | Ethics | The system must respect the ethical principles in software development |
| **TR10** | **Web Based** | **The system should be implemented as a web application with dynamic pages.<br><br>Manage me must be web based so that anyone, anywhere can access information, rapidly without the need of installing apps or software.** |

#### 3.3. Restrictions

| Identifier | Name | Description |
|------------|------|-------------|
| C01 | Deadline | The system must be ready before the end of the semester |

---

## A3: Information Architecture

> This artifact presents a brief overview of the information architecture of the system to be developed, enabling a preview of the user interface to be developed.

### 1. Sitemap

> Sitemap presenting the overall structure of the web application.

![image.png](uploads/956603491a2904be956b02a463c4385b/image.png)

### 2. Wireframes

> Wireframes for two of the main pages of the web application.

#### UI01: My Projects

![https://cdn.discordapp.com/attachments/1291842392726704190/1293620478761631764/image.png?ex=67080974&is=6706b7f4&hm=95212b6eb18947270c2b18efd2879c95e1596c0d283b12f63c5d9975c3f0697c&](https://cdn.discordapp.com/attachments/1291842392726704190/1293620478761631764/image.png?ex=67080974&is=6706b7f4&hm=95212b6eb18947270c2b18efd2879c95e1596c0d283b12f63c5d9975c3f0697c&)

#### UI02: User Profile

![https://cdn.discordapp.com/attachments/1291842392726704190/1293620479084724234/image.png?ex=67080974&is=6706b7f4&hm=dc07a72ae5185584d570719f91fae77a53105a71c514ee273a958ac94af1fda0&](https://cdn.discordapp.com/attachments/1291842392726704190/1293620479084724234/image.png?ex=67080974&is=6706b7f4&hm=dc07a72ae5185584d570719f91fae77a53105a71c514ee273a958ac94af1fda0&)

---

## Revision history

Changes made to the first submission:

1. Item 1
2. ...

---

## Team

GROUP24146, 26/09/2024

* Diogo Paulo Gomes Dias Leite Neves, up202108460@fe.up.pt
* Rafael Costa Pires, up202208602@fe.up.pt
* Tiago de Pinho Bastos de Oliveira Pinheiro, up202207890@fe.up.pt (Editor)
* Tiago Grilo Ribeiro Rocha, up202206232@fe.up.pt