# Setup permissions on Git server

If you have a git remote server with permission management on repositories, like "gitolite", you need at least this setup :

* master - release branch
* devel  - where all integration goes
* redmine-* - all synchronized task (task and hotfix)
* pr-* - all the pull request receive when a task is finished

Developers should have the right to push redmine-* and pr-*.

Reviewer should have the right to read redmine-* (and write on it), push to devel and remove the pr-*.

Integrator should have the right to merge devel into master and create a tag 'vVERSION' on each release.