# Table of Contents
[How to publish the library?](#how-to-publish-the-library)

[Section2](#Section2)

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

## Section2
