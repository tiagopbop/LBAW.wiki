# EBD: Database Specification Component

ManageMe aims to provide a simple, intuitive platform that empowers individuals and teams to effectively manage projects, organize tasks, and collaborate seamlessly across devices.

## A4: Conceptual Data Model

The Conceptual Data Model outlines and describes the entities and relationships relevant to the database specification. It is documented through a UML class diagram.

### 1. Class diagram

![image](uploads/26c888e946aa3cefd1b0dbc5455fbe02/image.png){width=527 height=577}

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
| R01 | authenticated_user(_id(**PK**)_ , username (**UK NN**), email (**UK NN**), password(**NN**), user_creation_date (**NN DF Today**), suspended_status(**NN**), pfp, pronouns, bio, country) |
| R02 | admin(_admin_id(**PK**)_ , admin_tag (**UK NN**), admin_username (**UK NN**), password(**NN**)) |
| R03 | notif(_notif_id (**PK**)_, title (**NN**), content(**NN CH** length(content)\<500), created_at (**NN DF Today**) |
| R04 | project(_project_id(**PK**)_, availability(**NN**), project_creation_date(**NN DF Today**), archived_status(**NN**)),updated_at DATE, project_title (**NN**), project_description (**CH** length(project_description )\<500) |
| R05 | task(_task_id(**PK**)_, project_id-\>project, task_name (**NN**),status(**NN DF Status**), details (**NN CH**) length(details)\<500, priority(**NN DF Priority**), created_at(**NN DF Today**) , due_date (**CH**) (due_date\>created_at), updated_at) |
| R06 | task_comments(_comment_id(**PK**)_, id-\>authenticated_user, task_id-\>task, comment (**NN CH**) length(comment)\<500 , created_at (**NN DF Today**)) |
| R07 | project_member(_id-\>authenticated_user(**PK**)_, _project_id-\>project(**PK**)_, "role" (**NN DF Role** )) |
| R08 | post(_post_id(**PK**)_, project_id-\>project,id-\>authenticated_user), content (**NN CH**) length(content)\<500, post_creation (**NN DF Today**)) |
| R09 | reply(_reply_id(**PK**)_, id-\>authenticated_user,post_id-\>post, content (**NN CH**) length(content)\<500, reply_creation (**NN DF Today**)) |
| R10 | favorited(_id-\>authenticated_user(**PK**)_, _project_id-\>project(**PK**)_, checks (**NN**)) |
| R11 | task_notif(_task_notif_id(**PK**)_, notif_id-\>notif, task_id-\>task) |
| R12 | invite_notif(_invite_notif_id(**PK**)_,accepted(**NN**), notif_id-\>notif, project_id-\>project) |
| R13 | authenticated_user_notif(_auth_user_id-\>authenticated_user(**PK**)_, _notif_id-\>notif(**PK**)_) |
| R14 | user_task(_auth_user_id-\>authenticated_user(**PK**)_, _task_id-\>task(**PK**)_) |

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
| Status | ENUM ('ongoing', 'on-hold', 'finished') |
| "Role" | ENUM ('Project member', 'Project manager', 'Project owner') |

### 3. Schema validation

> To validate the Relational Schema obtained from the Conceptual Model, all functional dependencies are identified and the normalization of all relation schemas is accomplished. Should it be necessary, in case the scheme is not in the Boyce–Codd Normal Form (BCNF), the relational schema is refined using normalization.

| **TABLE R01** | Authenticated_User |
|---------------|--------------------|
| **Keys** | { id }, { email }, {username} |
| **Functional Dependencies:** |  |
| FD0101 | id → {username,email,password, user_creation_date,suspended_status, pfp, pronouns, bio, country} |
| FD0102 | email → {id,username,password, user_creation_date,suspended_status, pfp, pronouns, bio, country} |
| FD0103 | username→ {id,email,password, user_creation_date,suspended_status, pfp, pronouns, bio, country} |

