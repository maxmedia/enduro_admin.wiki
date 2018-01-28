**Note: the following steps assume your git remotes & branches are setup as instructed on the [[Git Setup]] page**

1. Update master branch:

        git checkout master
        git pull --ff-only gottwik

2. Create the branch:

    Option 1 **(best option)**: Branch from a tag.

        git checkout -b v1.0.73.mxm 1.0.73

    Option 2: Branch from master

        git checkout -b v1.0.73

3. Push the branch to maxmedia:

        git push -u maxmedia v1.0.73.mxm

4. Install the proper MaxMedia `Enduro` fork:

        npm install 'github:maxmedia/Enduro#v1.4.45.mxm' --save

5. Follow the [NPM Linking](https://github.com/maxmedia/Enduro/wiki/NPM-Linking) instructions.

6. Commit and push:

        git add package.json package-lock.json
        git commit -m 'Use maxmedia Enduro fork'
        git push

7. Apply needed [[Branch Additions]] and push.
