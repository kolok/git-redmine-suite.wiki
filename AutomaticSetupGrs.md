# Automatic Setup Grs

You can use one of the bulk profile to setup your Grs.

Now we have 2 profiles :

* celogeek
* weborama

## Setup with a bulk profile

```
git redmine setup global celogeek AUTH_KEY
```

This will setup in your global config file the profile for celogeek (tasks.celogeek.com).

```
git redmine setup local celogeek AUTH_KEY
```

Same as the global but only for the current git repository.

## Automatic setup with url profile

### Export profile

After the first configuration, you can export the profile and save it on a remote machine.

It will allow you to give this url to any body in your company to auto-configure the GRS on all desktop.

```
git redmine setup export
```

And the result :
```
redmine.url = https://tasks.celogeek.com
redmine.authkey = $AUTH_KEY
redmine.priocolor = Immediate=1;41:Urgent=1;31:High=1;37:Normal=37:Low=34
redmine.statuses.task.assigned = 1
redmine.statuses.task.inprogress = 2
redmine.statuses.review.assigned = 3
redmine.statuses.review.inprogress = 4
redmine.statuses.release.assigned = 7
redmine.statuses.release.finish = 5
```

Save this to a file and host it on your server.

### Using your own profile url

Then you can give the url of the profile to your developers :

```
git redmine setup global URL_OF_YOUR_PROFILE AUTH_KEY
```

It will automatically check if the profile has been update after each GRS upgrade and also every day.

### Customisation

You can also add all the git config configuration you want inside the profile.

Example :

```
redmine.url = https://tasks.celogeek.com
redmine.authkey = $AUTH_KEY
redmine.priocolor = Immediate=1;41:Urgent=1;31:High=1;37:Normal=37:Low=34
redmine.statuses.task.assigned = 1
redmine.statuses.task.inprogress = 2
redmine.statuses.review.assigned = 3
redmine.statuses.review.inprogress = 4
redmine.statuses.release.assigned = 7
redmine.statuses.release.finish = 5

alias.release redmine release
alias.hotfix redmine hotfix
alias.review redmine review
alias.task redmine task
alias.project redmine project
```
