# Cutting a new release

Eventually this should probably be automated but I should try to keep track of the steps.

1. Look at `package.json` and figure out what the new version should be based on the current version.
   ```
   cat package.json | grep version
   ```
1. Create Branch of the form `release-X.Y.X`
1. Bump version number in `package.json`
1. Update the `package.lock` version

   ```
   npm install
   ```

1. Build
   
   ```
   npm run build
   ```

1. Build Site
   
   ```
   npm run build-site
   ```

1. Run tests
   
   ```
   npm test; npm run web-test-runner;
   ```

1. Run linters

   ```
   npm run lint
   ```

1. Commit everything
1. Merge branch back to master
1. Create a github release, with some nice release notes.
   
   The tag should look like `vX.Y.Z` (with the `v` in front)

   Until we get to 1.0 check the "pre release" checkbox.

1. Publish on npm

   You may need to login first.

   ```
   npm login
   ```
   
   And then publish
   
   ```
   npm publish
   ```

1. Publish site
   The [site for much select](https://muchselect.dev) is hosted on [Jachin's](https://github.com/jachin) Firebase account. You can ask him for permission to publish to it, or just skip this step.
   ```
   npm run deploy-site
   ```
