# Why use RogueORM
RogueORM is a simple ORM that strives to make it easy to build a simple database, and hard to cause performance issues. The goal behind the project is to allow creating, maintaining and using a database in the simplest way possible, without fuss and without having to think about performance. This is not and will never be the most efficient ORM out there, but it will strive to eradicate recurring issues that beginners face all the time with more flexible ORMs like Django's, such as the N+1 queries, too many OUTER JOINS in a row, etc.

Without getting into too much detail, the idea behind this project is to make every call lazily, while handling the logic of fetching a whole batch when in a loop automatically. 

This project is still very much in Alpha, and currently does not implement much if any of the improvements that are described here. If you would like to contribute, let me know! Issues are always welcome.
