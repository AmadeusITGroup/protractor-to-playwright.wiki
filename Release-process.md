To publish a new release x.y.z:

- Check that you are logged in npm with the right account (with `npm whoami`)

- Check [here](https://github.com/AmadeusITGroup/protractor-to-playwright/actions?query=branch%3Amaster+event%3Apush) that the last build on the master branch is green

- Execute the following commands (replacing x.y.z with the right numbers)
```
git clone https://github.com/AmadeusITGroup/protractor-to-playwright.git
cd protractor-to-playwright
npm ci
npm version x.y.z
npm publish
git push origin master vx.y.z
```
