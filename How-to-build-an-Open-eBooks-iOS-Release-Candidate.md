For releasing we follow the standard [Git Flow](https://nvie.com/posts/a-successful-git-branching-model/) method of branching.

# Building and Distributing

[Our CI](https://github.com/NYPL-Simplified/Simplified/wiki/iOS-CI-CD) takes care of pushing SimplyE builds to Firebase and TestFlight, but this is not adapted for Open eBooks yet. So for the time being we follow these steps for building and distributing a new version of Open eBooks. 

As an example, let's assume we're releasing version `2.0.0`:

1. Clone the [official Simplified-iOS repo](https://github.com/NYPL-Simplified/Simplified-iOS/)
2. For a regular release, checkout `develop`, per Git Flow.
    - For a hotfix release, checkout `master` instead (also per Git Flow)
3. Verify the version and build number are correct, if not fix it and push it.
4. Create a new release branch, e.g. `git checkout -b release/2.0.0` and push it upstream.
5. Verify your Certificates repo is up-to-date.
6. Follow the [instructions for building third party dependencies](https://github.com/NYPL-Simplified/Simplified-iOS/blob/develop/README.md#building-with-adobe-drm).
    - If you see git changes related to any submodule pointing to a different checkin, run `git submodule update --init`
    - If you have any changes related to cURL, OpenSSL, Adobe DRM SDK, run `./scripts/adobe-rmsdk-build.sh`
    - ALWAYS run `./scripts/bootstrap-drm.sh`
7. `open Simplified.xcodeproj` and select the Open eBooks target.
8. Create a new Archive.
9. Verify there are no new warnings: if you do see them, either file a ticket or fix them in a PR.
10. In Xcode Organizer, Validate the app and if all goes well Distribute it.
11. For QA builds:
    - Choose Ad-Hoc Distribution.
    - Choose no App Thinning, check Rebuild from Bitcode and Strip Swift symbols.
    - Select the Distribution certificate and the `Open eBooks Ad Hoc` provisioning profile.
    - Export to disk.
    - Drag .ipa to https://console.firebase.google.com/project/open-ebooks-nypl/appdistribution/app/ios:org.nypl.labs.OpenEbooks/releases
    - Add `OpenEbooks-QA` group on firebase + anybody else who explicitly requested it. DO NOT add anyone else available in Firebase without checking in with Product team first.
    - Add release notes. For QA team this can be a list of tickets / features. For a wider release, [check in with Product](https://github.com/NYPL-Simplified/Simplified/wiki/Mobile-client-applications#release-process-1).
    - Add the .ipa build to https://github.com/NYPL-Simplified/iOS-binaries. Follow the same naming conventions used for the builds already there.
12. For TestFlight builds:
    - Choose App Store Connect.
    - Choose no App Thinning, check Rebuild from Bitcode and Strip Swift symbols. 
    - Select Distribution certificate and follow the prompts to upload to TestFlight.
    - For release notes, [check in with Product](https://github.com/NYPL-Simplified/Simplified/wiki/Mobile-client-applications#release-process-1) to gather the approved release notes to add to TestFlight.

# After Distributing

Per Git Flow process, if a regression is found during QA, fix it on the release branch.

# After Releasing to the App Store

After the build is shipped there's some bookkeeping we need to do on GitHub:

1. open PR on [NYPL-Simplified/Simplified-iOS](https://github.com/NYPL-Simplified/Simplified-iOS/pulls) to merge the Release branch to `develop`. If no regressions were found, this might not be necessary.
2. open PR on [NYPL-Simplified/Simplified-iOS](https://github.com/NYPL-Simplified/Simplified-iOS/pulls) to merge the Release branch to `master`.
3. After both PRs are merged, remove the release branch from local and remote repos.
4. Then and only then, tag the release at top of master:
```
    $ git tag -a openebooks-v2.0.0 <COMMIT-HASH-TOP-OF-MASTER>
    $ git push --follow-tags ## to NYPL’s remote
```
5. On https://github.com/NYPL-Simplified/Simplified-iOS/releases click the last tag you just pushed, then “Edit tag”.
6. Add title ("Open eBooks v2.0.0") and description (the release notes you entered in `git tag`) and hit Publish.
