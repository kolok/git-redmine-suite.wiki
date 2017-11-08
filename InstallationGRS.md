# GRS

In your terminal, type this :

```
cd /tmp
git clone https://github.com/celogeek/git-redmine-suite.git
cd git-redmine-suite
./install.sh
```

The first time it will take a while, and press "Enter" at all question "cpanm" will ask.

Now you have to add the GRS path to your "bashrc" file :

```
export PATH=$HOME/.grs/grs/bin:$PATH
```

GRS will check update every day, and purpose you to do it. Accept it !

## Conclusion

You are now ready to setup your GRS.

 * [[Manual Setup GRS|ManualSetupGRS]]
 * [[Automatic Setup GRS|AutomaticSetupGrs]]

Note: The Automatic Setup is faster but you need to have an available profil activated.

Now, only "weborama" and "celogeek" is bundle with GRS. But the profile can be export and save on a remote server. If you are in those case, use the "automatic setup".