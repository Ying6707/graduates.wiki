# Welcome to the CI/CD wiki!
# Pipeline overview
# Git Procedures

### Forking
First step to interact with the repository is to make a fork of it, and then clone it to a local directory.

### Keeping your fork up to date
Your fork should be kept up to date with the parent repository by fetching upstream daily. This is important so that you can fetch any fixes made by the other teams and ensures your code will work when you make a pull request. 

Use the following commands:
`git fetch --all`
`git pull upstream develop`

### Committing changes
Changes made in your local clone of the repo should be constantly committed with descriptions of the changes.

### Making a pull request
Pull requests should be made constantly and in small increments i.e. minor changes and not many major changes to the code at once. Before a pull request is made, one should fetch from upstream to make sure the repo is up to date and any relevant fixes made by other teams are included. Once this is done, the pull request should be made using the right gitmojis, your feature team and then a description of the pull request. (e.g. ✅ (Shorts-DB): Integration Tests). After this, labels must be added. This includes priority, roles, scope, status and type. Then reviewers and assignees need to be added, the reviewer should be your devops member of the team or a member of the CI/CD team. 


