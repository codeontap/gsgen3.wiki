On the infrastructure branch, the project and account directories contain credentials and aws subdirectories.

The credentials directory holds any project wide credentials with a subdirectory per segment, named using the segment name, holding any segment specific credentials.

The aws tree holds the generated CF templates and the output of any stacks created as part of the project. Account or project level files are stored in a cf sub-directory, while segment related files are stored in a cf directory under a directory for the segment.

As with the config branch, the account directory doubles as a project directory for any shared infrastructure deployed into the account.