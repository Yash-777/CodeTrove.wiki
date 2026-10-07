
GitHub Pages: https://github.com/Yash-777/CodeTrove/settings/pages

https://github.com/Yash-777/CodeTrove/deployments/github-pages

https://yash-777.github.io/CodeTrove/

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


----

Use a suggested workflow, [browse all workflows](https://github.com/Yash-777/CodeTrove/actions/new), or [create your own](https://github.com/Yash-777/CodeTrove/new/main?filename=.github%2Fworkflows%2F&workflow_template=ci%2Fblank).

```bash
git -c diff.mnemonicprefix=false -c core.quotepath=false --no-optional-locks push -v origin feat/modular-react-static-ghpages:feat/modular-react-static-ghpages
POST git-receive-pack (10539 bytes)
Pushing to https://github.com/Yash-777/CodeTrove.git
To https://github.com/Yash-777/CodeTrove.git
 ! [remote rejected]   feat/modular-react-static-ghpages -> feat/modular-react-static-ghpages (refusing to allow an OAuth App to create or update workflow `.github/workflows/deploy-ghpages.yml` without `workflow` scope)
error: failed to push some refs to 'https://github.com/Yash-777/CodeTrove.git'
```

From [Copilot chat](https://github.com/copilot/share/00704192-0100-80d3-8141-124884cc69cc): used Option 3: Remove Workflow File (Temporary)
If you don't want to regenerate token right now:

Delete `.github/workflows/deploy-ghpages.yml` locally
Push without it:
```bash
git add .
git commit -m "feat: modular react static ghpages"
git push origin feat/modular-react-static-ghpages
```
Then manually create the workflow in GitHub UI:
 * Go to Actions tab - https://github.com/Yash-777/CodeTrove/actions
 * New Workflow → Set up yourself
 * Paste the YAML content

<details><summary>workflow file</summary>

https://github.com/Yash-777/CodeTrove/tree/feat/modular-react-static-ghpages/.github/workflows

```yml
name: Deploy CodeTrove to GitHub Pages

on:
  push:
    branches:
      - feat/modular-react-static-ghpages
  pull_request:
    branches:
      - feat/modular-react-static-ghpages

  workflow_dispatch:

permissions:
  contents: read
  pages: write
  id-token: write

concurrency:
  group: pages
  cancel-in-progress: true

jobs:
  build:
    name: Build
    runs-on: ubuntu-latest
    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: npm

      - name: Install dependencies
        run: npm install

      - name: Build for GitHub Pages
        run: npm run build:ghpages

      - name: Upload Pages artifact
        uses: actions/upload-pages-artifact@v3
        with:
          path: ./dist

  deploy:
    name: Deploy
    if: github.event_name == 'push' && github.ref == 'refs/heads/feat/modular-react-static-ghpages'
    needs: build
    runs-on: ubuntu-latest
    environment:
      name: github-pages
      url: ${{ steps.deployment.outputs.page_url }}
    steps:
      - name: Deploy to GitHub Pages
        id: deployment
        uses: actions/deploy-pages@v4
```

</details>

---

https://chatgpt.com/share/6ac555fe-7cd4-83ec-928b-193dcf7f1728

---

Build failed on step `Setup Node.js`: https://github.com/Yash-777/CodeTrove/actions/runs/37520827381/job/112465474798

```
Run actions/setup-node@v4
Attempting to download 20...
(node:2308) [DEP0040] DeprecationWarning: The `punycode` module is deprecated. Please use a userland alternative instead.
(Use `node --trace-deprecation ...` to show where the warning was created)
Acquiring 20.20.2 - x64 from https://github.com/actions/node-versions/releases/download/20.20.2-23521894959/node-20.20.2-linux-x64.tar.gz
Extracting ...
/usr/bin/tar xz --strip 1 --warning=no-unknown-keyword --overwrite -C /home/runner/work/_temp/0277989e-eb5f-4311-8d28-763e1cadb482 -f /home/runner/work/_temp/757a7468-27b4-4a5f-b9fe-b53177d1143b
Adding to the cache ...
Environment details
/opt/hostedtoolcache/node/20.20.2/x64/bin/npm config get cache
/home/runner/.npm
Error: Dependencies lock file is not found in /home/runner/work/CodeTrove/CodeTrove. Supported file patterns: package-lock.json,npm-shrinkwrap.json,yarn.lock
```

Deployment fail with Actions: https://github.com/Yash-777/CodeTrove/actions/runs/37522179570/job/112470310995

```
Branch "feat/modular-react-static-ghpages" is not allowed to deploy to github-pages due to environment protection rules.
--
The deployment was rejected or didn't satisfy other protection rules.
```

The important error is:

Branch "feat/modular-react-static-ghpages" is not allowed to deploy to github-pages
due to environment protection rules.

Your workflow uses the standard:
```
environment:
  name: github-pages
  url: ${{ steps.deployment.outputs.page_url }}
```
So GitHub is checking whether `feat/modular-react-static-ghpages` is allowed to deploy to the github-pages environment.

Fix — allow your feature branch

Go to your repository:

GitHub → CodeTrove → Settings → Environments `https://github.com/Yash-777/CodeTrove/settings/environments`

Open:

github-pages

Look for:

Deployment branches and tags

You'll likely see something similar to:

Selected branches and tags
```
    main
```
Change it to either:

Option A — Recommended for now

Add: `feat/modular-react-static-ghpages`

So it becomes:

Deployment branches and tags
```
✓ main
✓ feat/modular-react-static-ghpages
```
Then save the environment settings.


<img width="1722" height="870" alt="image" src="https://github.com/user-attachments/assets/f579270c-ca10-4b5e-a0b0-e18c2e2a668a" />

<img width="1722" height="800" alt="image" src="https://github.com/user-attachments/assets/1f9d2a91-4bcd-424e-b6c4-9c465624c83a" />

Deployment branch rule "feat/modular-react-static-ghpages" updated successfully.

<img width="1598" height="950" alt="image" src="https://github.com/user-attachments/assets/b02bb92c-17b9-4b13-b98f-9dd8f6122d93" />

---

<img width="1591" height="940" alt="image" src="https://github.com/user-attachments/assets/3a1e8365-b53e-4ed2-a25d-50d32445a58a" />

<img width="1602" height="900" alt="image" src="https://github.com/user-attachments/assets/3ea026e4-c6f8-454c-9bd1-d97798d8d641" />

<img width="1915" height="573" alt="image" src="https://github.com/user-attachments/assets/6e1d2b20-53b3-411e-86be-8f5c062f8763" />

<img width="1915" height="622" alt="image" src="https://github.com/user-attachments/assets/c577bafc-ce9c-412b-b5e2-f84cd3011c7f" />

<img width="1912" height="817" alt="image" src="https://github.com/user-attachments/assets/4df2d171-7681-4eba-8bdd-c12d807c46f4" />
