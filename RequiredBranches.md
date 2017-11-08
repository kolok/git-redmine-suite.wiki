# Required branch for Grs

You need only 2 branches :

 * master
 * devel

All developer will automatically start from origin/devel
All review will be merged into devel
All release will be merged into devel and master

## Create a basic repository

```
mkdir MyRepos
cd MyRepos
git init
touch Changes
git add .
git commit -m 'init repos'
git remote add origin git://XXX
git push -u origin master
git push origin master:devel
git checkout devel
```

This create a repos, create the changelog, sync with the remote master and devel
