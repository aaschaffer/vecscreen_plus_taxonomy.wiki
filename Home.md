# **initial checkout**

vecscreen_plus_taxonomy depends on epn-options, also at github. To clone a vecscreen_plus_taxonomy repository for the first time, and get it set up:

```bash
   $ git clone https://github.com/aaschaffer/vecscreen_plus_taxonomy.git
   $ git clone https://github.com/nawrockie/epn-options.git
```

and to set up your environment:

Add the following lines to your .bashrc file, replacing PATH-TO-VECPLUS-CLONE and PATH-TO-EPN-OPTIONS-CLONE to the directories created by the git clone commands above:
```bash
export VECPLUSDIR="PATH-TO-VECPLUS-CLONE"
export EPNOPTDIR="PATH-TO-EPN-OPTIONS-CLONE"
export PERL5LIB="$EPNOPTDIR:$PERL5LIB"
export PATH="$VECPLUSDIR:$PATH"
```
Or the following lines to your .cshrc file
```bash
setenv VECPLUSDIR "PATH-TO-VECPLUS-CLONE"
setenv EPNOPTDIR "PATH-TO-EPN-OPTIONS-CLONE"
setenv PERL5LIB "$EPNOPTDIR":"$PERL5LIB"
setenv PATH "$VECPLUSDIR":"$PATH"
```

You will also need the vecscreen and srcchk executables. You can create a symlink to these executables to PATH-TO-VECPLUS-CLONE, or copy the executables into the PATH-TO-VECPLUS-CLONE directory. 

You're set up on the stable master branches for both packages. To do any development, you need to work on the `develop` branch(es), generally by creating and merging feature branches.

To switch to develop branches:
```bash
   $ cd vecscreen_plus_taxonomy
   $ git checkout develop
   $ cd ../epn-options
   $ git checkout develop
```   

For information about our git workflow, read on.

# **git workflow**

