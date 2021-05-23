### Setting up Code Coverage

This project uses SonarCloud to monitor code coverage , quality gates and other related metrics. To setup monitoring, please follow the below steps:

* Signup for a free account at [SonarCloud](https://sonarcloud.io/) for open source projects. Choose GitHub as your Code Host.
* Choose the repository you wish to monitor
* Follow the instructions to setup CI/CD choosing CircleCI as your CI provider
* Head over to your GitHub repository and create a secret named `SONAR_TOKEN` and save the token
* Your next push to master will trigger the build workflow and upload code coverage metrics to SonarCloud

### Setup project badge(s) 
* Login to SonarCloud and head over to your project's settings --> Get Project Badges as shown below

SonarCloud Badges           |  
:-------------------------:|
![](https://github.com/FullStack-Templates/Angular-template/blob/master/docs/assets/images/SonarCloudBadges.png)  

* Choose the badge you wish to display on your `README.md` page
* Copy the badge's url and image url
* Open up the [blueprint.json](https://github.com/FullStack-Templates/Angular-template/blob/master/blueprint.json) file in the root of this repository
* Locate the related badge id
* Replace the `url` with your SonarCloud badge url
* Replace the `img` with SonarCloud badge image url
* Execute the below command to autogenerate the README.md file

```console
foo@bar:~$: npx @appnest/readme generate
[readme] - A readme file was successfully generated at "README.md".
```
The `README.md` is now generated with your SonarCloud badge(s) and can be pushed to your github repository