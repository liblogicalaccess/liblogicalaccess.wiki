Clone liblogicalaccess-debian repository.
```shell
git clone https://github.com/islog/liblogicalaccess-debian
```

Build the package:
```shell
sudo apt-get install git-buildpackage
cd liblogicalaccess-debian

#update upstream with last verison
git checkout -b upstream
git remote add liblogicalaccess https://github.com/islog/liblogicalaccess.git
git pull liblogicalaccess develop #or change develop to master

#Tag upstream with liblogicalaccess version checkout
VERSION=`cat pom.xml  | grep "<version>" -m1 | cut -d">" -f2 | cut -d"<" -f 1 |  cut -d"-" -f 1`
git tag upstream/$VERSION -f

#rebase the master from upstream
git checkout master
git rebase upstream

#build the package
git-buildpackage --git-ignore-new
```