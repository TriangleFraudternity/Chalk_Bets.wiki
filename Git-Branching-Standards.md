![git_flow](https://github.com/TriangleFraudternity/Chalk_Bets/assets/10226719/2774ab02-96c8-4859-aa7d-d709ff997bf4)

## Explanation

### Main Branches

There are two branches which should exist indefinitely throughout development: `master` and `develop`.

- All commits made to `master` should be considered individual releases and should be tagged as such. The `HEAD` (latest commit) of `master` should constitute code that is in a *production-ready* state. 

- The `develop` branch holds all delivered development changes, and its `HEAD` constitutes the latest development changes. When a new commit to `master` is made, it gets merged by into `develop` so that development can stay in sync with the latest releases.

### Supporting Branches

Supporting branches aid in parallel development, ease in tracking features, prepare for production releases, and to assist in quickly fixing live production problems. Unlike the main branches, these do not have an indefinite lifetime and may be created, deleted or merged away. There are 3 types of supporting branches:

- **Feature branches** - these branch off of `develop` and must be eventually merged back into `develop`. As its name suggests, these contain code changes relating to individual features.
- **Release branches** - these branch off of `develop` and will eventually get merged into `master`, becoming a new release. Release branches allow for minor bug fixes and for preparation of meta-data prior to release.
- **Hotfix branches** - these branch off of `master` and will eventually get merged back into `master`. Hotfix branches arise from the need to act immediately upon an undesired state of production code. These are made separate from release and feature branches so that regular development can continue while production fixes are made.

### Branching and Merging Etiquette

#### Branch naming conventions

For feature branches, or branches that correspond to issues, name your branch in the pattern `[number of your issue]-[your last name / github name]`

For hotfix and release branches name them `hotfix-[app version]` and `release-[app version]`, respectively.

#### Merging conventions

- Commits made to `master` and `develop` require an approved PR.
- In the event that a PR is blocked due to a merge conflict, and GitHub's auto fix cannot remedy it, it the responsibility of the person who raised the PR to resolve conflicts.
- Delete supporting branches after merging.


- Source: https://nvie.com/posts/a-successful-git-branching-model/