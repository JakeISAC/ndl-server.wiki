First we need to create keyspaces (databases) where we will declare all necessary tables.
Each table is created in a separate keyspace in order to fully parallelize reads and writes.

1. ```
   CREATE KEYSPACE face_recognition WITH replication = {'class': 'NetworkTopologyStrategy', 'replication_factor' : 1};
   ```
2. ```
   CREATE KEYSPACE users WITH replication = {'class': 'NetworkTopologyStrategy', 'replication_factor' : 1};
   ```
3. ```
   CREATE KEYSPACE session WITH replication = {'class': 'NetworkTopologyStrategy', 'replication_factor' : 1};
   ```
4. ```
   CREATE KEYSPACE rfid WITH replication = {'class': 'NetworkTopologyStrategy', 'replication_factor' : 1};
   ```

Now, let's create tables in our newly created databases

5. ```
   CREATE TABLE face_recognition.people(
    id uuid,
    name text,
    path_to_images text,
    authorization_status tinyint,
    access_remaining_date_time text,
    face_encodings blob,
    PRIMARY KEY ( name, path_to_images )
   );
   ```
6. ```
   CREATE TABLE users.users(
    username text PRIMARY KEY, 
    password text
   );
   ```
7. ```
   CREATE TABLE session.tokens(
    session_token text PRIMARY KEY, 
    timestamp text
   );
   ```
8. ```
   CREATE TABLE rfid.uid(
    tag_id text PRIMARY KEY
   );
   ```

---

Add the default user to the database:
```
INSERT INTO users.users (username, password) VALUES ('root', '8b4fc67931af9437e645159eb2c106116a656cb629f4f680cd4a5a6603e45d47');
```
Password here is hashed with SHA256.

Password is: `ndl@group3`

---

### How to access ScyllaDB

**JetBrains IDE**

1. On the bar on the right side there is a DB button.
2. In the left top part of the pop-up window, click the plus.
3. Click Add Source
4. Choose Apache Cassandra
5. Leave the config as is but change the password
    - username: cassandra
    - password: cassandra
6. After completing these steps, open a `console` and execute provided commands.

**Cqlsh**

1. Open Terminal
2. Execute `docker exec -it ndl /bin/bash`
3. Execute `cqlsh`
    - (here you might have to try a couple of times)
4. Wait for it to connect.
5. Execute provided commands.