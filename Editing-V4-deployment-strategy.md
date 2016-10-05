Once the Client-Runtime has been [teleported to Amazon CloudFront](Deployment-strategy), the Apps-Server must be instructed to load the new version in all V4 apps. 

* Notify Daniel Spitzer that you're about to this! (He will do this manual task: [Namespacing the styles to work on Grails pages](https://github.com/Tradeshift/Client-Runtime/wiki/How-to-namespace-Runtime-styles-to-work-with-the-TaxSelector-on-Grails-pages))
* In Apps-Server, create the branch `myinitials-update-runtime`.
* In the `config.json` file, bump the script version of Client-Runtime.
* In Apps-Server, make a pull request of `myinitials-update-runtime` to `master`

Your Apps-Server must built, have master merged in and be green before you continue. You can see that a build is green at the bottom of the Pull Request or on [CircleCI](https://circleci.com/gh/Tradeshift/Apps-Server).

Locate the *last* commit in that pull request (probably the commit that bumped to `config.json` file) and click to open. Locate the 40 character checksum hash that looks like `8695548a041951b310249caf440f8e532cd812ed` and copy it to the clipboard.

* In Apps, create the branch `myinitials-update-runtime`.
* In the `Dockerfile`, paste the checksum somewhere into the first line.
* Make a pull request to `master`

Once that is build and everything turns green, visit [Bob](https://bob.tradeshift.com/) and open **integration-test-generic-build**. Choose **Build with Parameters**, locate APPS_GIT_REF and specify `origin/myinitials-update-runtime` in the field. Then build with great success.

On Bob, go back to the **Dashboard** and select the tab **Pull Pipeline**. Open the **pull request** job and choose **Build with Parameters**. Locate APPS_GIT_REF and specify `origin/myinitials-update-runtime` in the field. Then build with great success.

It's finally time to merge your *Apps-Server* branch into master.  Hit the **Merge** button on your GitHub PR and merge to `master`.

As far as I know, that's it :+1: