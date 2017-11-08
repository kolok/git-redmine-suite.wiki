# The reviewers' guide

This guide lead you to :

 * release tasks

## What your jobs ?

You can get the list of your "pending" release.

 * git redmine release pending

All task in all project that need to be released with the current local repositorie are shown.

You can check the changelog to know what you are about to release. You need to start a release with all the tasks you have to release.

## Start a release

To start a release with all pending release

 * git redmine release start

To start a release with all pending release and a specific version

 * git redmine release start -v 1.50

To start a release with specific task,

 * git redmine release start X Y Z

It's often usefull to start more task that it's indicated. For instance to join the parent task.

If you are sure of the list of tasks and the tasks you have to release :

 * git redmine release start -fac

No question, auto-reassign and chain finish.

Some files will automatically been updated.

 * Changes
 * dist.ini
 * VERSION

The changes file will add the tag release. If you have a dist.ini it will try to replace the line "version" inside. If you have a "VERSION" file, it will put the version inside.

## What you have to do ?

 * Check all versions file is up to date.
 * Run the tests
 * Check any thing you need to

## Finish the release

To finish you release,

 * git redmine release finish

Your devel will be update with the version. All of this will be merged into the "master". The version tag will be apply to the master branch and sent.

Then it will ask the reassignment for each task, and setup GIT_RELEASE with the current version.

To speed up the release of many task, you can use the "force" and "auto-reassign" option :

 * git redmine release finish -fa

## Abort a release

To abort a release :

 * git redmine release abort

## Hotfix

Sometime you have a release in production, and you want to do an hotfix. But more recent version has already be release and are not ready for the production.

That's the purpose of a hotfix.

### Start a hotfix

 * git redmine hotfix start -v 1.50 12345

Start a hotfix of the version 1.50 with the task 12345.

This create a branch "redmine-hotfix-1.50001-SLUG".

If this branch already exist, it create a new one with the next version :  "redmine-hotfix-1.50002-SLUG"

### Finish a hotfix

 * git redmine hotfix finish

When you finish a hotfix, it push the task to a remote branch with the same name, and tag the version "1.50001".

You can now deploy the tag "v1.50001" in production.

For example in the repository in production :

 * git fetch -p
 * git fetch --tags -p
 * git checkout tags/v1.50001 -b v1.50001

### Abort a hotfix

 * git redmine hotfix abort

## Miscellaneous

They is more in release.

 * git redmine release

This list you all the command and the shortcut