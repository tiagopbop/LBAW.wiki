# EBD: Database Specification Component

ManageMe aims to provide a simple, intuitive platform that empowers individuals and teams to effectively manage projects, organize tasks, and collaborate seamlessly across devices.

## A4: Conceptual Data Model

The Conceptual Data Model outlines and describes the entities and relationships relevant to the database specification. It is documented through a UML class diagram.

### 1. Class diagram

![image](uploads/6c69fb8e562706daf8e12049c753923b/image.png){width="556" height="596"}

Como existem dois tipos diferentes de notificações que estão ligadas a classes diferentes foi utilizada uma generalização para representar as notificações

### 2. Additional Business Rules

> Business rules can be included in the UML diagram as UML notes or in a table in this section.

---

## A5: Relational Schema, validation and schema refinement

> This artifact presents the Relational Schema derived from the Conceptual Data Model. The Relational Schema outlines each relation schema along with its attributes, domains, primary keys, foreign keys, and integrity constraints such as UNIQUE, DEFAULT, NOT NULL, and CHECK.

### 1. Relational Schema

> The Relational Schema includes the relation schemas, attributes, domains, primary keys, foreign keys and other integrity rules: UNIQUE, DEFAULT, NOT NULL, CHECK.\
> Relation schemas are specified in the compact notation:

| Relation reference | Relation Compact Notation |
|--------------------|---------------------------|
| R01 | authenticated_user(_id(**PK**)_ , username (**UK NN**), email (**UK NN**), password(**NN**), user_creation_date (**NN DF Today**), suspended_status(**NN**), pb, pronouns, bio, country) |
| R02 | admin(_admin_id(**PK**)_ , admin_tag (**UK NN**), admin_username (**UK NN**), password(**NN**)) |
| R03 | notifications(_notification_id (**PK**)_, title (**NN**), content(**NN CH** length(content)\<500), created_at (**NN DF Today**) user_not_id-\>authenticated_user_notifications) |
| R04 | project(_project_id(**PK**)_, availability(**NN**), project_creation_date(**NN DF Today**), archived_status(**NN**)) |
| R05 | task(_task_id(**PK**)_, project_id-\>project, task_name (**NN**),status(**NN DF Status**), details (**NN CH**) length(details)\<500, priority(**NN DF Priority**), created_at(**NN DF Today**) , due_date (**CH**) (due_date\>created_at), updated_at) |
| R06 | task_comments(_comment_id(**PK**)_, id-\>authenticated_user, task_id-\>task, comment (**NN CH**) length(comment)\<500 , created_at (**NN DF Today**)) |
| R07 | project_member(_id-\>authenticated_user(**PK**)_, _project_id-\>project(**PK**)_, role (**NN DF Role** )) |
| R08 | post(_post_id(**PK**)_, project_id-\>project,id-\>authenticated_user), content (**NN CH**) length(content)\<500, post_creation (**NN DF Today**)) |
| R09 | reply(_reply_id(**PK**)_, id-\>authenticated_user,post_id-\>post, content (**NN CH**) length(content)\<500, reply_creation (**NN DF Today**)) |
| R10 | favorited(_id-\>authenticated_user(**PK**)_, _project_id-\>project(**PK**)_, check (**NN**)) |
| R11 | task_not(_task_not_id(**PK**)_, notification_id-\>notifications, task_id-\>task) |
| R12 | invite_not(_invite_not_id(**PK**)_, notification_id-\>notifications, project_id-\>project) |
| R13 | authenticated_user_notifications(_id-\>authenticated_user(**PK**)_, _notification_id-\>notifications(**PK**)_) |
| R14 | user_task(_id-\>authenticated_user(**PK**)_, _task_id-\>task(**PK**)_) |

Legend:

- UK = UNIQUE KEY
- NN = NOT NULL
- DF = DEFAULT
- CH = CHECK

### 2. Domains

> The specification of additional domains can also be made in a compact form, using the notation:

| Domain Name | Domain Specification |
|-------------|----------------------|
| Today | DATE DEFAULT CURRENT_DATE |
| Priority | ENUM ('High', 'Medium', 'Low') |
| Status | ENUM ('Ongoing', 'On-hold', 'Finished') |
| Role | ENUM ('Project member', 'Project manager', 'Project owner') |

