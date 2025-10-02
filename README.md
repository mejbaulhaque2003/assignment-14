1. Create a database named task_manager:
CREATE DATABASE task_manager;

2. Use the database:
USE task_manager;

. Create two tables:
users table
CREATE TABLE users (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(150) UNIQUE NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

tasks table
CREATE TABLE tasks (
    id INT AUTO_INCREMENT PRIMARY KEY,
    user_id INT,
    title VARCHAR(200) NOT NULL,
    description TEXT,
    status ENUM('pending', 'in_progress', 'completed') DEFAULT 'pending',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE
);

4. Insert sample data:
Insert 3 users
INSERT INTO users (name, email) VALUES
('Alice Johnson', 'alice@example.com'),
('Bob Smith', 'bob@example.com'),
('Charlie Brown', 'charlie@example.com');

Insert tasks for each user
INSERT INTO tasks (user_id, title, description, status) VALUES
(1, 'Finish report', 'Complete the monthly sales report', 'in_progress'),
(1, 'Team meeting', 'Attend project kickoff meeting', 'pending'),
(2, 'Code review', 'Review pull requests on GitHub', 'completed'),
(2, 'Write documentation', 'Update API documentation', 'pending'),
(3, 'Fix bugs', 'Resolve login page errors', 'in_progress'),
(3, 'Prepare slides', 'Create slides for presentation', 'pending');

5. Write and execute SQL queries:
(a) Select all tasks
SELECT * FROM tasks;

(b) Update a task’s status
UPDATE tasks
SET status = 'completed'
WHERE id = 3;

(c) Delete a task
Example: Delete task with id = 5
DELETE FROM tasks
WHERE id = 5;


(d) Show tasks with Sorting and Limit/Pagination

Order tasks by creation date (newest first), limit to 3 results:

SELECT * FROM tasks
ORDER BY created_at DESC
LIMIT 3;


Pagination example (get rows 4 to 6):

SELECT * FROM tasks
ORDER BY created_at DESC
LIMIT 3 OFFSET 3;

(e) Aggregator Functions to show how many tasks each user has
SELECT u.name, COUNT(t.id) AS task_count
FROM users u
LEFT JOIN tasks t ON u.id = t.user_id
GROUP BY u.id, u.name;

(f) SELECT MAX(task_count) AS max_task_count
FROM (
    SELECT COUNT(t.id) AS task_count
    FROM users u
    LEFT JOIN tasks t ON u.id = t.user_id
    GROUP BY u.id
) sub;

. (f) Perform Inner Join, Left Join, and Right Join

. INNER JOIN: Only users with tasks

SELECT u.name, t.title
FROM users u
INNER JOIN tasks t ON u.id = t.user_id;


. LEFT JOIN: All users + tasks if any

SELECT u.name, t.title
FROM users u
LEFT JOIN tasks t ON u.id = t.user_id;


. RIGHT JOIN: All tasks + users

SELECT u.name, t.title
FROM users u
RIGHT JOIN tasks t ON u.id = t.user_id;