| **TABLE R01** | Authenticated_User |
|---------------|--------------------|
| **Keys** | { id }, { email }, {username} |
| **Functional Dependencies:** |  |
| FD0101 | id → {username,email,password, user_creation_date,suspended_status, pfp, pronouns, bio, country} |
| FD0102 | email → {id,username,password, user_creation_date,suspended_status, pfp, pronouns, bio, country} |
| FD0103 | username→ {id,email,password, user_creation_date,suspended_status, pfp, pronouns, bio, country} |

| **TABLE R02** | Admin |
|---------------|-------|
| **Keys** | { admin_id }, { admin_tag }, { admin_username } |
| **Functional Dependencies:** |  |
| FD0101 | admin_id → {admin_tag, admin_username, password} |
| FD0102 | admin_tag → {admin_id, admin_username, password} |
| FD0103 | admin_username → {admin_id, admin_tag, password} |
| **NORMAL FORM** | BCNF |

| **TABLE R03** | Notif |
|---------------|---------------|
| **Keys** | { notif_id } |
| **Functional Dependencies:** |  |
| FD0101 | notif_id → {title, content, id} |
| **NORMAL FORM** | BCNF |

| **TABLE R04** | Project |
|---------------|---------|
| **Keys** | { project_id } |
| **Functional Dependencies:** |  |
| FD0101 | project_id → {id, availability, project_creation_date, archived_status, project_title, project_description} |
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
| FD0101 | (id, project_id) → "role" |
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

| **TABLE R10** | favorited |
|---------------|------------|
| **Keys** | { id }, { email } |
| **Functional Dependencies:** |  |
| FD0101 | (id, project_id) → checks |
| **NORMAL FORM** | BCNF |

| **TABLE R11** | Task_Notif |
|---------------|----------|
| **Keys** | { task_notif_id } |
| **Functional Dependencies:** |  |
| FD0101 | task_notif_id → { notif_id, task_id } |
| **NORMAL FORM** | BCNF |

| **TABLE R12** | Invite_Notif |
|---------------|------------|
| **Keys** | { invite_notif_id } |
| **Functional Dependencies:** |  |
| FD0101 | invite_notif_id → { accepted,notif_id, project_id } |
| **NORMAL FORM** | BCNF |

| **TABLE R13** | Authenticated_User_Notif |
|---------------|---------------------------------|
| **Keys** | { auth_user_id, notif_id } |
| **Functional Dependencies:** |  |
| FD0101 | (auth_user_id, notif_id) → { } |
| **NORMAL FORM** | BCNF |

| **TABLE R14** | user_task |
|---------------|---------------------------------|
| **Keys** | { auth_user_id, task_id } |
| **Functional Dependencies:** |  |
| FD0101 | (auth_user_id, task_id) → { } |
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
| R03 | notif | 50k | 50 / day |
| R04 | project | 1k (thousands) | 5 / day |
| R05 | task | 10k | 100 / day |
| R06 | task_comments | 100k (hundreds of thousands) | 300 / day |
| R07 | project_member | 10k | 10 / day |
| R08 | post | 10k | 30 / day |
| R09 | reply | 100k | 200 / day |
| R10 | favorited | 10k | 5 / day |
| R11 | task_notif | 50k | 50 / day |
| R12 | invite_notif | 1k | 5 / day |
| R13 | authenticated_user_notif | 55k | 50 / day |
| R14 | user_task | 12k | 120 / day |

### 2. Proposed Indexes

#### 2.1. Performance Indexes

> Indexes proposed to improve performance of the identified queries.

---

| **Index** | IDX01 |
|-----------|-------|
| **Relation** | post |
| **Attribute** | post_creation |
| **Type** | B-tree |
| **Cardinality** | Medium |
| **Clustering** | No |
| **Justification** | The post_creation field in the post table will be used to filter posts by their creation date. A B-tree index is well-suited for range queries and allows us to obtain results efficiently and even in chronological order. |

**SQL code**

```sql
CREATE INDEX idx_post_creation_date ON post USING btree (post_creation);
```

---

| **Index** | IDX02 |
|-----------|-------|
| **Relation** | project |
| **Attribute** | archived_status |
| **Type** | B-tree |
| **Cardinality** | Low |
| **Clustering** | No |
| **Justification** | The archived_status field in the project table will be used to filter active projects from every project archived or not. A B-tree index optimizes queries that filter by this status, making it faster to search and obtain active projects. |