### 3. Schema validation

> To validate the Relational Schema obtained from the Conceptual Model, all functional dependencies are identified and the normalization of all relation schemas is accomplished. Should it be necessary, in case the scheme is not in the Boyce–Codd Normal Form (BCNF), the relational schema is refined using normalization.

| **TABLE R01** | Authenticated_User |
|---------------|--------------------|
| **Keys** | { id }, { email }, {username} |
| **Functional Dependencies:** |  |
| FD0101 | id → {username,email,password, user_creation_date,suspended_status, pb, pronouns, bio, country} |
| FD0102 | email → {id,username,password, user_creation_date,suspended_status, pb, pronouns, bio, country} |
| FD0103 | username→ {id,email,password, user_creation_date,suspended_status, pb, pronouns, bio, country} |

| **TABLE R02** | Admin |
|---------------|-------|
| **Keys** | { admin_id }, { admin_tag }, { admin_username } |
| **Functional Dependencies:** |  |
| FD0101 | admin_id → {admin_tag, admin_username, password} |
| FD0102 | admin_tag → {admin_id, admin_username, password} |
| FD0103 | admin_username → {admin_id, admin_tag, password} |
| **NORMAL FORM** | BCNF |

| **TABLE R03** | Notifications |
|---------------|---------------|
| **Keys** | { notification_id } |
| **Functional Dependencies:** |  |
| FD0101 | notification_id → {title, content, id} |
| **NORMAL FORM** | BCNF |

| **TABLE R04** | Project |
|---------------|---------|
| **Keys** | { project_id } |
| **Functional Dependencies:** |  |
| FD0101 | project_id → {id, availability, project_creation_date, archived_status} |
| **NORMAL FORM** | BCNF |

| **TABLE R05** | Task |
|---------------|------|
| **Keys** | { project_id } |
| **Functional Dependencies:** |  |
| FD0101 | project_id → {task_id, task_name, status, details, due_date,priority, created_at, updated_at, progress } |
| **NORMAL FORM** | BCNF |

| **TABLE R06** | Task_Comments |
|---------------|---------------|
| **Keys** | { comment_id } |
| **Functional Dependencies:** |  |
| FD0101 | comment_id → { id, task_id, comment, created_at } |
| **NORMAL FORM** | BCNF |

| **TABLE R07** | Project_Member |
|---------------|----------------|
| **Keys** | { id, project_id } |
| **Functional Dependencies:** |  |
| FD0101 | (id, project_id) → role |
| **NORMAL FORM** | BCNF |

| **TABLE R08** | Post |
|---------------|------|
| **Keys** | { post_id } |
| **Functional Dependencies:** |  |
| FD0101 | post_id → { project_id, content, post_creation } |
| **NORMAL FORM** | BCNF |

| **TABLE R09** | Reply |
|---------------|-------|
| **Keys** | { reply_id } |
| **Functional Dependencies:** |  |
| FD0101 | reply_id → { project_id, content, reply_creation } |
| **NORMAL FORM** | BCNF |

| **TABLE R10** | Favourited |
|---------------|------------|
| **Keys** | { id }, { email } |
| **Functional Dependencies:** |  |
| FD0101 | (id, project_id) → check |
| **NORMAL FORM** | BCNF |

| **TABLE R11** | Task_Not |
|---------------|----------|
| **Keys** | { task_not_id } |
| **Functional Dependencies:** |  |
| FD0101 | task_not_id → { notification_id, task_id } |
| **NORMAL FORM** | BCNF |

| **TABLE R12** | Invite_Not |
|---------------|------------|
| **Keys** | { invite_not_id } |
| **Functional Dependencies:** |  |
| FD0101 | invite_not_id → { notification_id, project_id } |
| **NORMAL FORM** | BCNF |

| **TABLE R13** | Authenticated_UserNotifications |
|---------------|---------------------------------|
| **Keys** | { id, notification_id } |
| **Functional Dependencies:** |  |
| FD0101 | (id, notification_id) → { } |
| **NORMAL FORM** | BCNF |

Since all the relations are already in the Boyce–Codd Normal Form (BCNF), the relational schema is also in the BCNF and, therefore, it does not need to be further normalized.

---

## A6: Indexes, triggers, transactions and database population

