# Environments

An "environment" is a GitHub branch that is deployed to a corresponding Pantheon site. All code originates from one of two environments.

## `develop`

The Pantheon `develop` site contains code that has been deployed from the GitHub `develop` branch.

**`develop` is the staging environment for your next feature release.** Any code that is not intended to be deployed in the _next feature release_ should live in a separate environment based on `develop`.

## `master`

The Pantheon `dev/test/live` sites contain code that has been deployed from the GitHub `master` branch.

**`master` is the pipeline for code that is going live today.** Any code that is not intended to be deployed live _today_ should live in a separate environment based on `master`.


# Workflows


## Feature Development Workflow

```sh
git checkout develop
git pull 
git checkout -b my-feature
```

Commit work.

```sh
git push -u origin my-feature
```

Optionally deploy to Pantheon to new multidev named `my-feature`, cloned from Pantheon `develop`.

Open a GitHub pull request.

After it's reviewed, merge the pull request into `develop`.


## Feature Release Workflow

```sh
git checkout master
git pull 
```

"Freeze" live config - no more config changes until after this release is live!

Do [Update Live Config Workflow](#update-live-config-workflow), then come back here.

```sh
git checkout master
git merge origin/develop
git push
```

Deploy to Pantheon `dev`.

Push up to Pantheon `test`, and do a trial deploy for your new features.

Do one last quick integration test/smoke test - the purpose is to ensure the deploy will go smoothly and not break anything.

Push up to Pantheon `live`, and do the real deploy.

"Unfreeze" live config - config can be freely changed again.


## Hotfix Development Workflow

```sh
git checkout master
git pull 
git checkout -b my-hotfix
```

Commit work.

```sh
git push -u origin my-hotfix
```

Optionally deploy to Pantheon to new multidev named `my-hotfix`, cloned from Pantheon `live`.

Open a GitHub pull request.


## Hotfix Release Workflow

```sh
git checkout master
git pull
```

Do [Update Live Config Workflow](#update-live-config-workflow) (Only required if config has changed in `my-hotfix`)

```sh
git merge origin/my-hotfix
git push 

git checkout develop
git pull 
git merge origin/master
git push 
```


## Update Live Config Workflow

```sh
git checkout master
git pull 
```

Download live config (or features), and copy into your codebase.

Commit config changes.

```sh
git push 

git checkout develop
git pull 
git merge origin/master
git push 
```