**SQL code**

```sql
CREATE INDEX idx_project_archived_status ON project USING btree (archived_status);
```

---

| **Index** | IDX03 |
|-----------|-------|
| **Relation** | notif |
| **Attribute** | created_at |
| **Type** | B-tree |
| **Cardinality** | Medium |
| **Clustering** | No |
| **Justification** | The created_at field in notif is used to sort or filter notif by date, such as when retrieving recent notif. A B-tree index optimizes date range queries, allowing for efficient retrieval of notif based on creation date. |

**SQL code**

```sql
CREATE INDEX idx_notif_created_at ON notif USING btree (created_at);
```

---

#### 2.2. Full-text Search Indexes

> The system being developed must provide full-text search features supported by PostgreSQL. Thus, it is necessary to specify the fields where full-text search will be available and the associated setup, namely all necessary configurations, indexes definitions and other relevant details.

---

| **Index** | IDX01 |
|-----------|-------|
| **Relation** | project |
| **Attribute** | project_title, project_description |
| **Type** | GIN |
| **Clustering** | No |
| **Justification** | To provide full-text search capabilities on projects by title and description. This enables users to search for projects based on relevant keywords quickly. The GIN index type is used as it supports efficient full-text search. |

**SQL code**

```sql
-- Add a column to the project table to store computed ts_vectors for full-text search
ALTER TABLE project
ADD COLUMN ts_vector_title_description TSVECTOR;

-- Create a function to automatically update ts_vector_title_description
CREATE FUNCTION update_ts_vector_project() RETURNS TRIGGER AS
$BODY$
BEGIN
    NEW.ts_vector_title_description := 
        setweight(to_tsvector('portuguese', NEW.project_title), 'A') ||
        setweight(to_tsvector('portuguese', NEW.project_description), 'B');
    RETURN NEW;
END;
$BODY$
LANGUAGE plpgsql;

-- Create the trigger to call the function on insert or update
CREATE TRIGGER ts_vector_update_project
BEFORE INSERT OR UPDATE ON project
FOR EACH ROW EXECUTE FUNCTION update_ts_vector_project();

-- Create the GIN index for full-text search on the computed ts_vector column
CREATE INDEX idx_project_title_description ON project USING GIN (ts_vector_title_description);
```

---

### 3. Triggers

> User-defined functions and trigger procedures that add control structures to the SQL language or perform complex computations, are identified and described to be trusted by the database server. Every kind of function (SQL functions, Stored procedures, Trigger procedures) can take base types, composite types, or combinations of these as arguments (parameters). In addition, every kind of function can return a base type or a composite type. Functions can also be defined to return sets of base or composite values.

| **Trigger** | TRIGGER01 |
|-------------|-----------|
| **Description** | Automatically assigns an updated timestamp when a task is modified to said task and the project it's part of |
| **Justification** | This trigger ensures that the `updated_at` timestamp for each task is automatically refreshed to the current time whenever the task is updated, and it also ensures that the corresponding project’s `updated_at` field is updated. This maintains an accurate record of when each task and its project were last modified, improving traceability, accountability, and overall project management. |

**SQL Code**

```sql
CREATE FUNCTION update_task_and_project_timestamp() RETURNS TRIGGER AS
$BODY$
BEGIN
    -- Set the updated_at field for the task to the current timestamp when the task is modified
    NEW.updated_at := CURRENT_TIMESTAMP;

    -- Update the project’s updated_at field when the task is modified
    UPDATE project
    SET updated_at = CURRENT_TIMESTAMP
    WHERE project_id = NEW.project_id;

    RETURN NEW;  -- Return the modified task row
END
$BODY$
LANGUAGE plpgsql;

CREATE TRIGGER update_task_and_project_timestamp_trigger
BEFORE UPDATE ON task
FOR EACH ROW
EXECUTE PROCEDURE update_task_and_project_timestamp();
```

| **Trigger** | TRIGGER02 |
|-------------------|--------------------------------------------------------------------|
| **Description** | Sends a notif when a user is assigned a new task |
| **Justification** | Keeps users informed about tasks assigned to them |

**SQL Code**

