Welcome to the enduro_admin MaxMedia wiki!

Repo forked from [Gottwik/enduro_admin](https://github.com/Gottwik/enduro_admin)

# Git Usage

1. Fork the **original** [Gottwik/enduro_admin](https://github.com/Gottwik/enduro_admin) repository to **your** GitHub account.  Then clone **your** fork:

```sh
git clone git@github.com:USERNAME/enduro_admin.git
```

2. After `cd`'ing into the cloned repo, setup and fetch the `Gottwik` remote, and set the upstream for the `master` branch to the `Gottwik` `master`:

```sh
git remote add gottwik git@github.com:Gottwik/enduro_admin.git
git fetch gottwik
git branch -u gottwik/master master
```

3. Setup and fetch the `maxmedia` remote, checkout the `develop-mxm` branch from `maxmedia`:

```sh
git remote add maxmedia git@github.com:maxmedia/enduro_admin.git
git fetch maxmedia
git checkout -b develop-mxm --track maxmedia/develop-mxm
```
