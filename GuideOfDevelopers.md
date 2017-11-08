# The developers' guide

This guide lead you to :

 * manage your tasks

## What your jobs ?

You can get the list of your "pending" tasks.

 * git redmine task pending

All tasks in all project assigned to you are shown. Pick one of then.

You can also focus to a group of task with the parent id of the tasks :

 * git redmine task pending PARENT_TASK_ID

## Start a task

To start a task, 

 * git redmine task start XXX

The XXX is the number of the task. It will create a branch locally and remotely. Your redmine will change from "assigned" to "in progress"
and setup GIT_REPOS to the current local git repository url.

To avoid questions, you can use the "-f" option :

 * git redmine task start -f XXX

## Start a subtask

If the task involved multiple repositories, indicate that the task is a parent task, and it will create a start a subtask for you :

 * git redmine task start -p XXX

## Common management

### Commit

You can commit as usual, then just push.

 * git push

It will push on the remote branch your current local development.

### Update from origin/devel

To update your local branch,

 * git fetch -ap
 * git fetch tags -p
 * git rebase origin/devel
 * git push -f

## Finish your task

When you have finish your task, ensure your branch are up to date, then

 * git redmine task finish

It will ask you to choose a reviewer. It will reassign the task and set GIT_PR with your pull request.

You can speed up the finish by using the available command option :

 * git redmine task finish -f -t 1.5 -a -n

This will finish the task without question (-f), set "1.5" to the time spent (-t 1.5), auto-reassigned the task to the previous answer you have made on the project (-a), without any additional message for the reviewer (-n).

## Check your task status

Every task you have start, will be available for the status. You can see the progress of them, if it is release, or if you need to rework on it. You can also see if the review is in progress. If it is integrated.

 * git redmine task status

If the task has been released, it will automatically ask you to clear it.

You can also clear it automatically :

 * git redmine task status -f

## Manually clear a task

When the task is released or integrated, you can clear it. It will remove the local branch, clear your git config and remove the remote branch.

 * git redmine task clear XXX

## Miscellaneous

They is more in task.

 * git redmine task

This list you all the command and the shortcut