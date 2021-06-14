## Build Debian packages from backports branch

```
$ git checkout debian/buster-backports/inspire-wcs
$ debuild -b -us -uc
```

## Add patch commits to the backports branch

```
$ git checkout debian/buster-backports/inspire-wcs
$ export DEBFULLNAME="Your Full Name"
$ export DEBEMAIL="you@example.org"
$ git cherry-pick [patch commit ID(s)]
$ dch --bpo ""
$ git commit -a -m "Release patch version 7.6.2-inspire-p3" [replace version numbers appropriately]
$ git push origin debian/buster-backports/inspire-wcs
```

