For releasing we follow the standard [Git Flow](https://nvie.com/posts/a-successful-git-branching-model/) method of branching.

Currently we do not have CI for SimplyE on iOS, although it's something that is desired and has been discussed for the future. In the mean time we follow these steps for distributing / releasing a new version of SimplyE:

1. Clone the [official Simplified-iOS repo](https://github.com/NYPL-Simplified/Simplified-iOS/) and follow the [instructions for building third party dependencies](https://github.com/NYPL-Simplified/Simplified-iOS/blob/develop/README.md).
2. `git checkout develop` # new release/RC builds always start from `develop`, per Git Flow.
3. If you see changes related to any submodule pointing to a checkin different, run `git submodule update --init`
4. If you're preparing a new release, create a new release branch, e.g. `git checkout -b release/3.4.0`
5. If you have any changes related to cURL, OpenSSL, Adobe DRM SDK, run `./build-openssl-curl.sh`
6. `./build-carthage.sh Debug`
7. Verify your Certificates repo is up-to-date and then run `./update-certificates.sh`
8. `open Simplified.xcodeproj`
9. Verify the version and build number are correct.
10. Create a new Archive.
11. Verify there are no new warnings: if you do see them, either file a ticket or fix them in a PR.
12. In Xcode Organizer, Validate the app and if all goes well Distribute it.
13. For QA builds:
- Choose Ad-Hoc Distribution.
- Choose no App Thinning, check Rebuild from Bitcode and Strip Swift symbols.
- Select the Distribution certificate and the NYPL_AdHoc_Wildcard provisioning profile.
- Export to disk.
- Drag .ipa to https://console.firebase.google.com/project/simplye-nypl/appdistribution/app/ios:org.nypl.labs.SimplyE/releases
- Add internal QA team member(s). Usually this is a QA engineer that has requested a build, but if unsure ask your team lead who should be added. DO NOT add anyone else available in Firebase without checking in with Product team first.
- Add release notes. For QA team this can probably be a list of tickets / features. For a wider release, check in with Product.
14. For TestFlight builds:
- Choose App Store Connect.
- Choose no App Thinning, check Rebuild from Bitcode and Strip Swift symbols. 
- Select Distribution certificate and follow the prompts to upload to TestFlight.
- For release notes, check in with Product to gather the approved release notes to add to TestFlight.

