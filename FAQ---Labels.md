## Issue/Pull Request Custom Labels and Pull Request Review Statuses ##

The managers of the twofactorauth repo (aka the contributors) utilize both [custom labels][labels] as well as [pull request reviews][reviews] to make it easier to filter through the list of issues and pull requests (PRs).

Here's a list of pull request review statuses and how we use them:

| Status Name | Description |
|-------------------|--------------------------------------------------------------------------------------------------|
| _Review required_ | The default status, used when a PR has not been yet been approved or denied by a contributor. |
| _Changes requested_ | Used when a PR is pending changes suggested by a contributor. |
| _Approved_ | Used when a contributor has looked over the PR, and it's ready for another contributor to merge. |

Here's a list of our custom labels and how we use them:

| Label Name | Description |
|------------------------|---------------------------------------------|
| [[images/label_backlog.png]] | Used when a PR is closed (usually due to inactivity), but isn't merged. Encourages someone else to make another PR, adding/updating sites from the old one. |
| [[images/label_bountysource.png]] | Used when an issue has a bug bounty attached for finding a solution. |
| [[images/label_bug-fix.png]] | Used when an issue or PR highlights a fix to a bug. |
| [[images/label_bug.png]] | Used when an issue or PR highlights a bug. |
| [[images/label_duplicate.png]] | Used when an issue or PR is a duplicate of another issue or PR. |
| [[images/label_enhancement.png]] | Used when a PR contains enhancements to the overall design or code of the site. |
| [[images/label_inactive.png]] | Used when the owner of the PR isn't responding to comments and indicates that the PR might be closed. |
| [[images/label_international.png]] | Used when an issue or PR fits our international site support milestone. Gradually being phased-out. |
| [[images/label_invalid.png]] | Used when an issue or PR is invalid. An example of an invalid PR is when someone tries to merge `master` into `gh-pages`, rather than merging a branch on a forked repo with our `master` branch. | 
| [[images/label_merge-conflict.png]] | Used when a PR isn't up-to-date with the `master` branch, and it must be updated before merging. |
| [[images/label_new-section.png]] | Used when a PR contains sections to add to the repo. |
| [[images/label_new-site.png]] | Used when a PR contains sites to add to the repo. |
| [[images/label_please-add-update-site.png]] | Used when an issue contains a request to add or update a site within the repo, and encourages someone else to make a PR.<br>(Often used when the owner of the issue doesn't know how to create a PR.) |
| [[images/label_question.png]] | Used when an issue contains a question. |
| [[images/label_updated-site.png]] | Used when a PR contains sites already added to the repo that have been updated. |

[labels]: https://help.github.com/articles/filtering-issues-and-pull-requests-by-labels/
[reviews]: https://help.github.com/articles/about-pull-request-reviews/