This repository is a cleaned up mirror of the [official repository](https://gitlab.dune-project.org/extensions/dune-alugrid), since that one contained files larger than 100MB.
The clean up was acchieved by
```bash
git clone --mirror https://gitlab.dune-project.org/extensions/dune-alugrid.git
wget http://repo1.maven.org/maven2/com/madgag/bfg/1.12.15/bfg-1.12.15.jar
java -jar bfg-1.12.15.jar --strip-blobs-bigger-than 90M dune-alugrid
cd dune-alugrid.git
git reflog expire --expire=now --all && git gc --prune=now --aggressive
git remote add github https://github.com/dune-mirrors/dune-alugrid.git
git push --mirror github
```