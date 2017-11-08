# Setup GRS

In order to start using GRS, you need to configure it.

## Manual setup

### URL and AUTH_KEY

The simply way to configure GRS is to run until it work in a git repository :

```
git redmine task pending
```

If you have no repos, just create one :

```
mkdir test-grs
cd test-grs
git init
```

The first thing to do, is to configure the URL and the authkey of your redmine instance.

```
Please configure your redmine instance :
    git config --global redmine.authkey YOUR_AUTH_KEY
    git config --global redmine.url THE_REDMINE_URL_SERVER
```

For example :
```
git config --global redmine.url https://tasks.celogeek.com
```

The AUTH_KEY can be found in your account, under API access key :

![](http://static.celogeek.com/GRS/ManualSetupGRS/APIKey.png)

### Statuses

Then run the command again :

```
git redmine task pending
```

You need to configure the steps :

```
git redmine task pending
Please configure your redmine instance :
    git config --global redmine.statuses.task.assigned ID
    git config --global redmine.statuses.task.inprogress ID
    git config --global redmine.statuses.review.assigned ID
    git config --global redmine.statuses.review.inprogress ID
    git config --global redmine.statuses.release.assigned ID
    git config --global redmine.statuses.release.finish ID

Available statuses ids :
      1 : New
      2 : In Progress
      3 : To be code reviewed
      4 : Review in progress
      7 : Reviewed
      5 : Closed
      6 : Rejected
```

What's the meaning of each statuses :

* redmine.statuses.task.assigned : the status of the task when it is assigned or ready to start
* redmine.statuses.task.inprogress : the status to set when you start a task
* redmine.statuses.review.assigned : the status to set when you finish a task
* redmine.statuses.review.inprogress : the status to set when you start a review
* redmine.statuses.release.assigned : the status to set when you finish a review and you are ready for a release
* redmine.statuses.release.finish : the status to set when you have finish a release

In my case :

```
  redmine.statuses.task.assigned = 1
  redmine.statuses.task.inprogress = 2
  redmine.statuses.review.assigned = 3
  redmine.statuses.review.inprogress = 4
  redmine.statuses.release.assigned  = 7
  redmine.statuses.release.finish = 5
```

The task pending should now work :

```
git redmine task pending
List of tasks : 

[Git Redmine Suite]
  ▸ Feature # 117 : Add evernote support    [Normal] [Celogeek San] [2013/03/27 13:09]
  ▸ Feature # 119 : be able to create a task  [Urgent] [Celogeek San] [2013/03/28 09:30]

```

### Color pending tasks

You can also configure the color :

```
  git config --global redmine.priocolor 'Immediate=1;41:Urgent=1;31:High=1;37:Normal=37:Low=34'
```

It use ansi code, just the part without the escape.

See here for more ainsi code : [[Ansi Code Color|http://pueblo.sourceforge.net/doc/manual/ansi_color_codes.html]]

### Diff URL

You can configure the diff URL, that will be happen in a note after :

 * task finish
 * review finish
 * release finish

To configure an URL :

```
#globally
git config --global redmine.diff URL
# or locally
git config redmine.diff URL
```

The URL support tokens based on your current git repository :

 * PROTO : protocol used (http, https, git), for ssh this will be empty
 * SERVER : the current url of the server
 * USER : the current user used to connect to your git if present
 * PATH: path of the repository on the remote server
 * REF_FROM : start point of your revision
 * REF_TO : end point of your revision

The REF_FROM and REF_TO is based on the "before/after" of a "finish" command.

The token need to be surounded by "~" char.

Examples :
```
#gitorious
redmine.diff                        = https://~SERVER~/~PATH~/commit/~REF_FROM~/diffs/~REF_TO~

#gitolite
redmine.diff                        = http://~SERVER~/?p=~PATH~.git;a=commitdiff;hp=~REF_FROM~;h=~REF_TO~
```

## Conclusion

You git redmine is now properly configured, you can now got to the next step and use it.