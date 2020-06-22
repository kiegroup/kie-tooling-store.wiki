1. Make sure your `master` branch is updated
1. `git checkout -b {version}-prerelease`
1. `yarn update-version-to {version}` 
1. Update `README.md` files for the VS Code extensions
1. `git commit -am "Release {version}"`
1. `git push origin {version}-prerelease`