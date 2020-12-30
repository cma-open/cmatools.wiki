The cmatools and cmascience repos can both be used to create new project repos by clicking the "Use this template" button

This allows:
- easy creation of a new project repos containing these files, directory structure and documentation
- simple editing of the template content can then kick start new development
- presence of existing setup.py files and tests may ease initial development

Once a new repo has been created there are several additional steps required, including:
- GitHub branches (TODO check presence of gh-pages)
- Find and replace repo project name
- Wiki setup and content

***

TODO - check or move this content

Initially the gh-pages branch was setup as follows, check if already present for new projects via template, or still needs to be created


## Steps to rebuild the project and repo (replicability)

### Enabling use of github pages to host documentation

Assuming the project has already been checked out locally

```console
git checkout --orphan gh-pages
```

check if any files are present in the new branch (present from previous checked out branch)
```console
ll
remove any files
git rm -rf .
```

Commit the changes to create the empty branch
``` console
git commit --allow-empty -m "root commit"
git push origin gh-pages
mkdir -p docs/build
touch .nojekyll
touch docs/build/.nojekyll
git add .nojekyll
git add docs/build/.nojekyll
git commit -m "added .nojekyll"
```


Add redirect index at root to point to the docs/build subdir
<meta http-equiv="refresh" content="0; url=https://repo.github.io/folder/index.html">
Replace the nam eof the repo


Add a deploy key 
https://github.com/settings/tokens
and create new secrect DEPLOY_TOKEN, copy above token value into new secret 