This artifact defines the physical structure of the database, including indexes, triggers, transactions, and data population, to guarantee integrity and performance.

### 1. Database Workload

> A study of the predicted system load (database load). Estimate of tuples at each relation.

| **Relation reference** | **Relation Name** | **Order of magnitude** | **Estimated growth** |
|------------------------|-------------------|------------------------|----------------------|
| R01 | authenticated_user | 10k (tens of thousands) | 10 (tens) / day |
| R02 | admin | 100 (hundreds) | 1 / month |
| R03 | notifications | 50k | 50 / day |
| R04 | project | 1k (thousands) | 5 / day |
| R05 | task | 10k | 100 / day |
| R06 | task_comments | 100k (hundreds of thousands) | 300 / day |
| R07 | project_member | 10k | 10 / day |
| R08 | post | 10k | 30 / day |
| R09 | reply | 100k | 200 / day |
| R10 | favorited | 10k | 5 / day |
| R11 | task_not | 50k | 50 / day |
| R12 | invite_not | 1k | 5 / day |
| R13 | authenticated_user_notifications | 55k | 50 / day |
| R14 | user_task | 12k | 120 / day |

### 2. Proposed Indices

#### 2.1. Performance Indices

> Indices proposed to improve performance of the identified queries.

---

| **Index** | IDX01 |
|-----------|-------|
| **Relation** | task |
| **Attribute** | project_id |
| **Type** | B-tree |
| **Cardinality** | Medium |
| **Clustering** | Yes |
| **Justification** | The task table will contain a large ammount of entries, with frequent filtering by project_id to retrieve tasks specific to a project. A clustered B-tree index on project_id improves performance for these queries as tasks within the same project are often accessed together. Update frequency is non existant and cardinality is medium so clustering is a good option. |

**SQL code**

```sql
CREATE INDEX idx_task_project ON task USING btree (project_id); 
CLUSTER task USING idx_task_project;
```

---

| **Index** | IDX02 |
|-----------|-------|
| **Relation** | authenticated_user |
| **Attribute** | email |
| **Type** | Hash |
| **Cardinality** | High |
| **Clustering** | No |
| **Justification** | The email attribute in authenticated_user is unique and frequently used for looking up users, such as during login. A hash index is well-suited for exact match queries, providing quick access to user records based on email. |

**SQL code**

```sql
CREATE INDEX idx_user_email ON authenticated_user USING hash (email);
```

---

| **Index** | IDX03 |
|-----------|-------|
| **Relation** | notification |
| **Attribute** | created_at |
| **Type** | B-tree |
| **Cardinality** | Medium |
| **Clustering** | No |
| **Justification** | The created_at field in notifications is used to sort or filter notifications by date, such as when retrieving recent notifications. A B-tree index optimizes date range queries, allowing for efficient retrieval of notifications based on creation date. |

**SQL code**

```sql
CREATE INDEX idx_notifications_created_at ON notifications USING btree (created_at);
```

---

#### 2.2. Full-text Search Indices

> The system being developed must provide full-text search features supported by PostgreSQL. Thus, it is necessary to specify the fields where full-text search will be available and the associated setup, namely all necessary configurations, indexes definitions and other relevant details.

---

| **Index** | IDX01 |
|-----------|-------|
| **Relation** | task |
| **Attribute** | task_name, details |
| **Type** | GIN |
| **Clustering** | No |
| **Justification** | To provide full-text search capabilities on tasks by name and details. This allows users to quickly find tasks based on keywords. The index type is GIN as it supports efficient full-text search. |

**SQL code**

```sql
-- Add a column to task table to store computed ts_vectors for full-text search
ALTER TABLE task
ADD COLUMN ts_vector_name_details TSVECTOR;

-- Create a function to automatically update ts_vector_name_details
CREATE FUNCTION update_ts_vector_task() RETURNS TRIGGER AS $$
BEGIN
    NEW.ts_vector_name_details := 
        setweight(to_tsvector('english', NEW.task_name), 'A') ||
        setweight(to_tsvector('english', NEW.details), 'B');
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

-- Create trigger to update ts_vector_name_details on insert and update
CREATE TRIGGER trigger_update_ts_vector_task
BEFORE INSERT OR UPDATE ON task
FOR EACH ROW EXECUTE FUNCTION update_ts_vector_task();

-- Create GIN index on the computed ts_vector column
CREATE INDEX idx_task_fulltext ON task USING gin(ts_vector_name_details);
```

