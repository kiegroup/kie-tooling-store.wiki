1. Make sure your `master` branch is updated
1. `git checkout -b {version}-prerelease`
1. `yarn update-version-to {version}` 
1. Update all `package.json` files with the correct dependency versions for kogito-tooling packages.
1. Update the `pom.xml` file in `kie-bc-editors-unpacked` with the correct editors version.
1. Update `CHANGELOG.md` files for the VS Code extensions
1. `git commit -am "Release {version}"`
1. `git push origin {version}-prerelease` <- ⚠️ This will trigger a GitHub Action
1. Run the tests for VS Code on the sanity check spreadsheet
1. Open the draft release created by the GitHub action, change the target branch and click on 'Publish'
1. Open the Jenkins dashboard and find the `vscode-business-automation-tooling` job
1. Click on "Run with parameters" and type {version} on the Version text input
1. Run the job 
1. Manually upload Kogito Bundle to the VS Code marketplace (https://marketplace.visualstudio.com/manage/publishers)
1. Open a PR from `{version}-prerelease` to `master`