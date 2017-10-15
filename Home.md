## Queue (Class sqlite_queue.SqliteQueue)

### Method: __init__(self, db, wait=5)

Creat a operation queue.

db(string): Database file location.

wait(integer): The duration between queue rechecking when queue is empty.

### Method: setDaemon(self, daemon)

Set whether this queue thread is a daemon thread. Deafault value is true.

### Method: start(self)

Start queue thread.

### Method: register_execute(self, execute, data=None, callback=None)

Register a SQL task to queue. Example: example/base.py.

execute(string): SQL statement

data(tuple or list): Precompile argument. tuple for a single request, list for a multi-request(executemany)。

callback(function): Callback function. Further infomation in "Callback funtion".

### Method: register_peewee_query(self, pw_query, callback=None)

Register a peewee based SQL task to queue. Example: example/work_with_peewee.py.

pw_query(peewee.Query): peewee query (e.g. the return of method insert).

callback(function): Callback function. Further infomation in "Callback funtion".

## About encapsulation of SQL statement

This library contains a simple encapsulation of SQL statement. Further infomation in "Encapsulation of SQL Statement". Example: example/sql_builder.py.
