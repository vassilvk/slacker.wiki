To create a new __Slacker__ project, run the following command:

    slacker_new my_project

This will create a new project directory `my_project`.

Navigate to the new project directory and modify file `database.yml` to tell __Slacker__ which database to connect to.

While in your project directory run __Slacker__:

    slacker

If all is good, you should see something like this:

    my_database (my_server)
    .....

    Finished in 0.05222 seconds
    7 examples, 0 failures

Next, check out sample file [`my_project\spec\sample_1.rb`](../blob/master/lib/slacker_new/project/spec/sample_1.rb) to see the BDD specification you just executed.

Also take a look at the SQL files generated in folder `my_project\debug\passed_examples`. Those are the actual scripts __Slacker__ generated and executed against your database.

To learn more read the [Slacker Tests Page](Slacker-Tests).