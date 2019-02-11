The procedure for releasing a new version of the HUD is:

1. `git checkout -b release-<release> develop`
1. Update [CHANGELOG.md](https://github.com/zaproxy/zap-hud/blob/develop/CHANGELOG.md) to
   * Change `## [Unreleased]` to `## [<release>] <date>` (as per previous releases)
   * Change the `[Unreleased]:` ... line near the end to `[<release>]:` ... `..<release>`
1. `git commit -a -m "Release version <version>"`
1. Get the release PR approved and merged into master
1. `git checkout master`
1. `git merge --no-ff release-<release>`
1. `git tag -a <release>`
1. Generate the HUD ZAP Add-on and upload it as a new release https://github.com/zaproxy/zap-hud/releases
1. `git checkout develop`
1. `git merge --no-ff release-<version>`
1. Update [CHANGELOG.md](https://github.com/zaproxy/zap-hud/blob/develop/CHANGELOG.md) to add the [Unreleased] sections as before
1. Update version in [build.gradle.kts](https://github.com/zaproxy/zap-hud/blob/develop/build.gradle.kts)
1. `git branch -d release-<release>`
