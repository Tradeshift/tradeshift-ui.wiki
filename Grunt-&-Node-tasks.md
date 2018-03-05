## Grunt tasks

### `grunt` or `grunt default`
This is used for local development, starts a static file server to serve `ts.js` on `localhost:10111` and will watch for changes in the source files.

### `grunt dev`
As above, but will also start the documentation website (as seen on [ui.tradeshift.com](http://ui.tradeshift.com/) on `localhost:10114`.

### `grunt dist`
This command generates all the files that should be uploaded to CDN, but it doesn't upload.

### `grunt jasmine`
Generate a standalone test page with all our Jasmine tests bundled in, ready for testing on BrowserStack.
No need to run manually, this step is included in `yarn test`.

### `grunt screenshots:release`
Generate screenshots for milestone release which will be committed to GitHub and used as reference for local screenshots during development, see below. TODO: This task needs to be hooked into `grunt release` as documented above, ie. it should not be invoked manually.

### `grunt screenshots:local`
Generate screenshots for current local stack and compare them to released screenshots. If differences are found, the console will provide a HTTP link to visually inspect the differences in a browser instance.

## Node tasks
### `yarn release -- major`
### `yarn release -- minor`
### `yarn release -- patch`
This command is used to get the release out to the CDN.
It's just a wrapper for [release-it](https://github.com/webpro/release-it), check out the [config file](https://github.com/Tradeshift/tradeshift-ui/blob/master/.release.json) and [package.json](https://github.com/Tradeshift/tradeshift-ui/blob/master/package.json#L26) for more details.

Make sure you have the correct AWS credentials set in your environment variables.

```
export AWS_ACCESS_KEY_ID=[Your AWS Access Key ID]
export AWS_SECRET_ACCESS_KEY=[Your AWS Secret Access Key]
```

Also make sure to have the correct GitHub Personal Access Token set in your environment variables.

- Create a GitHub Personal Access Token like this:
https://help.github.com/articles/creating-an-access-token-for-command-line-use/
_Set access to Repos only, nothing else is needed_

- Set an ENV_VAR like this in your `~/.bashrc`:
`export GH_ACCESS_TOK=thisisthepersonalkeyyougotfromgithub`

#### This command will do the following (in an interactive way):
- checks if your working directory is clean
- bumps the version in package.json
- commits the changes in the branch
- uploads to CDN
- tags the release
- pushes the commit (and anything unpushed) to the current branch
- pushes the tag
- creates a release on GitHub

#### Commands:
`yarn release` - bumps the patch version

`yarn release -- minor` - bumps the minor version

`yarn release -- major` - bumps the major version

`yarn release -- 4.2.0` - releases a specific version

### `yarn prelease`
This command does almost the same as the one above, except for the following:
- it bumps your current version number to `x.x.x-beta.x`
- it releases a prerelease on GitHub
- it's not interactive

### `yarn eslint`
Lint all the code using ESLint.

### `yarn prettier`
Lint and fix all the code using Prettier.

### `yarn lint`
Lint and fix all the code using eslint & Prettier.

### `yarn test`
This command runs `grunt jasmine` to create the test bundles and then runs all the our unit tests on all supported browsers using the BrowserStack Runner.

Make sure that the BrowserStack Automate credentials are set in the correct environment variables.

```
export BROWSERSTACK_USERNAME=[Your BrowserStack username]
export BROWSERSTACK_KEY=[Your BrowserStack key]
```

### `yarn build`
This is a shorthand for `grunt dist`

### `yarn build-jasmine`
This is a shorthand for `grunt jasmine`

### `yarn gh-pages`
Generate the documentation and push the the `docs/dist` folder to the `gh-pages-update` branch. This branch may then be merged to the `gh-pages` branch to publish the documentation on http://ui.tradeshift.com.

