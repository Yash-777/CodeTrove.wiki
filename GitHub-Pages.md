
https://github.com/Yash-777/CodeTrove/settings/pages

----

#### GitHub Pages

GitHub Pages is designed to host your personal, organization, or project pages from a GitHub repository.

**Build and deployment**  

<details><summary>Source (<b>Deploy from a branch</b> [Classic Pages experience])</summary>

----

Branch
Your GitHub Pages site is currently being built from the main branch. [Learn more about configuring the publishing source for your site](https://docs.github.com/articles/configuring-a-publishing-source-for-github-pages/).

----

</details>

<details><summary>Source (<b>GitHub Actions</b> [Best for using frameworks and customizing your build process])</summary>

----

Use a suggested workflow, [browse all workflows](https://github.com/Yash-777/CodeTrove/actions/new), or [create your own](https://github.com/Yash-777/CodeTrove/new/main?filename=.github%2Fworkflows%2F&workflow_template=ci%2Fblank).

```
# This is a basic workflow to help you get started with Actions

name: CI

# Controls when the workflow will run
on:
  # Triggers the workflow on push or pull request events but only for the "main" branch
  push:
    branches: [ "main" ]
  pull_request:
    branches: [ "main" ]

  # Allows you to run this workflow manually from the Actions tab
  workflow_dispatch:

# A workflow run is made up of one or more jobs that can run sequentially or in parallel
jobs:
  # This workflow contains a single job called "build"
  build:
    # The type of runner that the job will run on
    runs-on: ubuntu-latest

    # Steps represent a sequence of tasks that will be executed as part of the job
    steps:
      # Checks-out your repository under $GITHUB_WORKSPACE, so your job can access it
      - uses: actions/checkout@v4

      # Runs a single command using the runners shell
      - name: Run a one-line script
        run: echo Hello, world!

      # Runs a set of commands using the runners shell
      - name: Run a multi-line script
        run: |
          echo Add other actions to build,
          echo test, and deploy your project.
```

----

</details>