---

### 3. Triggers

> User-defined functions and trigger procedures that add control structures to the SQL language or perform complex computations, are identified and described to be trusted by the database server. Every kind of function (SQL functions, Stored procedures, Trigger procedures) can take base types, composite types, or combinations of these as arguments (parameters). In addition, every kind of function can return a base type or a composite type. Functions can also be defined to return sets of base or composite values.

| **Trigger** | TRIGGER01 |
|-------------|-----------|
| **Description** | Automatically assigns a timestamp when a task is modified |
| **Justification** | This trigger ensures that the `updated_at` timestamp for each task is automatically refreshed to the current time whenever the task is updated. By maintaining an accurate record of when each task was last modified, the system enhances traceability and accountability, allowing users and administrators to track changes effectively and improve overall project management |

**SQL Code**

```sql
CREATE FUNCTION update_task_timestamp() RETURNS TRIGGER AS
$BODY$
BEGIN
    -- Set the updated_at field to the current timestamp when the task is modified
    NEW.updated_at := CURRENT_TIMESTAMP;
    RETURN NEW;  -- Return the modified row
END
$BODY$
LANGUAGE plpgsql;

CREATE TRIGGER update_task_timestamp_trigger
BEFORE UPDATE ON task
FOR EACH ROW
EXECUTE PROCEDURE update_task_timestamp();
```

| **Trigger** | TRIGGER02 |
|-------------|-----------|
| **Description** | Automatically removes all replies associated with a post upon its deletion. |
| **Justification** | This trigger ensures that when a post is deleted, all related replies are also removed, maintaining data integrity and preventing orphaned records. By cascading the deletion of replies, the application avoids displaying empty or irrelevant content, thus enhancing the user experience and keeping the data structure clean and consistent. |

**SQL Code**

```sql
CREATE OR REPLACE FUNCTION delete_replies_on_post_deletion()
RETURNS TRIGGER AS
$BODY$
BEGIN
    -- Delete all replies associated with the post being deleted
    DELETE FROM reply WHERE post_id = OLD.post_id;
    RETURN OLD; 
END
$BODY$
LANGUAGE plpgsql;

CREATE TRIGGER post_delete_trigger
AFTER DELETE ON post
FOR EACH ROW
EXECUTE FUNCTION delete_replies_on_post_deletion();
```

| **Trigger** | TRIGGER03 |
|-------------|-----------|
| **Description** | Handles actions when a user is suspended, including archiving their projects, removing them from project memberships, and unassigning tasks. |
| **Justification** | This trigger ensures that when a user is suspended, their associated projects are archived, and all references to the user within those projects (e.g., task assignments, project memberships) are appropriately removed. It maintains data integrity and ensures that the suspended user no longer has access or active participation in any projects, thus aligning with user status changes while preserving the project's state and task management. This helps prevent potential errors in task and project associations, improving the overall system's reliability. |

**SQL Code**

```sql
CREATE FUNCTION suspend_user_actions() RETURNS TRIGGER AS
$BODY$
BEGIN
    -- Step 1: Archive projects where the user is the owner
    UPDATE project
    SET archived_status = TRUE
    WHERE project_id IN (
        SELECT project_id
        FROM project_member
        WHERE id = OLD.id  -- The suspended user
    );

    -- Step 2: Remove everyone else from their projects and unassign tasks
    DELETE FROM project_member
    WHERE project_id IN (
        SELECT project_id
        FROM project_member
        WHERE id = OLD.id
    ) AND id != OLD.id;  -- Remove all except the suspended user

    UPDATE task
    SET assigned_to = NULL
    WHERE project_id IN (
        SELECT project_id
        FROM project_member
        WHERE id = OLD.id
    );

    -- Step 3: Remove the user from other people's projects
    DELETE FROM project_member
    WHERE project_id IN (
        SELECT project_id
        FROM project_member
        WHERE id != OLD.id  -- Other members' projects
    ) AND id = OLD.id;  -- Remove the suspended user

    -- Step 4: Unassign tasks in those projects assigned to the user
    UPDATE task
    SET assigned_to = NULL
    WHERE project_id IN (
        SELECT project_id
        FROM project_member
        WHERE id != OLD.id
    ) AND assigned_to = OLD.email;  -- Unassign tasks assigned to the suspended user

    RETURN NEW;
END
$BODY$
LANGUAGE plpgsql;

CREATE TRIGGER suspend_user_trigger
BEFORE UPDATE ON authenticated_user
FOR EACH ROW
WHEN (OLD.suspended_status IS FALSE AND NEW.suspended_status IS TRUE)
EXECUTE PROCEDURE suspend_user_actions();
```

