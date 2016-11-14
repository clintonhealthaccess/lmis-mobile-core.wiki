<!-- TOC depthFrom:1 depthTo:6 withLinks:1 updateOnSave:1 orderedList:0 -->

- [Story board](#story-board)
- [CI](#ci)
- [Publish the library](#publish-the-library)
	- [Use CI to publish automatically](#use-ci-to-publish-automatically)
	- [Publish using your local development environment](#publish-using-your-local-development-environment)
- [Version strategy](#version-strategy)

<!-- /TOC -->

# Story board

Please see trello boards: https://trello.com/lmismobilecore

# CI

Use the links below:

[Jenkins](http://52.78.205.75:8080)

[Latest test report](http://52.78.205.75:8080/job/openlmis-mobile-core/test/?width=800&height=600)

[Latest coverage report]( http://52.78.205.75:8080/job/openlmis-mobile-core/lastSuccessfulBuild/artifact/openlmis-mobile-core/build/reports/jacoco/jacocoTestReleaseUnitTestReport/html/index.html)

[Latest development version Javadoc](http://52.78.205.75:8080/job/openlmis-mobile-core/javadoc/)

[Latest release version Javadoc(TBD, not published to maven central yet)]

For more details of CI configuration: https://github.com/clintonhealthaccess/lmis-mobile-core/wiki/Jenkins

# Publish the library

## Use CI to publish automatically

When you are ready to publish a new version to JCenter and Maven Central:
* update version number in ```version.properties```
* push it
* use the Jenkins job call "ship-n-tag" to publish

This will publish the library to JCenter and tag the latest commit with the version number.

## Publish using your local development environment

1. Sign up for a bintray.com account.
2. Ask pfcui@thoughtworks.com to add your bintray user to the organization that owns the library's maven repository.
3. In your local.properties file, add the following content:
  ```INI
  bintray.user=[your bintray user name]
  bintray.apikey=[your api key, you can find it here: https://bintray.com/profile/edit]
  bintray.gpg.password=[ask pfcui@thoughtworks.com to share this password with you]
  ```
  This file should only exist in your development environment, **NOT** added to github or uploaded to any public place.

4. Run ```./gradlew clean bintrayUpload``` in the project root directory.

And always remember to **tag** the commit that you publish. (If you use the Jenkins job, tagging is handled already)

Both of these approaches will publish the library to **JCenter**, to sync to **maven central**, a manual step is required. You need to go to bintray.com and click "Maven Central".

# Version strategy

Follow this: http://semver.org/, loosely.
