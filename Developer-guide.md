# Table of Contents

[What is recently being worked on?](#what-is-recently-being-worked-on)

[CI](#ci)

[How to publish the library?](#how-to-publish-the-library)

## What is recently being worked on?

Please see trello boards: https://trello.com/lmismobilecore

## CI

Use the links below:

[Jenkins](http://52.78.205.75:8080)

[Latest test report](http://52.78.205.75:8080/job/openlmis-mobile-core/test/?width=800&height=600)

[Latest coverage report]( http://52.78.205.75:8080/job/openlmis-mobile-core/lastSuccessfulBuild/artifact/openlmis-mobile-core/build/reports/jacoco/jacocoTestReleaseUnitTestReport/html/index.html)

[Latest development version Javadoc](http://52.78.205.75:8080/job/openlmis-mobile-core/javadoc/)

[Latest release version Javadoc(TBD, not published to maven central yet)]

For more details of CI configuration: https://github.com/clintonhealthaccess/lmis-mobile-core/wiki/Jenkins

## How to publish the library?

1. Sign up for a bintray.com account.
2. Ask pfcui@thoughtworks.com to add your bintray user to the organization that owns the library's maven repository.
3. In your local.properties file, add the following content:
  ```
  bintray.user=[your bintray user name]
  bintray.apikey=[your api key, you can find it here: https://bintray.com/profile/edit]
  bintray.gpg.password=[ask pfcui@thoughtworks.com to share this password with you]
  ```
  This file should only exist in your development environment, **NOT** commited to github or uploaded to any public place.

4. Run ```./gradlew clean bintrayUpload``` in the project root directory. That should upload the library to Jcenter and sync to maven central.

This will publish the library to JCenter, to sync to maven central, a manual step is required. You need to go to bintray.com and click "Maven Central".
