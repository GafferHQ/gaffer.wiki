This page provides a brief sequential overview of the workflow for releasing a new Gaffer version.

### 1. Synchronising Branches and Version Numbers ###


- Merge everything forwards (need explanation of this).
- Update version numbers in SConstruct and Changes.md.

### 2. Making the Release ###

- When making a new major version, make the release branch _before_ releasing.
- When making a new major version, bump the major version on master immediately after making the release.
- Synchronize releases between different maintenance branches. Release the highest major version last so it appears first on GitHub.
- Make the tag for the release in the GitHub release interface. Then we are guaranteed the release will exist when CI kicks in to build and upload it.

### 3. Updating the Project Board ###

The [Work in Progress](https://github.com/GafferHQ/gaffer/projects/4) project board tracks our current work. When a PR is merged, cards are moved to the "Pending Release" column on the right hand side. After a release, we need to archive the cards that have been included in the release.

![image](https://user-images.githubusercontent.com/1133871/121914273-04eea000-cd2a-11eb-8452-afb1ba0ca105.png)

### 4. Updating the Website ###

We host the documentation for the latest version of Gaffer at https://gafferhq.org/documentation, so after each new release we need to update that site. This is performed automatically by [a GitHub Action](https://github.com/GafferHQ/documentation/blob/gh-pages/.github/workflows/update.yml) which performs daily checks for new releases and opens a PR to update the site when necessary. This PR needs to be merged by a human to update the site (for example, https://github.com/GafferHQ/documentation/pull/22).

The main website at https://gafferhq.org also needs updating so that the download links point to the latest release. [Another GitHub Action](https://github.com/GafferHQ/gafferhq.github.io/blob/master/.github/workflows/update.yml) takes care of this, creating another PR which needs to be merged by a human (for example, https://github.com/GafferHQ/gafferhq.github.io/pull/80). Note that this PR will not be made until the documentation PR above is merged, because the action checks that the documentation is live before updating the site.
