Navigate to a Slacker project's folder and run the following command:

    slacker

This will execute all *.rb specifications located in folder `./spec` and its sub-folders.

To execute only a selected specification, run the command as follows:

    slacker spec/my_spec.rb

This will execute only the examples defined in file `spec/my_spec.rb`.

You can also use wild-cards to filter files by name:

    slacker spec/my_s*.rb

To run all the specifications located in a specific folder and all its sub-folders use the following wildcard:

    slacker spec/my_special_cases/**



> See [[Slacker Tests]] for more information.