```sql
-- Step 1: Create the function to notify user on task assignment
CREATE FUNCTION notify_task_assignment() RETURNS TRIGGER AS
$BODY$
DECLARE
    notif_title VARCHAR(255) := 'New Task Assignment';
    notif_content TEXT := 'You have been assigned a new task. Please review and start working on it as soon as possible.';
    new_notif_id INT;
BEGIN
    -- Insert notif into notif table
    INSERT INTO notif (title, content, created_at)
    VALUES (notif_title, notif_content, CURRENT_DATE)
    RETURNING notif_id INTO new_notif_id;
    -- Link the notif to the task and user
    INSERT INTO task_notif (notif_id, task_id) VALUES (new_notif_id, NEW.task_id);
    INSERT INTO authenticated_user_notif (id, notif_id) VALUES (NEW.id, new_notif_id);
    RETURN NEW;
END
$BODY$
LANGUAGE plpgsql;

CREATE TRIGGER TRIGGER_TASK_ASSIGN_NOTIFY
AFTER INSERT ON user_task
FOR EACH ROW
EXECUTE PROCEDURE notify_task_assignment();
```

### 4. Transactions

> Transactions needed to assure the integrity of the data.

For both of the following transactions, the following function for deleting a project is needed:
```sql
CREATE OR REPLACE FUNCTION delete_project(project_id INT) RETURNS VOID AS
$BODY$
BEGIN
    -- Remove project notif
    DELETE FROM invite_notif
    WHERE project_id = project_id;

    -- Remove project tasks
    DELETE FROM task
    WHERE project_id = project_id;

    -- Remove project comments
    DELETE FROM task_comments
    WHERE task_id IN (SELECT task_id FROM task WHERE project_id = project_id);

    -- Remove project posts
    DELETE FROM post
    WHERE project_id = project_id;

    -- Remove project replies
    DELETE FROM reply
    WHERE post_id IN (SELECT post_id FROM post WHERE project_id = project_id);

    -- Remove project members
    DELETE FROM project_member
    WHERE project_id = project_id;

    -- Finally, delete the project
    DELETE FROM project
    WHERE project_id = project_id;
END;
$BODY$
LANGUAGE plpgsql;
```

| Transaction | TRAN01 |
|-------------|-------|
| Description | Replaces a deleted user's ID with 0 (Anonymous) in related tables and removes their projects |
| Justification | This transaction ensures that when an authenticated user is deleted, their related records are updated consistently across all relevant tables by setting their ID to a default value, also deletes their projects and removes them from projects they were part of. It maintains data integrity by using an atomic operation, ensuring all changes are applied together or not at all, and prevents orphaned records. The `SERIALIZABLE` isolation level ensures the process is free from race conditions |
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
    project_id INT;
BEGIN
    -- Update related tables to replace the deleted user's ID with 0
    FOREACH table_name IN ARRAY ['project_member', 'task_comments', 'post', 'reply', 'favorited', 'user_task', 'authenticated_user_notif']
    LOOP
        -- Execute dynamic SQL to update the user ID in each table
        EXECUTE format('UPDATE %I SET id = 0 WHERE id = %L', table_name, OLD.id);
    END LOOP;
    
    -- Step 2: Remove the user from all projects they are part of
    DELETE FROM project_member WHERE id = OLD.id;

    -- Step 3: Loop through the user's projects and delete them
    FOR project_id IN
        SELECT project_id FROM project_member WHERE id = OLD.id
    LOOP
        -- Call the project deletion function
        PERFORM delete_project(project_id);
    END LOOP;

END;
$$;

COMMIT;
```

| Transaction | TRAN02 |
|-------------|-------|
| Description | Deletes a project along with all associated tasks, task notifications, posts and project members |
| Justification | This transaction ensures that the deletion of a project is handled atomically, removing all related data across multiple tables to maintain data integrity. By using the SERIALIZABLE isolation level, it prevents race conditions and guarantees that all changes are applied consistently, avoiding orphaned records and ensuring a clean data state |
| Isolation level | Serializable |

**Complete SQL Code**

```sql
BEGIN TRANSACTION;

