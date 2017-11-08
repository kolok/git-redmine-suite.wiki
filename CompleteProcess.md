# Complete process from task to release with git and redmine

I will explain the full process from a task to the release. This will show you what happen in git and redmine for each "git redmine" command.

## git redmine task start

This command start a task.

### in git

* create local and remote branch "redmine-[TRACKER]-[TASK_ID]-[TITLE_SLUG]"
* register redmine.task.current to [TASK_ID]
* register redmine.task.[TASK_ID] with title and branch

### in redmine

* set the status of the task to "In Progress"
* set the progress to 10%
* assign the task to yourself
* setup GIT_REPOS to current remote.origin.url

## git redmine task finish

### in git

* push the local change to the remote
* tag the branch with the pull request "pr-YYYYMMDDHHMMSS-[BRANCH]

### in redmine

* assign the task to the reviewer
* set the progress to 100%
* setup GIT_PR to the pull request
* add additional comment for the developer
* set the time spent

## git redmine review start

### in git

* create local branch redmine-review-[TRACKER]-[TASK_ID]-[TITLE_SLUG]
* register redmine.review.current to [TASK_ID]
* register redmine.review.[TASK_ID] with title and branch

### in redmine

* assign the task to yourself
* set the status to "Review in progress"

## git redmine review finish

### in git

* merge the review branch in devel
* update the changelog
* delete the pr-*-redmine-*-[TASK_ID]-*

### in redmine

* remove GIT_PR
* set the status to "Reviewed"

## git redmine release start

### in git

* create local branch redmine-release-vX.XX
* register redmine.release with version and branch
* update the changelog
* update the dist.ini file if exist (perl Dist::Zilla)
* update the VERSION file if exist

### in redmine

* set the GIT_REPOS to remote.origin.url

## git redmine release finish

### in git

* merge the release branch into devel
* merge devel into master
* tag the branch with the version
* remove the local release branch

### in redmine

* set the GIT_RELEASE to the current version
* set the status to "Integrated"

## git redmine hotfix start

### in git

* create a local and remote branch "redmine-hotfix-vX.XXYYY-[TRACKER]-[TASK_ID]-[SLUG_TITLE]"
* use the tag version and create a subversion (v1.11 => v1.11001, if v1.110001 exist, create v1.110002)

### in redmine

* set the status to "In progress"
* set the progress to 10%
* set the GIT_REPOS to remote.origin.url

## git redmine hotfix finish

### in git

* update the remote branch
* tag the branch with the hotfix version
* remove the local branch only

### in redmine

* set the progress to 100%
* set the GIT_RELEASE to the hotfix version
* set the status to "Integrated"

## git redmine status -f

* report redmine status
* if task is released (GIT_RELEASE set), clear local and remote branch
