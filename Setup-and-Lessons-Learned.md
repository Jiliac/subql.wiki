# Setup
1. Clone the repo: `git clone https://github.com/Jiliac/subql.git`
1. Install `yarn` if you haven't already: `npm install -g yarn`
1. From the repo directory, Execute `yarn install`
1. Execute `yarn build`
1. Execute `yarn test`

Note: if you want to be able to periodically merge in changes from the forked repo, just add the forked repo as an origin.
1. `git remote add forked https://github.com/subquery/subql.git`
1. Fetch branches from forked origin: `git fetch forked`

Whenever you want to merge in changes from the main branch:
1. Switch over to `main` branch from `forked` repo: `git checkout main`
1. Pull down latest changes for `main`: `git pull forked`
1. Switch back to the fork branch: `git checkout algorand-extension` (or just `git checkout -` if you were previously on `algorand-extension` branch)
1. Merge in changes: `git merge main`

# Lessons Learned
1. If on windows, make sure to work inside a WSL 2 linux distro. 
