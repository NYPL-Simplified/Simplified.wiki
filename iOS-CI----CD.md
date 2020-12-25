# Overview

The [main repo for SimplyE and Open eBooks](https://github.com/NYPL-Simplified/Simplified-iOS) for iOS takes advantage of Continuous Integration / Continuous Delivery (CI/CD) to ensure minimal consistency of its main build products and to deliver builds every time there's a commit on the `develop` branch. We use [GitHub Actions](https://docs.github.com/en/free-pro-team@latest/actions) and [bash scripts](https://github.com/NYPL-Simplified/Simplified-iOS/tree/develop/scripts) to achieve that. This document explains in detail how these pieces work together.

# Objectives

## Consistency / Stability

We want to ensure that SimplyE and Open eBooks can be built successfully at all times in a predictable and reproducible way. To this end we have configured 2 GitHub Actions workflows that are run every time a PR is published:

- [Unit Tests](#unit-tests-workflow): This workflow builds both apps and runs their related unit tests on the simulator.
- [Non-DRM build](#non-drm-build-workflow): This builds SimplyE without DRM support. This is important because the code to enable DRM support is not publicly available, while SimplyE is.

## Facilitation of Testing

We want to make available the most up-to-date version of SimplyE to our QA teams every time there's a change made to its code. To this end we have the following workflow:

- [Archive & Upload](#archive-and-upload-workflow): archives SimplyE, exports it for Ad-Hoc distribution, and uploads it to the [iOS-binaries repo](https://github.com/NYPL-Simplified/ios-binaries).

# Workflows in Detail

Let's take a look at what we have automated. BTW you can see past runs of all workflows [here](https://github.com/NYPL-Simplified/Simplified-iOS/actions).

## [Non-DRM Build Workflow](https://github.com/NYPL-Simplified/Simplified-iOS/blob/develop/.github/workflows/non-drm-build.yml)

Since this is the simplest of our workflows, let's use it to introduce some of the assumptions shared with the others.

SimplyE has various dependencies from other NYPL projects and 3rd parties. We express these via git submodules and via Carthage. We use a Personal Access Token (PAT; see `secrets.IOS_DEV_CI_PAT`) to authenticate, even though this is not needed in a local developer machine, typically configured with SSH keys. In a CI context it's more difficult to configure SSH keys, especially when you don't control the machine your build is executed in.

This PAT is defined on the [Simplified-CI](https://github.com/simplified-ci) GitHub user: it's named "iOS Dev CI" and it has the minimum permissions needed, i.e. "repo" and "workflow" permissions.

After fetching the code we force usage of the Xcode 11.5 toolchain, because that's the last reliable toolchain known to work with Carthage. At the time of this writing there are only workarounds for using Carthage with Xcode 12.

The rest of the workflow follows pretty closely the [manual build process](https://github.com/NYPL-Simplified/Simplified-iOS/tree/develop#building-without-adobe-drm-nor-private-repos) we have in the README.

## [Unit Tests Workflow](https://github.com/NYPL-Simplified/Simplified-iOS/blob/develop/.github/workflows/unit-testing.yml)

This workflow builds the app with DRM support for the simulator and runs the unit tests. In addition to the non-DRM build we also checkout the private repos, and build the app / unit tests with a similar script.

### Carthage Build Issues and Workaround

You'll notice that this workflow explicitly checks out the NYPLAEToolkit dependencies, which is a private repo normally managed via Carthage in a non-CI environment. It also uses a third-party GitHub Action to build Carthage instead of our own [`build-carthage.sh`](https://github.com/NYPL-Simplified/Simplified-iOS/blob/develop/scripts/build-carthage.sh) script. Our script in fact fails for 2 reasons in a CI context:

1. it seems impossible to pass the authentication token "inside" the Carthage environment to fetch the private repos. In a local dev machine we'd use SSH keys but for GitHub Actions [this is not recommended](https://docs.github.com/en/free-pro-team@latest/actions/learn-github-actions/security-hardening-for-github-actions#considering-cross-repository-access) (except for Deploy Keys, which however require access to a server, which I did not have). Luckily, a 3rd party developer built a custom Carthage action that can perform the whole Carthage bootstrap in one shot once it's provided with a PAT.

2. But... that's not enough. As you can see from our [`build-carthage.sh`](https://github.com/NYPL-Simplified/Simplified-iOS/blob/develop/scripts/build-carthage.sh) script, our Carthage sequence is actually split in 3 steps: checkout, fetch the binary of the proprietary AudioEngine library, and then build Carthage. That 2nd AudioEngine step can only be performed after checkout, because it involves using a script that resides inside the private NYPLAEToolkit repo. And of course it must be performed before compiling the Carthage stuff. So the workaround is to manually checkout NYPLAEToolkit, invoke the `fetch-audioengine.sh` script, and only then build Carthage.

## [Archive and Upload Workflow](https://github.com/NYPL-Simplified/Simplified-iOS/blob/develop/.github/workflows/archive-and-upload.yml)

This workflow is very similar to the Unit Test workflow except it builds an archive (i.e. a device build) and it requires credentials to codesign the build for distribution within the Apple ecosystem. Currently we only export it for Ad Hoc distribution, but it would be easy to export it for App Store distribution.

The code-signing requirements are satisfied by the [decode-install-secrets.sh](https://github.com/NYPL-Simplified/Simplified-iOS/blob/develop/scripts/decode-install-secrets.sh) script. For this to work we need:

1. The distribution certificate from the Apple developer portal. To this end we exported it, protected it with a passphrase, encoded it in Base64, and pasted the Base64 string into a Secret (IOS_DISTR_IDENTITY) on the Simplified-iOS repo. The passphrase is also a repo secret (IOS_DISTR_IDENTITY_PASSPHRASE). Once we have the cert on disk, we create a new keychain, install the cert there and enable that keychain so that we can use its keys to codesign our builds.

2. The Ad Hoc and App Store provisioning profiles. To fetch these dynamically (differently from certificates, these can frequently change) we use [Fastlane `sigh`](https://github.com/NYPL-Simplified/Simplified-iOS/blob/develop/fastlane/Fastfile) (a name that says it all ;)). This is a fantastic tool that is also capable of installing the provisioning profiles so that Xcode can see them when it's time to use them. Simply copying them to the `$HOME/Library/MobileDevice/Provisioning Profiles` directory did not work in the context of GitHub actions.

Obviously, Fastlane `sigh` needs credentials with Apple to do its work. These are provided via the APPLEID_USERNAME and APPLEID_PASSWORD secrets. The values of these secrets are related to a shared Apple ID. With it we then created a user in App Store Connect giving it the minimum set of permissions ("Developer" role and "access to certs and provisioning profiles") so that Fastlane `sigh` can work.

### CI, Apple 2 Factor Authentication, and Fastlane

All Apple IDs recently created have 2FA automatically enabled and it's not possible to disable it. This makes things more difficult in a CI context, where there's no UI involved. To work around this problem, Fastlane provides a mechanism to easily [create a login session](https://docs.fastlane.tools/best-practices/continuous-integration/#authentication-with-apple-services) with a given Apple ID. This generates a session string that you need to save into the FASTLANE_SESSION secret in the Simplified-iOS repo.

**IMPORTANT**:
This login session will eventually *expire*, so one will need to periodically update the FASTLANE_SESSION secret with a new session value. To do so the short story is that you need to run:
```bash
fastlane spaceauth -u APPLEID_USERNAME
```
where APPLEID_USERNAME is the same value as the secret of the same name.