-- Set the isolation level for the transaction
SET TRANSACTION ISOLATION LEVEL SERIALIZABLE READ WRITE;

-- Step 1: Loop through each project and delete its associated data using the delete_project function
DO $$ 
DECLARE 
    project_id INT;
BEGIN
    -- Loop through all projects to delete them
    FOR project_id IN 
        SELECT project_id FROM project
    LOOP
        -- Call the delete_project function for each project
        PERFORM delete_project(project_id);
    END LOOP;
END;
$$;

COMMIT;
```

## Annex A. SQL Code

> The database scripts are included in this annex to the EBD component.
>
> The database creation script and the population script should be presented as separate elements. The creation script includes the code necessary to build (and rebuild) the database. The population script includes an amount of tuples suitable for testing and with plausible values for the fields of the database.
>
> The complete code of each script must be included in the group's git repository and links added here.

### A.1. Database schema

```sql
---------------------------------------------------------------

DROP TRIGGER IF EXISTS update_task_and_project_timestamp_trigger ON task;
DROP FUNCTION IF EXISTS update_task_and_project_timestamp;
DROP TRIGGER IF EXISTS TRIGGER_TASK_ASSIGN_notifY ON user_task;
DROP FUNCTION IF EXISTS notify_task_assignment;

DROP TABLE IF EXISTS user_task CASCADE;
DROP TABLE IF EXISTS authenticated_user_notif CASCADE;
DROP TABLE IF EXISTS invite_notif CASCADE;
DROP TABLE IF EXISTS task_notif CASCADE;
DROP TABLE IF EXISTS favorited CASCADE;
DROP TABLE IF EXISTS reply CASCADE;
DROP TABLE IF EXISTS post CASCADE;
DROP TABLE IF EXISTS project_member CASCADE;
DROP TABLE IF EXISTS task_comments CASCADE;
DROP TABLE IF EXISTS task CASCADE;
DROP TABLE IF EXISTS project CASCADE;
DROP TABLE IF EXISTS notif CASCADE;
DROP TABLE IF EXISTS admin CASCADE;
DROP TABLE IF EXISTS authenticated_user CASCADE;

DROP TYPE IF EXISTS priority;
DROP TYPE IF EXISTS "role";
DROP TYPE IF EXISTS status;

---------------------------------------------------------------

CREATE TYPE priority AS ENUM ('High', 'Medium', 'Low');
CREATE TYPE "role" AS ENUM ('Project member', 'Project manager', 'Project owner');
CREATE TYPE status AS ENUM ('Ongoing', 'On-hold', 'Finished');

---------------------------------------------------------------

