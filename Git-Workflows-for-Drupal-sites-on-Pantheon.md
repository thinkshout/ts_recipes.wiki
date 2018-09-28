# Environments

An "environment" is a GitHub branch that is deployed to a corresponding Pantheon site. All code originates from one of two environments.

## `develop`

The Pantheon `develop` site contains code that has been deployed from the GitHub `develop` branch.

**`develop` is the staging environment for your next feature release.** Any code that is not intended to be deployed in the _next feature release_ should live in a separate environment based on `develop`.

## `master`

The Pantheon `dev/test/live` sites contain code that has been deployed from the GitHub `master` branch.

**`master` is the pipeline for code that is going live today.** Any code that is not intended to be deployed live _today_ should live in a separate environment based on `master`.


# Workflows


## Feature Development

Write code for a future release. Push it to a new multidev for review, or integrate it into the `develop` environment.

```sh
git checkout develop
git pull 
git checkout -b my-feature
```

* Write code, and make commits.

```sh
git push -u origin my-feature
```

* (Optional) Deploy to Pantheon to new multidev named `my-feature`, cloned from Pantheon `develop`.

* Open a GitHub pull request.

* When the code is ready, merge into `develop` and deploy to Pantheon `develop`.


## Feature Release

Deploy a group of code changes live.

```sh
git checkout master
git pull 
```

* "Freeze" live config - no more config changes until after this release is live!

* Do the [Update Live Config](#update-live-config) workflow before you merge any code, then come back here.

```sh
git checkout master
git merge origin/develop
git push
```

* Deploy to Pantheon `dev`.

* Push up to Pantheon `test`, and do a trial deploy for your new features.

* Do one last quick integration test/smoke test - the purpose is to ensure the real deploy will go smoothly and not break the live site.

* Push up to Pantheon `live`, and do the real deploy.

* "Unfreeze" live config - config can be freely changed again.


## Hotfix Development

Write code for immediate release. Push it to a new multidev for review, or directly to the `master` environment.

```sh
git checkout master
git pull 
git checkout -b my-hotfix
```

* Write code, and make commits.

```sh
git push -u origin my-hotfix
```

* (Optional) Deploy to Pantheon to new multidev named `my-hotfix`, cloned from Pantheon `live`.

* Open a GitHub pull request.


## Hotfix Release

Deploy an urgent code change live, then integrate it back into the `develop` environment.

```sh
git checkout master
git pull
```

* Do the [Update Live Config](#update-live-config) workflow before you merge any code. (Required if config has changed in `my-hotfix`, otherwise optional!)

```sh
git merge origin/my-hotfix
git push 

git checkout develop
git pull 
git merge origin/master
git push 
```


## Update Live Config

Export a fresh copy of live config (or features) into the `master` environment, then integrate it back into the `develop` environment.

The Update Live Config workflow is essentially the "Hotfix" workflow, where the only code changes made are to bring config files on `master` up to date with live. You can run this process any time (on an "as needed" basis), as long as the `master` branch does not have any other releases queued up for live deployment!

```sh
git checkout master
git pull 
```

* Download live config (or features), and copy into your codebase.

* Commit config changes.

```sh
git push 

git checkout develop
git pull 
git merge origin/master
git push 
```


## Update Feature Branch

Bring a feature up to date with the latest from the `develop` environment.

```sh
git checkout my-feature
git pull 
git merge origin/develop
git push 
```
