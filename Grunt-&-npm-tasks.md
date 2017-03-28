## Grunt tasks

### `grunt` or `grunt default`
This is used for local development, starts a static file server to serve `ts.js` on `localhost:10111` and will watch for changes in the source files.

### `grunt dev`
As above, but will also start the documentation website (as seen on [ui.tradeshift.com](http://ui.tradeshift.com/) on `localhost:10114`.

### `grunt dist`
This command generates all the files that should be uploaded to CDN, but it doesn't upload.

### `grunt release`
This command is used to get the release out to the CDN.

Make sure you have the correct AWS credentials set in your environment variables.

```
export AWS_ACCESS_KEY_ID=[Your AWS Access Key ID]
export AWS_SECRET_ACCESS_KEY=[Your AWS Secret Access Key]
```

#### This command will do the following:
- bump the version in package.json
- commit the changes in the branch (watch out, it commits every change I think)
- uploads to CDN
- tags the release
- pushes the commit (and anything unpushed) to the current branch
- pushes the tag
- creates a release on GitHub [Broken]
- TODO: also generate release screenshots (see below)

#### Commands:
`grunt release:prerelease` - bumps Y in x.x.x-zzzzz.Y (eg: 4.0.0-rc.1 becomes 4.0.0-rc.2)

`grunt release` - bumps the patch version

`grunt release:minor` - bumps the minor version

`grunt release:major` - bumps the major version

`grunt release:6.6.6` - releases a specific version

### GitHub Access Token
#### Setup instructions:
- Create a GitHub Personal Access Key like this:
https://help.github.com/articles/creating-an-access-token-for-command-line-use/
_Set access to Repos only, nothing else is needed_

- Set an ENV_VAR like this in your `~/.bashrc`:
`export GH_ACCESS_TOK=thisisthepersonalkeyyougotfromgithub`

### `grunt jasmine`
Generate a standalone test page with all our Jasmine tests bundled in, ready for testing on BrowserStack.
No need to run manually, this step is included in `npm run test`.

### `grunt screenshots:release`
Generate screenshots for milestone release which will be committed to GitHub and used as reference for local screenshots during development, see below. TODO: This task needs to be hooked into `grunt release` as documented above, ie. it should not be invoked manually.

### `grunt screenshots:local`
Generate screenshots for current local stack and compare them to released screenshots. If differences are found, the console will provide a HTTP link to visually inspect the differences in a browser instance.

## npm tasks
### `npm run lint`
Lint and fix all the code using eslint.

### `npm run test`
This command runs `grunt jasmine` to create the test bundles and then runs all the our unit tests on all supported browsers using the BrowserStack Runner.

Make sure that the BrowserStack Automate credentials are set in the correct environment variables.

```
export BROWSERSTACK_USERNAME=[Your BrowserStack username]
export BROWSERSTACK_KEY=[Your BrowserStack key]
```