### 4. Transactions

> Transactions needed to assure the integrity of the data.

| Transaction | TRAN1 |
|-------------|-------|
| Justification | This transaction ensures that when an authenticated user is deleted, their related records are updated consistently across all relevant tables by setting their ID to a default value. It maintains data integrity by using an atomic operation, ensuring all changes are applied together or not at all, and prevents orphaned records. The `SERIALIZABLE` isolation level ensures the process is free from race conditions. |
| Isolation level | Serializable |

**Complete SQL Code**

```sql
BEGIN TRANSACTION;

-- Set the isolation level for the transaction
SET TRANSACTION ISOLATION LEVEL SERIALIZABLE READ WRITE;

-- Step 1: Loop through each table that needs to be updated
DO $$ 
DECLARE 
    table_name TEXT;
BEGIN
    -- Update related tables to replace the deleted user's ID with 0
    FOREACH table_name IN ARRAY ['project_member', 'task_comments', 'post', 'reply', 'favourited', 'user_task', 'authenticated_user_notifications']
    LOOP
        -- Execute dynamic SQL to update the user ID in each table
        EXECUTE format('UPDATE %I SET id = 0 WHERE id = %L', table_name, OLD.id);
    END LOOP;
END;
$$;

COMMIT;
```

### 4. Transactions

> Transactions needed to assure the integrity of the data.

| Transaction | TRAN01 |
|-------------|-------|
| Justification | This transaction ensures that when an authenticated user is deleted, their related records are updated consistently across all relevant tables by setting their ID to a default value. It maintains data integrity by using an atomic operation, ensuring all changes are applied together or not at all, and prevents orphaned records. The `SERIALIZABLE` isolation level ensures the process is free from race conditions |
| Isolation level | Serializable |

**Complete SQL Code**

```sql
BEGIN TRANSACTION;

-- Set the isolation level for the transaction
SET TRANSACTION ISOLATION LEVEL SERIALIZABLE READ WRITE;

-- Step 1: Loop through each table that needs to be updated
DO $$ 
DECLARE 
    table_name TEXT;
BEGIN
    -- Update related tables to replace the deleted user's ID with 0
    FOREACH table_name IN ARRAY ['project_member', 'task_comments', 'post', 'reply', 'favourited', 'user_task', 'authenticated_user_notifications']
    LOOP
        -- Execute dynamic SQL to update the user ID in each table
        EXECUTE format('UPDATE %I SET id = 0 WHERE id = %L', table_name, OLD.id);
    END LOOP;
END;
$$;

COMMIT;
```

| Transaction | TRAN02 |
|-------------|-------|
| Justification | This transaction ensures that the deletion of a project is handled atomically, removing all related data across multiple tables to maintain data integrity. By using the SERIALIZABLE isolation level, it prevents race conditions and guarantees that all changes are applied consistently, avoiding orphaned records and ensuring a clean data state |
| Isolation level | Serializable |

**Complete SQL Code**

```sql
BEGIN TRANSACTION;

SET TRANSACTION ISOLATION LEVEL SERIALIZABLE;

-- Step 1: Delete all tasks related to the project
DELETE FROM task 
WHERE project_id = $id;  -- Assuming $id is the project_id of the project being deleted

-- Step 2: Delete all comments related to those tasks
DELETE FROM task_comments 
WHERE task_id IN (SELECT task_id FROM task WHERE project_id = $id);

-- Step 3: Delete all posts associated with the project
DELETE FROM post 
WHERE project_id = $id;

-- Step 4: Delete all replies associated with posts in the project
DELETE FROM reply 
WHERE post_id IN (SELECT post_id FROM post WHERE project_id = $id);

-- Step 5: Finally, delete the project itself
DELETE FROM project 
WHERE project_id = $id;

COMMIT;
```

