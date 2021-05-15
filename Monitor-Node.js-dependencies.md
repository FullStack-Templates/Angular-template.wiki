## Monitoring Node.js dependencies

This project uses [David](https://david-dm.org/) to get an overview of the project's dependencies, the version it uses and the latest available, so that you can quickly see what's drifting

To configure this badge, follow the below steps:
* Open up the `blueprint.json` file in the root of this repository
* Locate the `Dependencies Status` badge
* Replace the `url` with your GitHub repository details
  - url format : https://david-dm.org/$githubuser/$repo
  - For e.g https://david-dm.org/dschacko/my-angular-s3-site
  - In the above example `dschacko` is the `githubuser` and `my-angular-s3-site` is the `repo` name
* Replace the `img` with your GitHub repository details
  - url format : https://david-dm.org/$githubuser/$repo.svg
  - For e.g https://status.david-dm.org/dschacko/my-angular-s3-site.svg
* Execute the below command to autogenerate the README.md file

```console
foo@bar:~$: npx @appnest/readme generate
[readme] - A readme file was successfully generated at "README.md".
```
The README.md is now generated with your dependency badge and can be added to your github repository