vecscreen_plus_taxonomy uses the popular git workflow that's often just called
"git flow". Go read the [2010 blog post by Vincent
Driessen](http://nvie.com/posts/a-successful-git-branching-model/)
that describes it. But we use it with the difference that 
we don't mind having feature branches on `origin`.

In what follows, first we'll give concise-ish examples of the flow for normal
development, making a release, and making a "hotfix". A summary of the
principles and rationale follows the examples. 

## **Normal development**

Generally, for any changes you make to our code, you will make on a
*feature* branch, off of `develop`. So first you create your branch:

```bash
   $ git checkout -b myfeature develop            
```

Now you work, for however long it takes. You can make commits on your
`myfeature` branch locally, and/or you can push your branch up to the
origin and commit there too, as you see fit.

When you're done, and you've tested your new feature, you merge it to
`develop` (using `--no-ff`, which makes sure a clean new commit object
gets created), and delete your feature branch:

```bash
   $ git checkout develop                     
   $ git merge --no-ff -m "Merges myfeature branch into develop" myfeature
   $ git branch -d myfeature
   $ git push origin --delete myfeature
   $ git push origin develop                  
```

### Small features: single commits can be made to `develop`

Alternatively, if you're sure your change is going to be a single
commit, you can work directly on the `develop` branch.

```bash
   $ git checkout develop                  
     # make your changes
   $ git commit
   $ git push origin develop               
```

### Big features: keeping up to date with `develop`

If your work on a feature is taking a long time (days, weeks...), and
if the `develop` trunk is accumulating changes you want, you might
want to periodically merge them in:

```bash 
   $ git checkout myfeature
   $ git merge --no-ff -m "Merges develop branch into myfeature branch" develop           
```

________________________________________________________________
## **Making a release**

To make a release, you're going to make a *release branch* of the
code, and of the epn-options repo if you made changes there as well.
You assign appropriate version numbers to each, test and
stabilize. When everything is ready, you merge to `master` and tag
that commit with the version number; then you also merge back to
`develop`, and delete the release branch.

For example, here's the git flow for a vecscreen_plus_taxonomy release, depending on
epn-options. Suppose vecscreen_plus_taxonomy is currently at 0.03, and epn-options is currently at
0.02. Suppose we decide this release will be vecscreen_plus_taxonomy 0.1, and it does not
depend on any new features in epn-options, so we can use the last stable epn-options release as it is (this will be the head of the master epn-options git repo, which is what you should be using unless you made changes in epn-options). To proceed we first go over to epn-options and just make a tag: 

```bash
   $ cd epn-options
   $ git checkout master
   $ git tag -a -m "Tags epn-options 0.02 for vecscreen_plus_taxonomy-0.1 release" vecscreen_plus_taxonomy-0.1
   $ git push origin vecscreen_plus_taxonomy-0.1
```

then go over and make a new release from vecscreen_plus_taxonomy's `develop` branch:

```bash 
   $ cd vecscreen_plus_taxonomy
   $ git checkout develop # only necessary if you're not already on develop
   $ git checkout -b release-0.1 develop
     # change version numbers to 0.1 in README
     # Go through entire README and make sure that test-scripts.pl works and 
     # any sample runs work.
   $ git commit -a -m "Version number bumped to 0.1"
     # do and commit any other work needed to test/stabilize vecscreen_plus_taxonomy release.
```
When you're finished merge the vecscreen_plus_taxonomy release branch as follows:

```bash 
   $ git checkout master
   $ git merge --no-ff -m "Merges release-0.1 branch into master" release-0.1
   $ git tag -a -m "Tags 0.1 release" 0.1
   $ git push origin 0.1
      # Now merge release branch back to develop...
   $ git checkout develop
   $ git merge --no-ff -m "Merges release-0.1 branch into develop" release-0.1
   $ git push
   $ git branch -d release-0.1
   $ git push origin --delete release-0.1
```

Alternatively, what if our new release depends on some new features in epn-options. In this case, we need to make a new epn-options 0.03 release:

```bash
   $ cd epn-options
   $ git checkout develop # only necessary if you're not already on develop
   $ git checkout -b release-0.03 develop
     # change version number to 0.03 at one place at top of each README and 
     # epn-options.pm. Update date in README.
   $ git commit -a -m "Version number bumped to 0.03"
     # do and commit any other work needed to test/stabilize epn-options release
```
then go over and make the vecscreen_plus_taxonomy release as explained above in the example that bundled stable epn-options 0.02.

When the release is ready we need to merge the epn-options release branch:
 
```bash 
   $ cd epn-options
   $ git checkout master
   $ git merge --no-ff -m "Merges release-0.03 branch into master" release-0.03
   $ git tag -a -m "Tags epn-options 0.03 release"
   $ git push origin 0.03
   $ git tag -a -m "Tags epn-options 0.03 for vecscreen_plus_taxonomy-0.1 release" vecscreen_plus_taxonomy-0.1  # This records that vecscreen_plus_taxonomy-0.1 depends on epn-options 0.03
   $ git push origin vecscreen_plus_taxonomy-0.1
       # Now merge release branch back to develop...
   $ git checkout develop
   $ git merge --no-ff -m "Merges release-0.03 branch into develop" release-0.03
   $ git push
   $ git branch -d release-0.03
   $ git push origin --delete release-0.03
```

and finally, we do the same pattern on vecscreen_plus_taxonomy itself (see above 'When you're finished merge the vecscreen_plus_taxonomy release branch as follows')

Dependencies always have a tag for their own release (epn-options 0.02), and may have additional tags for packages that depend on them (vecscreen_plus_taxonomy 0.1 bundles epn-options 0.02? Then there's a vecscreen_plus_taxonomy-0.1 tag pointing to that epn-options commit object).
________________________________________________________________
## **Fixing bugs: "hotfix" branches**

If you need to fix a critical bug and make a new release immediately,
you create a `hotfix` release with an updated version number, and the
hotfix release is named accordingly: for example, if we screwed up
vecscreen_plus_taxonomy 0.03, `hotfix-0.04` is the updated 0.04 release.

A hotfix branch comes off `master`, but otherwise is much like a
release branch.

```bash 
   $ cd vecscreen_plus_taxonomy
   $ git checkout -b hotfix-0.04 master                 
     # change version numbers to 0.04 in README
     # Go through entire README and make sure that test-scripts.pl works and 
     # any sample runs work.
   $ git commit -a -m "Version number bumped to 0.04"
```

Now you fix the bug(s), in one or more commits. When you're done, the
finishing procedure is just like a release:

```bash 
    $ git checkout master              
    $ git merge --no-ff -m "Merges hotfix-0.04 branch into master" hotfix-0.04
    $ git push
    $ git tag -a -m "Tags 0.04 release" 0.04
    $ git push origin 0.04
    $ git checkout develop              
    $ git merge --no-ff -m "Merges hotfix-0.04 branch into develop" hotfix-0.04
    $ git push
    $ git branch -d hotfix-0.04
```

And make a tag in epn-options:

```bash
   $ cd epn-options
   $ git checkout master
   $ git tag -a -m "Tags epn-options-0.02 for vecscreen_plus_taxonomy-0.04 release" vecscreen_plus_taxonomy-0.04
   $ git push origin vecscreen_plus_taxonomy-0.04
```

________________________________________________________________
________________________________________________________________
## **Summary of main principles**

There are two long-lived vecscreen_plus_taxonomy branches: `origin/master`, and `origin/develop`. All other branches
have limited lifetimes.

`master` is stable.  Every commit object on `master` is a tagged
release, and vice versa.

`develop` is for ongoing development destined to be in the next
release. `develop` should be in a _close-to-release_ state. Another
package (e.g. vecscreen_plus_taxonomy) may need to create a release of a downstream
dependency (e.g. epn-options) at short notice. Therefore, commit objects on
`develop` are either small features in a single commit, or a merge of
a finished feature branch.

We make a *feature branch* off `develop` for any nontrivial new work --
anything that you aren't sure will be a single commit on `develop`. A
feature branch:
 * comes from `develop`
 * is named anything informative (except `master`, `develop`, `hotfix-*` or `release-*`)
 * is merged back to `develop` (and deleted) when you're done
 * is deleted once merged

We make a *release branch* off `develop` when we're making a release.
A release branch:
 * comes from `develop`
 * is named `release-<version>`, such as `release-1.2`
 * first commit on the hotfix branch consists of bumping version/date/copyright
 * is merged to `master` when you're done, and that new commit gets
   tagged as a release
 * is then merged back to `develop` too
 * is deleted once merged

We make a *hotfix branch* off `master` for a critical immediate fix to
the current release. A hotfix branch:
 * comes from `master`
 * is named `hotfix-<version>`, such as `hotfix-1.2.1`
 * first commit on the hotfix branch consists of bumping version/date/copyright
 * is merged back to `master` when you're done, and that new commit
   object gets tagged as a release.
 * is then merged back to `develop` too
 * is deleted once merged