## Annex A. SQL Code

> The database scripts are included in this annex to the EBD component.
>
> The database creation script and the population script should be presented as separate elements. The creation script includes the code necessary to build (and rebuild) the database. The population script includes an amount of tuples suitable for testing and with plausible values for the fields of the database.
>
> The complete code of each script must be included in the group's git repository and links added here.

### A.1. Database schema

## Annex A. SQL Code

> The database scripts are included in this annex to the EBD component.
>
> The database creation script and the population script should be presented as separate elements. The creation script includes the code necessary to build (and rebuild) the database. The population script includes an amount of tuples suitable for testing and with plausible values for the fields of the database.
>
> The complete code of each script must be included in the group's git repository and links added here.

### A.1. Database schema

```sql
---------------------------------------------------------------

DROP TABLE IF EXISTS user_task CASCADE;
DROP TABLE IF EXISTS authenticated_user_notifications CASCADE;
DROP TABLE IF EXISTS invite_not CASCADE;
DROP TABLE IF EXISTS task_not CASCADE;
DROP TABLE IF EXISTS favourited CASCADE;
DROP TABLE IF EXISTS reply CASCADE;
DROP TABLE IF EXISTS post CASCADE;
DROP TABLE IF EXISTS project_member CASCADE;
DROP TABLE IF EXISTS task_comments CASCADE;
DROP TABLE IF EXISTS task CASCADE;
DROP TABLE IF EXISTS project CASCADE;
DROP TABLE IF EXISTS notifications CASCADE;
DROP TABLE IF EXISTS admin CASCADE;
DROP TABLE IF EXISTS authenticated_user CASCADE;

DROP TYPE IF EXISTS priority;
DROP TYPE IF EXISTS role;
DROP TYPE IF EXISTS status;

---------------------------------------------------------------

CREATE TYPE priority AS ENUM ('High', 'Medium', 'Low');
CREATE TYPE role AS ENUM ('Project member', 'Project manager', 'Project owner');
CREATE TYPE status AS ENUM ('Ongoing', 'On-hold', 'Finished');

---------------------------------------------------------------

CREATE TABLE authenticated_user (
    id SERIAL PRIMARY KEY,
    username VARCHAR(255) UNIQUE NOT NULL,
    email VARCHAR(255) UNIQUE NOT NULL,
    password VARCHAR(255) NOT NULL,
    user_creation_date DATE DEFAULT CURRENT_DATE NOT NULL,
    suspended_status BOOLEAN NOT NULL,
    pb VARCHAR(255),
    pronouns VARCHAR(50),
    bio TEXT,
    country VARCHAR(100)
);

CREATE TABLE admin (
    admin_id SERIAL PRIMARY KEY,
    admin_tag VARCHAR(255) UNIQUE NOT NULL,
    admin_username VARCHAR(255) UNIQUE NOT NULL,
    password VARCHAR(255) NOT NULL
);

CREATE TABLE notifications (
    notification_id SERIAL PRIMARY KEY,
    title VARCHAR(255) NOT NULL,
    content TEXT CHECK (LENGTH(content) < 500) NOT NULL,
    created_at DATE DEFAULT CURRENT_DATE NOT NULL
);

CREATE TABLE project (
    project_id SERIAL PRIMARY KEY,
    availability BOOLEAN NOT NULL,
    project_creation_date DATE DEFAULT CURRENT_DATE NOT NULL,
    archived_status BOOLEAN NOT NULL
);

CREATE TABLE task (
    task_id SERIAL PRIMARY KEY,
    project_id INT REFERENCES project(project_id),
    task_name VARCHAR(255) NOT NULL,
    TYPE status NOT NULL,
    details TEXT CHECK (LENGTH(details) < 500),
    assigned_to VARCHAR(255) REFERENCES authenticated_user(email),
    due_date DATE CHECK (due_date > created_at),
    TYPE priority DEFAULT 'Medium' NOT NULL,
    created_at DATE DEFAULT CURRENT_DATE NOT NULL,
    updated_at DATE,
);

CREATE TABLE task_comments (
    comment_id SERIAL PRIMARY KEY,
    id INT REFERENCES authenticated_user(id),
    task_id INT REFERENCES task(task_id),
    comment TEXT CHECK (LENGTH(comment) < 500) NOT NULL,
    created_at DATE DEFAULT CURRENT_DATE NOT NULL
);

CREATE TABLE project_member (
    id INT REFERENCES authenticated_user(id),
    project_id INT REFERENCES project(project_id),
    TYPE role DEFAULT 'Project member' NOT NULL,
    PRIMARY KEY (id, project_id)
);

CREATE TABLE post (
    post_id SERIAL PRIMARY KEY,
    project_id INT REFERENCES project(project_id),
    id INT REFERENCES authenticated_user(id),
    content TEXT CHECK (LENGTH(content) < 500) NOT NULL,
    post_creation DATE DEFAULT CURRENT_DATE NOT NULL
);

CREATE TABLE reply (
    reply_id SERIAL PRIMARY KEY,
    id INT REFERENCES authenticated_user(id),
    post_id INT REFERENCES post(post_id),
    content TEXT CHECK (LENGTH(content) < 500) NOT NULL,
    reply_creation DATE DEFAULT CURRENT_DATE NOT NULL
);

CREATE TABLE favourited (
    id INT REFERENCES authenticated_user(id),
    project_id INT REFERENCES project(project_id),
    check BOOLEAN NOT NULL,
    PRIMARY KEY (id, project_id)
);

CREATE TABLE task_not (
    task_not_id SERIAL PRIMARY KEY,
    notification_id INT REFERENCES notifications(notification_id),
    task_id INT REFERENCES task(task_id)
);

CREATE TABLE invite_not (
    invite_not_id SERIAL PRIMARY KEY,
    notification_id INT REFERENCES notifications(notification_id),
    project_id INT REFERENCES project(project_id)
);

CREATE TABLE authenticated_user_notifications (
    id INTEGER NOT NULL REFERENCES authenticated_user(id) ON UPDATE CASCADE ON DELETE CASCADE,
    notification_id INTEGER NOT NULL REFERENCES notifications(notification_id) ON UPDATE CASCADE ON DELETE CASCADE,
    PRIMARY KEY (id, notification_id)
);

CREATE TABLE user_task (
    id INT REFERENCES authenticated_user(id) ON UPDATE CASCADE ON DELETE CASCADE,
    task_id INT REFERENCES task(task_id) ON UPDATE CASCADE ON DELETE CASCADE,
    PRIMARY KEY (id, task_id)
);
```

