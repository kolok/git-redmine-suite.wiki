# Installation Redmine with GRS support

First of all, you need to have a full installation of Redmine. The latest version is better.

Follow the official guide for that : [[Redmine Install|http://www.redmine.org/projects/redmine/wiki/RedmineInstall]]

## Patch for GRS

When you have a workable redmine installation, you need to patch the API.

Go to you redmine root directory, and run this :

```
curl https://raw.github.com/celogeek/git-redmine-suite/master/grs.patch | patch -p1
touch tmp/restart.txt
```

This will add the missing part GRS need from the API. It avoid running too much request.

## Setup your project to activate GRS

### Setup a default time tracking

The time tracking from GRS will only use the default one. You need setup the default value for this.

 * Go to Administration > Enumeration
 * Select in the "Activities (time tracking)" the one you want to setup has default
 * Edit it and check "Default value"

![TimeTrackingDefaultValue](http://static.celogeek.com/GRS/InstallationRedmineWithGrsSupport/TimeTrackingDefaultValue.png)

### Create the Custom Fields

Your projects need 3 Custom Fields to be able to work with GRS. It will use it to save the state of the task.

* GIT_REPOS : save the remote.origin.url of your repos
* GIT_PR : save the pull request when you finish a task. It will be used by the review.
* GIT_RELEASE: save the release version of the task. It will be used by the release.

You need to keep the capitalize, and like this, otherwise GRS will not find it.

You have to add it thought administration :

![GIT_REPOS](http://static.celogeek.com/GRS/InstallationRedmineWithGrsSupport/GIT_REPOS.png)
![GIT_PR](http://static.celogeek.com/GRS/InstallationRedmineWithGrsSupport/GIT_PR.png)
![GIT_RELEASE](http://static.celogeek.com/GRS/InstallationRedmineWithGrsSupport/GIT_RELEASE.png)

You can select to activate the Custom Fields for some tracker only, and also for all projects if you want. 

Using it for all projects will speed up the "review/release pending" operation. The redmine API give you all tasks when the case is not check, then I filter it afterwards.

### Add the custom fields to your project(s)

You need now to activate the project you want to link to git thought GRS.

Open your project Settings, and check the 3 Custom Fields.

![ProjectSettings](http://static.celogeek.com/GRS/InstallationRedmineWithGrsSupport/ProjectSettings.png)

## Ready to install GRS on your desktop

Your redmine is now fully configured, you can now install GRS on the desktops.

Go to [[Installation of GRS on the desktop|InstallationGrsOnDesktop]]