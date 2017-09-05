The steps below describe how to release version x.y.z

* Make sure that both the branch `master` and `CoCalc` contain the version you want to release.
* Update the version information in the folder `spkg`
  * Switch to the branch `master`
  * Change the version in `spkg/README.md` to x.y.z
  * Change the version in `spkg/conjecturing/package-version.txt`
  * Commit the changes
```
$ git add spkg/README.md
$ git add spkg/conjecturing/package-version.txt
$ git commit -m "Upgrading to version 0.11.1"
```
* Check out the branch `master` and tag the new version.
```
$ git checkout master
$ git tag -a x.y.z -m "Tagging version x.y.z"
```
* Check out the branch `CoCalc` and tag the new version.
```
$ git checkout master
$ git tag -a x.y.z-CoCalc -m "Tagging version x.y.z-CoCalc"
```