### A.2. Database population

```sql
-- Populate authenticated_user table
INSERT INTO authenticated_user (username, email, password, user_creation_date, suspended_status, pb, pronouns, bio, country)
VALUES
    ('john_doe', 'john@example.com', 'password123', CURRENT_DATE, FALSE, 'profile1.jpg', 'he/him', 'Software Developer', 'USA'),
    ('jane_smith', 'jane@example.com', 'password456', CURRENT_DATE, FALSE, 'profile2.jpg', 'she/her', 'Project Manager', 'UK'),
    ('alice_wong', 'alice@example.com', 'password789', CURRENT_DATE, TRUE, 'profile3.jpg', 'they/them', 'Designer', 'Canada');

-- Populate admin table
INSERT INTO admin (admin_tag, admin_username, password)
VALUES
    ('admin01', 'admin_john', 'adminpass1'),
    ('admin02', 'admin_jane', 'adminpass2');

-- Populate notifications table
INSERT INTO notifications (title, content, created_at)
VALUES
    ('Project Update', 'New changes have been made to your project.', CURRENT_DATE),
    ('Task Assignment', 'You have been assigned a new task.', CURRENT_DATE),
    ('Reminder', 'Your task deadline is approaching.', CURRENT_DATE);

...
```

---

## Revision history

Changes made to the first submission:

1. Item 1
2. ..

---

GROUP24146, 11/10/2024

* Diogo Paulo Gomes Dias Leite Neves, up202108460@fe.up.pt
* Rafael Costa Pires, up202208602@fe.up.pt
* Tiago de Pinho Bastos de Oliveira Pinheiro, up202207890@fe.up.pt
* Tiago Grilo Ribeiro Rocha, up202206232@fe.up.pt