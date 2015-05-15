* user command line
full screen window (wmic)
Note (Mongodb install same: C:\mongodb\bin)
 
***
A Create database (not exist database)# 
1. connect mongodb
	<pre><code>C:\mongodb\bin\mongo.exe</code></pre>
  		here is the output
		mongodb version:xxx
		connect to: your database
2. show add data
	<pre><code>show dbs</code></pre>
3. Define a database name (example db name Blog) (issue"user new databasename" to switch from default database to define datase, database dose's create and datase yet )
	<pre><code>use {new database name}</code></pre>
4. Save it (save this document (value) '{username:"{new database}"}' into the "user" collection.
		 When this "save" operation is performed, MongoDB will create the "user" collection, 
		and "new database" datasee automaticcally)
<pre><code>
        db.users.save({username:"{new databasename}"})
	db.users.find();
		here is the output
		{ "_id" : ObjectId("4dbac7bfea37068bd0987573"), "username" : "new databasename" }	
	show dbs
</code></pre>
	

***

B. Backup
1. open new command line (not connect mongodb, backup save to: C:\mongodb\bin\dump\)
	<pre><code>cd C:\mongodb\bin
	mongodump --db {new database name}
</code></pre>
		Here is the output (e.g)
			connected to: 127.0.0.1
			Wed Jan 30 13:55:56 DATABASE: blog       to     dump/blog
			Wed Jan 30 13:55:56     blog.Blog to dump/blog/Blog.bson
			Wed Jan 30 13:55:56              5 objects
			Wed Jan 30 13:55:56     Metadata for blog.Blog to dump/blog/Blog.metadata.json

***

C. Restore
 1. (e.g)Delete database Blog

	<pre><code>
           show dbs (show all databae)
	   use Blog
	   db.dropDatabase()
	   show dbs
        </code></pre>
 2. Restore
	open new command line (not connect mongodb, backup save to: C:\mongodb\bin\dump\)
	
	<pre><code>
        cd C:\mongodb\bin
	mongorestore directory/database (e.g: mongodbrestore dump/Blog)
</code></pre>

	Here is the output
	connected to: 127.0.0.1
	Wed Jan 30 13:59:58 dump/blog/Blog.bson
	Wed Jan 30 13:59:58     going into namespace [blog.Blog]
	5 objects found
	Wed Jan 30 13:59:58     Creating index: { key: { _id: 1 }, ns: "blog.Blog", name: "_id_" }

***


*Ubuntu* xem chi tiet tren mongodb.org


     <pre><code>terminal:
     backup: mongodump
     restore: mongorestore --db NAME_DATABASE dump/DATABASE_BACKUP
</code></pre>


source: http://blogs.lessthandot.com/index.php/datamgmt/dbadmin/mssqlserveradmin/mongodb-backup-and-restore-databases/
	