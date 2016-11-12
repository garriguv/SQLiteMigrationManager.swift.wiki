`SQLiteMigrastionManager.swift` is available on CocoaPods and Carthage. These are the steps needed to draft a new release:

0. Update the changelog
1. Update the version number in `SQLiteMigrationManager.swift.podspec`
2. Make sure that the example project still works
3. Push the changes to `master` and make sure the build is green
4. Tag the commit 
5. Push the tags and make sure travis attaches a binary to the GitHub release
6. Add GitHub release notes
7. Push the new version to CocoaPods