### `grunt` or `grunt default`
This is used for local development, starts a static file server and will watch for changes.
### `grunt dist`
This command generates all the files that should be uploaded to CDN, but it doesn't upload.
### `grunt release`
This command is used to get the release out to the CDN.
#### This command will do the following:
- bump the version in package.json
- commit the changes in the branch (watch out, it commits every change I think)
- uploads to CDN
- tags the release
- pushes the commit (and anything unpushed) to the current branch
- pushes the tag
- creates a release on GitHub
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

### `grunt screenshots:release`
Generate screenshots for milestone release which will be committed to GitHub and uses as reference for local screenshots during development, see below. TODO: This task needs to be hooked into `grunt release` as documented above, ie. it should not be invoked manually.

### `grunt screenshots:local`
Generate screenshots for current local stack and compare them to released screenshots. If differences are found, the console will provide a HTTP link to visually inspect the differences in a browser instance.