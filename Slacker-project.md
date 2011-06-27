A Slacker project has the following structure:

    project_name
               |- database.yml
               |+ spec
               |+ sql
               |+ data
               |+ lib
               |- debug
                      |+ passed_examples
                      |+ failed_examples

* __database.yml__

A [YAML](http://en.wikipedia.org/wiki/Yaml) file which contains the information about a connection to a database:

    server: my_server
    database: my_database
    user: my_user
    password: my_password

At this point Slacker only supports SQL Server Authentication.  
If you are getting YAML-related errors after you modify database.yml, make sure that you have put a space between each property name and value.