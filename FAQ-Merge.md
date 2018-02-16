## The life of a commit to twofactorauth

These are the different steps for sites added to our list:

1. PR is made (against the `master` branch)
2. Questions are asked by the collaborators. Often about the relevance of the site or possible errors in your commits.
3. 1 collaborator approves the Pull Request. This means that he/she requests that another collaborator verifies that everything looks good.
4. The other collaborator merges your PR (into the `master` branch).
5. One of the [core-team members][core] looks at all recent commits and verifies that everything looks good before they merge to the `gh-pages` branch, which updates the site. This normally happens about once a month but depends on how busy the core team is.
6. Your site is added! :smiley: 

The list of changes awaiting deployment can be seen [here][changes].

_Twofactorauth is run by volunteers who do this in their spare time. Please have patience with this process._

[core]: https://github.com/orgs/2factorauth/people
[changes]: https://github.com/2factorauth/twofactorauth/compare/gh-pages...master