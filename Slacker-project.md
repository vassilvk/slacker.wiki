[specs]: [[Slacker Tests]]
After Slacker is installed, you can create a new project by running:

    slacker_new project_name

This will create a new project populated with some sample test specifications, sql templates and data files.

A Slacker project has the following structure:

    project_name
               ├ database.yml
               ├+ spec
               ├+ sql
               ├+ data
               ├ lib
               │    └+ helpers
               └ debug
                      ├+ passed_examples
                      └+ failed_examples

* __database.yml__

A [YAML](http://en.wikipedia.org/wiki/Yaml) file which contains the information about a connection to a database:

    server: my_server
    database: my_database
    user: my_user
    password: my_password

At this point Slacker only supports SQL Server Authentication.  
If you are getting YAML-related errors after you modify database.yml, make sure you've put a space between each property name and value.

* __spec__ - Contains your [[Slacker tests]] (also known as specifications).
* __sql__ - Contains your SQL templates invoked by the specifications.  
A SQL template is a Transact SQL script, which can be invoked from within a specification through Slacker's DSL object `sql`. A SQL template can optionally accept parameters. 
* __data__ - Contains your CSV data files.  
Here you can store data fixtures (seed data), expected resultsets and test matrices. These files are available to your specifications through Slacker's DSL methods `csv`, `load_csv` and `touch_csv`.
* __lib__/__helpers__ - Optionally contains your Ruby helper methods.  
When Slacker is invoked, it loads all Ruby modules located in this folder and makes their methods available to your specification.  
Slacker doesn't auto-load files outside of `lib/helpsers`, however any Ruby class or module located in folder `lib` is available to your examples and helpers and can be loaded using `require'.
* __debug__ - Contains the SQL scripts generated as a result of a Slacker execution.  
`debug/passed_examples` and `debug/failed_examples` contain the SQL script for all passed and failed examples in your specifications. The SQL script of a failed example is your way to debugging issues with your Slacker specifications.  
Every time Slacker is executed, it empties these folders and re-populates them with the new results.

> See [[Slacker Tests]] for more information.