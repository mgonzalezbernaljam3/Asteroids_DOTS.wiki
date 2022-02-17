# Contributing

To contribute to the development of this game please abide by these rules.

## Branches

We have 2 main branches setup.

- develop (our active development branch)
- main (our release candidate branch)

## Run gitflow

We are using gitflow to handle the creation of new branches.

Please note we are now using `main` for production releases.

`git flow init`

## Creating branches

Please create a branch using the following naming convention.

`git flow feature start asteroids-dots`

To breakdown the branch name: `[ref-task]-[lowercase-description]`

## Using Pull Requests on Github

- Developers will need to create Pull requests from their branches to be approved by the Lead Developer.
- When your feature branch is ready, create a PR on Github into `develop`.
- A lead developer will review the code, check for any merge conflicts and either approve or ask for additional changes to be made before merging.