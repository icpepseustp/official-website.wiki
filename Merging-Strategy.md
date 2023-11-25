_This supplements information in the [contributing guidelines](https://github.com/icpepseustp/official-website/blob/main/CONTRIBUTING.md) so please make sure to read those beforehand._

Git allows for some flexible merging strategies that allow it to work on teams of all sizes and requirements. However, having a documented, firm yet sensible merging strategy will enable a much cleaner and efficient flow of contributions and, all in all, reduce the overhead for maintainers.

As such, the guidelines below should be strictly followed:

* New features, bugfixes, and maintenance commits **must** be targeted to the develop branch and **must** be merged with the `Squash and merge` option. Only critical hotfixes can be merged directly to the main branch.
* The main and develop branches must be kept in sync regularly or according to release schedules:
    * New commits from the main branch must be merged normally (via a _merge commit_) and the commit message **must** be in the format:

      ```
      merge: branch `main` to `qa` (#N)
      ```
      Where `N` is the PR number.

    * New commits from the develop branch that are to be released to production must also be merged normally with the same commit message format as above.

Note that branches that target the main and develop branches must be merged through a pull request.