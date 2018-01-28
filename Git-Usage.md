1. Fork the **original** [Gottwik/enduro_admin](https://github.com/Gottwik/enduro_admin) repository (i.e. not the [MaxMedia/enduro_admin](https://github.com/maxmedia/enduro_admin) fork) to **your** GitHub account.

2. Clone **your** fork:

        git clone git@github.com:USERNAME/enduro_admin.git

3. From your local `enduro_admin` clone, add and fetch the `Gottwik` remote:

        git remote add gottwik git@github.com:Gottwik/enduro_admin.git
        git fetch gottwik

4. Set the upstream for the `master` branch to [Gottwik/master](https://github.com/Gottwik/enduro_admin/tree/master):

        git branch -u gottwik/master master

5. Add and fetch the `maxmedia` remote:

        git remote add maxmedia git@github.com:maxmedia/enduro_admin.git
        git fetch maxmedia

6. Checkout [maxmedia/develop-mxm](https://github.com/maxmedia/enduro_admin/tree/develop-mxm).

        git checkout -b develop-mxm --track maxmedia/develop-mxm