This page describes the various steps to prepare and create a new release of the application. A new release consists of merging changes into the `main` branch, creating a new `git tag` and creating a new [GitHub Release](https://docs.github.com/en/repositories/releasing-projects-on-github/managing-releases-in-a-repository). The flow will also automatically trigger a build of a corresponding Docker image on DockerHub.

## Step 1: Merging into the main branch

All development happens on the `dev` branch. Releases are created from the `main` branch. It is assumed that the `main` branch is stable / never breaking. As our development practices as well as the overall architecture evolves and settles, adding automated tests will help ensure this.

When the team has asserted that a release is due and the development branch is stable enough:

```bash
git checkout dev
git pull origin dev
git checkout main
git pull origin main
git merge dev
```

## Step 2: adding & pushing a git tag

We adhere to [semantic versioning](https://semver.org/) in a pragmatic fashion. Releases are tagged according to the scheme `vXX.YY.ZZ` where XX is a Major version (incompatible), YY is a Minor version (backward compatible) and ZZ is a Patch version (bug versions). 

```bash
git fetch
git tag v1.00.12
git push --tags
git push origin main
```

Pushing a commit or git tag will trigger the build process on DockerHub, creating a new Docker image for the corresponding branch or tag.

## Step 3: creating a new release

Follow the steps in [managing releases in a repository](https://docs.github.com/en/repositories/releasing-projects-on-github/managing-releases-in-a-repository) to create a new release in GitHub.

Take care to add release notes. This - preferably - is a bullet list of notable changes compared to the previous versions. Refer to (closed) issues if possible. If relevant, refer to individual commits but try to avoid this as the release notes are meant for an audience beyond the development team.