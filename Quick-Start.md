To create a new __Slacker__ project, run the following command:

    slacker_new my_project

This will create a directory `my_project` in your current directory and will populate it with the files of a  __Slacker__ project scaffold.

Navigate to your new project directory and modify file `database.yml` to tell __Slacker__ which database it should connect to.

Then while in your project directory run __Slacker__:

    slacker

If all is good, you should see something like this:

    my_database (my_server)
    .....

    Finished in 0.05222 seconds
    7 examples, 0 failures

Next, check out sample file `my_project\spec\sample_1.rb` to see the BDD specification you just executed.

Also take a look at the SQL files generated in folder `my_project\debug\passed_examples`. Those are the actual scripts __Slacker__ generated and executed against your database.

Pop any of these scripts into SQL Server Management Studio and run to see the actual results received by __Slacker__.

Note that all the scripts are executed in their own transaction which is rolled back at the end.

This ensures that:

1. When __Slacker__ finishes its run, it leaves the database in the same exact state as it found it.

2. All examples (see `sample_1.rb`) are executed in isolation from each other. No example can interfere with the results of any of the other examples.