CREATE TABLE authenticated_user (
    id SERIAL PRIMARY KEY,
    username VARCHAR(255) UNIQUE NOT NULL,
    email VARCHAR(255) UNIQUE NOT NULL,
    password VARCHAR(255) NOT NULL,
    user_creation_date DATE DEFAULT CURRENT_DATE NOT NULL,
    suspended_status BOOLEAN NOT NULL,
    pfp VARCHAR(255),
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

CREATE TABLE notif (
    notif_id SERIAL PRIMARY KEY,
    title VARCHAR(255) NOT NULL,
    content TEXT CHECK (LENGTH(content) < 500) NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP NOT NULL
);

CREATE TABLE project (
    project_id SERIAL PRIMARY KEY,
    availability BOOLEAN NOT NULL,
    project_creation_date DATE DEFAULT CURRENT_DATE NOT NULL,
    archived_status BOOLEAN NOT NULL,
    updated_at DATE,
    project_title VARCHAR(50) NOT NULL,
    project_description TEXT CHECK (LENGTH(project_description) < 500)

);

CREATE TABLE task (
    task_id SERIAL PRIMARY KEY,
    project_id INT REFERENCES project(project_id)ON UPDATE CASCADE ON DELETE CASCADE,
    task_name VARCHAR(255) NOT NULL,
    status status NOT NULL,
    details TEXT CHECK (LENGTH(details) < 500),
    due_date DATE CHECK (due_date > created_at),
    priority priority DEFAULT 'Medium' NOT NULL,
    created_at DATE DEFAULT CURRENT_DATE NOT NULL,
    updated_at DATE
);

CREATE TABLE task_comments (
    comment_id SERIAL PRIMARY KEY,
    id INT REFERENCES authenticated_user(id)ON UPDATE CASCADE ON DELETE CASCADE,
    task_id INT REFERENCES task(task_id)ON UPDATE CASCADE ON DELETE CASCADE,
    comment TEXT CHECK (LENGTH(comment) < 500) NOT NULL,
    created_at DATE DEFAULT CURRENT_DATE NOT NULL
);

CREATE TABLE project_member (
    id INT REFERENCES authenticated_user(id)ON UPDATE CASCADE ON DELETE CASCADE,
    project_id INT REFERENCES project(project_id)ON UPDATE CASCADE ON DELETE CASCADE,
    "role" "role" DEFAULT 'Project member' NOT NULL,
    PRIMARY KEY (id, project_id)
);

CREATE TABLE post (
    post_id SERIAL PRIMARY KEY,
    project_id INT REFERENCES project(project_id)ON UPDATE CASCADE ON DELETE CASCADE,
    id INT REFERENCES authenticated_user(id)ON UPDATE CASCADE ON DELETE CASCADE,
    content TEXT CHECK (LENGTH(content) < 500) NOT NULL,
    post_creation DATE DEFAULT CURRENT_DATE NOT NULL
);

CREATE TABLE reply (
    reply_id SERIAL PRIMARY KEY,
    id INT REFERENCES authenticated_user(id)ON UPDATE CASCADE ON DELETE CASCADE,
    post_id INT REFERENCES post(post_id) ON UPDATE CASCADE ON DELETE CASCADE,
    content TEXT CHECK (LENGTH(content) < 500) NOT NULL,
    reply_creation DATE DEFAULT CURRENT_DATE NOT NULL
);

CREATE TABLE favorited (
    id INT REFERENCES authenticated_user(id)ON UPDATE CASCADE ON DELETE CASCADE,
    project_id INT REFERENCES project(project_id)ON UPDATE CASCADE ON DELETE CASCADE,
    checks BOOLEAN NOT NULL,
    PRIMARY KEY (id, project_id)
);

CREATE TABLE task_notif (
    task_notif_id SERIAL PRIMARY KEY,
    notif_id INT REFERENCES notif(notif_id)ON UPDATE CASCADE ON DELETE CASCADE,
    task_id INT REFERENCES task(task_id)ON UPDATE CASCADE ON DELETE CASCADE
);

CREATE TABLE invite_notif (
    invite_notif_id SERIAL PRIMARY KEY,
    accepted BOOLEAN NOT NULL,
    notif_id INT REFERENCES notif(notif_id)ON UPDATE CASCADE ON DELETE CASCADE,
    project_id INT REFERENCES project(project_id)ON UPDATE CASCADE ON DELETE CASCADE
);

CREATE TABLE authenticated_user_notif (
    id INTEGER NOT NULL REFERENCES authenticated_user(id) ON UPDATE CASCADE ON DELETE CASCADE,
    notif_id INTEGER NOT NULL REFERENCES notif(notif_id) ON UPDATE CASCADE ON DELETE CASCADE,
    PRIMARY KEY (id, notif_id)
);

CREATE TABLE user_task (
    id INT REFERENCES authenticated_user(id) ON UPDATE CASCADE ON DELETE CASCADE,
    task_id INT REFERENCES task(task_id) ON UPDATE CASCADE ON DELETE CASCADE,
    PRIMARY KEY (id, task_id)
);

### A.2. Database population

```sql
-- Populate authenticated_user table
INSERT INTO authenticated_user (id, username, email, password, user_creation_date, suspended_status, pfp, pronouns, bio, country)
VALUES
    (1, 'john_doe', 'john@example.com', 'password123', CURRENT_DATE, FALSE, 'profile1.jpg', 'he/him', 'Software Developer', 'USA'),
    (2, 'jane_smith', 'jane@example.com', 'password456', CURRENT_DATE, FALSE, 'profile2.jpg', 'she/her', 'Project Manager', 'UK'),
    (3, 'alice_wong', 'alice@example.com', 'password789', CURRENT_DATE, TRUE, 'profile3.jpg', 'they/them', 'Designer', 'Canada');

-- Populate admin table
INSERT INTO admin (admin_tag, admin_username, password)
VALUES
    ('admin01', 'admin_john', 'adminpass1'),
    ('admin02', 'admin_jane', 'adminpass2');

-- Populate notif table
INSERT INTO notif (title, content, created_at)
VALUES
    ('Project Update', 'New changes have been made to your project.', CURRENT_DATE),
    ('Task Assignment', 'You have been assigned a new task.', CURRENT_DATE),
    ('Reminder', 'Your task deadline is approaching.', CURRENT_DATE);

-- Populate project table
INSERT INTO project (project_id, availability, project_creation_date, archived_status, project_title, project_description)
VALUES
    (1, TRUE, CURRENT_DATE, FALSE, 'Ovelha', 'Branco'),
    (2, TRUE, CURRENT_DATE, FALSE, 'Abelha', 'Amarelo'),
    (3, FALSE, CURRENT_DATE, TRUE, 'Àrvore', 'Castanho');

-- Populate task table
INSERT INTO task (project_id, task_name, status, details, due_date, priority, created_at, updated_at)
VALUES
    (1, 'Design Homepage', 'Ongoing', 'Create the homepage layout', CURRENT_DATE + INTERVAL '5 days', 'High', CURRENT_DATE, CURRENT_DATE),
    (2, 'Develop Backend', 'On-hold', 'Set up the backend structure', CURRENT_DATE + INTERVAL '10 days', 'Medium', CURRENT_DATE, CURRENT_DATE),
    (3, 'Testing', 'Finished', 'Test the application thoroughly', CURRENT_DATE + INTERVAL '15 days', 'Low', CURRENT_DATE, CURRENT_DATE);

-- Populate task_comments table
INSERT INTO task_comments (id, task_id, comment, created_at)
VALUES
    (1, 1, 'Started working on the homepage design.', CURRENT_DATE),
    (2, 1, 'Initial layout created.', CURRENT_DATE),
    (2, 2, 'Backend setup is pending.', CURRENT_DATE);

-- Populate project_member table
INSERT INTO project_member (id, project_id, "role")
VALUES
    (1, 1, 'Project manager'),
    (2, 1, 'Project member'),
    (3, 2, 'Project owner');

-- Populate post table
INSERT INTO post (project_id, id, content, post_creation)
VALUES
    (1, 1, 'Kick-off meeting scheduled for tomorrow.', CURRENT_DATE),
    (2, 2, 'Project scope finalized.', CURRENT_DATE);

-- Populate reply table
INSERT INTO reply (id, post_id, content, reply_creation)
VALUES
    (2, 1, 'Looking forward to the meeting!', CURRENT_DATE),
    (3, 2, 'Great, let’s get started!', CURRENT_DATE);

-- Populate favorited table
INSERT INTO favorited (id, project_id, checks)
VALUES
    (1, 1, TRUE),
    (2, 2, TRUE);

-- Populate task_notif table
INSERT INTO task_notif (notif_id, task_id)
VALUES
    (1, 1),
    (2, 2),
    (3, 3);

-- Populate invite_notif table
INSERT INTO invite_notif (accepted,notif_id, project_id)
VALUES
    (TRUE, 1, 1),
    (FALSE, 2, 2);

-- Populate authenticated_user_notif table
INSERT INTO authenticated_user_notif (id, notif_id)
VALUES
    (1, 1),
    (2, 2),
    (3, 3);

-- Populate user_task table
INSERT INTO user_task (id, task_id)
VALUES
    (1, 1),  -- User with id=1 assigned to Task with task_id=1
    (1, 2),  -- User with id=1 assigned to Task with task_id=2
    (2, 3),  -- User with id=2 assigned to Task with task_id=3
    (3, 1),  -- User with id=3 assigned to Task with task_id=1
    (2, 2);  -- User with id=2 assigned to Task with task_id=2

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
* Tiago de Pinho Bastos de Oliveira Pinheiro, up202207890@fe.up.pt (Editor)
* Tiago Grilo Ribeiro Rocha, up202206232@fe.up.pt