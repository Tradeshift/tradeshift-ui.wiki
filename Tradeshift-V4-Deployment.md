_Approximately how to deploy new releases for Tradeshift (internally)._

Once Tradeshift UI has been [teleported to CloudFront](Grunt-&-Node-tasks), the Apps-Server must be instructed to load the new version in all V4 apps. 

* In Apps-Server, create the branch `myinitials-update-runtime`.
* In the `config.json` file, bump the script version of Client-Runtime.
* Run `npm start` to pull the corresponding LESS files down from the internet.
* In Apps-Server, make a pull request of `myinitials-update-runtime` to `master`

Your Apps-Server must built, have master merged in and be green before you continue. You can see that a build is green at the bottom of the Pull Request or on [CircleCI](https://circleci.com/gh/Tradeshift/Apps-Server).

After it has been merged to `master`, go to Apps-Server [Commits](https://github.com/Tradeshift/Apps-Server/commits/master) overview and copy the 40 character SHA from your (merged) PR to the clipboard. It looks something like `8695548a041951b310249caf440f8e532cd812ed`.

* In Apps, create the branch `myinitials-update-runtime`.
* In the `docker/Dockerfile` file, paste the checksum somewhere into the first line.
* Make a pull request to `master`

Once that is build and everything turns green, merge it into `master`.

Go to tradeshift-puppet - that's your own personal *fork* of tradeshift puppet - and go to `testing`, which works like `master` here, and `git pull upstream testing`. Then create a branch called `tsui-xxx` and move to that. Then open `/hiera/versions.yaml`. Here you can pause and double-check that the file on your disk is identical to the one found online in the Tradeshift repository `testing` branch: https://github.com/Tradeshift/tradeshift-puppet/blob/testing/hiera/versions.yaml). Now grab the SHA found in key `tradeshift::components::tradeshift_v4_apps_server::version:`. This is the OLDCOMMIT.

Cool. In Apps, go to [Commits](https://github.com/Tradeshift/Apps/commits/master) and grab the SHA from your (merged) PR. This is the NEWCOMMIT. In Apps `master` you can now run 

`git shortlog --no-merges OLDCOMMIT..NEWCOMMIT`

which will produce something like:

```
Wolfgang von Strucker (1):
      release 6.1.0
```

Don't copy this just yet. Instead, copy the NEWCOMMIT to the clipboard at paste it into the YAML file. Then copy the shortlog to the clipboard and create a PR where you paste the shortlog into the description field.

tradeshift-puppet(/hiera/versions.yaml)
Create PR with change to "tradeshift_v4_apps_server" which points to Apps' new commit.
If you want to create a PR in tradeshift-pupet, you have to fork the tradeshift-puppet repo. Then you make a new branch based on origin/testing and push change the hiera/versions.yaml so it has the right hash in it for the component you’re changing.Then you push it to your own branchname,and then make the PR.

* You must make a commit in terminal, and create a PR with the shortlog you got from previous as description, Or you will got the static validation fail.
* If you want to just test a stack, you can use [skip static validations] in the PR description. But if you want to update v4 versions in staging, sandbox and production, you need to provide a git shortlog for this change in the PR description. After that, just ask for a retest.
* Wait for build & test turns to green, write `please merge` to merge your PR to testing. Only one line could be changed once.

The code flows from testing, smoketest, stable and production, If we were lucky. If we break the smoke test we should fix it immediately, All developers are waiting for smoke test. Join the #smoketest to see what happens about your release.

Create a stack on AWS. https://ci-it.ts.sv/job/create-stack/build?delay=0sec
Make sure the PULL_REQUEST_ID is what you make on tradeshift_puppet

* If the some service failed, go to https://rundeck.eu-west-1.test.ts.sv find your stack by name. and run them again and again until all passed.  

* after all passed, run the smoketest https://ci-it.ts.sv/job/end-to-end-test-custom/build?delay=0sec set the STACKNAME, and click build.

### If we want to test new version of ui component. Just update the `config.local.json.erb` in tradeshift-pupet and create a PR.

God bless me.