For releasing we follow the standard [Git Flow](https://nvie.com/posts/a-successful-git-branching-model/) method of branching.

# Building and Distributing

Our CI takes care of building SimplyE and Open eBooks and pushing them to both Firebase and -- for release builds -- TestFlight. There are still a few manual steps and assumptions we need to consider though.

As an example, let's assume we're releasing version `SimplyE 3.6.0`. For Open eBooks, an identical flow applies: just replace "SimplyE" with "Open eBooks".

1. Clone the [official Simplified-iOS repo](https://github.com/NYPL-Simplified/Simplified-iOS/)
2. For a regular release, checkout `develop`, per Git Flow.
    - For a hotfix release, checkout `master` instead (also per Git Flow)
3. Create a new release branch, e.g. `git checkout -b release/[simplye|openebooks]/3.6.0` if not present already. Push the branch upstream. Since we did not increase the build number, the version check step in the main [GitHub Action "SE / OE build" workflow](https://github.com/NYPL-Simplified/Simplified-iOS/actions/workflows/archive-and-upload.yml) should abort the actual build.
4. Verify the build number is correct and not present already on [the iOS-Binaries repo](https://github.com/NYPL-Simplified/iOS-binaries). If so, bump the build number in a new commit on the release branch and push that upstream.
5. This should now trigger the same workflow but this time the version check step should pass, and the [action](https://github.com/NYPL-Simplified/Simplified-iOS/actions) should kick off an actual build. Verify that this happens.
6. In order for our CI to upload a build to TestFlight, it needs a valid Apple login session. Since this login session expires after 1 month, it might be a good idea to [refresh it](https://github.com/NYPL-Simplified/Simplified/wiki/iOS-CI-CD#ci-apple-2-factor-authentication-and-fastlane) if it has been that long.
7. Once the build completes (this may take 30+ minutes) you should be able to see it on Firebase and TestFlight.
8. For TestFlight builds:
    - Add [internal release notes](https://docs.google.com/document/d/16d0qFhI0jekywtyTrSeydgqNUWvJOB0KMpRlkCqToGI/edit) and submit the build to Apple for **Beta Review**. This is a one-time thing we need to do for every release. It usually takes a day for Apple to review. This will allow us to be ready to send the build to external testers during the QA cycle, if/when we need to.
9. For Firebase builds (this applies to any interim QA build, not just RC builds):
    - Add `SimplyE-QA` / `OpenEbooks-QA` group on firebase + anybody else who explicitly requested it. DO NOT add anyone else available in Firebase without checking in with Product team first.
    - Add list of tickets / features. You may refer to [this QA document](https://docs.google.com/document/d/1_vF8qYzwVU5ftTIV4KBZhYBrC8DX8oVtys_asijMcVU/edit?pli=1) for the list of completed tickets for the current release in development. Also refer to the version appropriate release in Jira for [SimplyE](https://jira.nypl.org/projects/IOS?selectedItem=com.atlassian.jira.jira-projects-plugin:release-page&status=unreleased) or [Open eBooks](https://jira.nypl.org/projects/OE?selectedItem=com.atlassian.jira.jira-projects-plugin:release-page&status=unreleased).

# After Distributing

Per Git Flow process, if a regression is found during QA, fix it on the release branch.

# After Releasing to the App Store

After the build is shipped there's some bookkeeping we need to do on GitHub:

1. open PR on [NYPL-Simplified/Simplified-iOS](https://github.com/NYPL-Simplified/Simplified-iOS/pulls) to merge the Release branch to `develop`. If no regressions were found, this might not be necessary.
2. open PR on [NYPL-Simplified/Simplified-iOS](https://github.com/NYPL-Simplified/Simplified-iOS/pulls) to merge the Release branch to `master`.
3. After both PRs are merged, remove the release branch from local and remote repos.
4. Then and only then, tag the release at top of master:
```
    # for SimplyE:
    $ git tag -a simplye-v3.6.0 <COMMIT-HASH-TOP-OF-MASTER>

    # for Open eBooks:
    $ git tag -a openebooks-v3.6.0 <COMMIT-HASH-TOP-OF-MASTER>

    $ git push --follow-tags ## to NYPL’s remote
```
5. On https://github.com/NYPL-Simplified/Simplified-iOS/releases click the last tag you just pushed, then “Edit tag”
6. Add title ("SimplyE v3.6.0" / "Open eBooks v3.6.0") and description (the release notes you entered in `git tag`) and hit Publish.
