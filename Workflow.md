# Workflow

[Project board](https://github.com/Notecraft/note-craft/projects/1)

Suggest we move over to a [Gitflow](https://datasift.github.io/gitflow/IntroducingGitFlow.html) inspired workflow.(To be discussed)

Any new feature ideas or bug fixes get added as a note in the Backlog column of the project.

Once every 2 weeks we will meet over online to discuss items in the Backlog.
Items we think should be worked on for the next Release will be converted into issues and placed in the "To Do" column.

Please create a PR for your code changes using the Projects Pull Request Template.

Once the code has been approved then you may merge into master.After that is complete the project board is setup to automatically move the ticket to the "Done" column.

At the end of the 2 weeks we can create and publish a Release, please include all the descriptions from tickets in the "Done" column in the Release notes.(Please use semantic versioning).

When the Release is published, then the github actions CD will automatically deploy to Heroku.

When a Release is deployed then we move all the tickets in the "Done" column into the "Released" column and repeat the process for the next 2 weeks.