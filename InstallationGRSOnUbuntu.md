# Installation GRS on Ubuntu

I have test it with Ubuntu 12.10, but older version should be also fine.

## Prerequis

You will need some packages :

* git 1.8
* lib for ssl

## Install packages

Open a terminal, and follow these instructions.

Install ppa installer :

```
sudo apt-get install python-software-properties software-properties-common
```

Add the ppa package for git :

```
sudo apt-add-repository ppa:git-core/ppa
sudo apt-get update
```

Now install git and libs :

```
sudo apt-get install build-essential git libcurl4-openssl-dev libxml2-dev libexpat1-dev libssl-dev
```

You are now ready to install GRS.

[[Installation GRS|InstallationGRS]]

## ScreenCast

To show you the full process, here my screencast :

[[https://youtu.be/T2rOT9KBr8o]]

