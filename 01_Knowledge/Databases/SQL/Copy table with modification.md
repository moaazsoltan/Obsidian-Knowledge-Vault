---
aliases: 83aa6ba5-fea5-4bab-9311-2c06f63e6616
modified: 2026-02-09 20:57:49
---
#### Create New Table
```SQlite
CREATE TABLE new_support_tickets (
    id INTEGER PRIMARY KEY,
    ticket_description TEXT,
    category TEXT NOT NULL,
    submission_date_time DATETIME,
    content TEXT NOT NULL,
    status TEXT NOT NULL,
    priority INTEGER NOT NULL,
    user_id INTEGER NOT NULL,
    assignee_id INTEGER NOT NULL,
    FOREIGN KEY (user_id) REFERENCES users(id),
    FOREIGN KEY (assignee_id) REFERENCES users(id),
);
```
#### Import data from old table
```sqlite
INSERT INTO new_support_tickets (ticket_id, ticket_description, user_id)
SELECT ticket_id, ticket_description, user_id
FROM support_tickets;
```
#### Drop old table
```sqlite
DROP TABLE support_tickets;
```
#### Rename the new table to the original table name
```sqlite
ALTER TABLE new_support_tickets
RENAME TO support_tickets;
```


