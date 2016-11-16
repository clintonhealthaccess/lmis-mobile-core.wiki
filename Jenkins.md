<!-- TOC depthFrom:1 depthTo:6 withLinks:1 updateOnSave:1 orderedList:0 -->

- [JavaDoc](#javadoc)
- [Backup](#backup)
- [Ref UI publish to f-droid](#ref-ui-publish-to-f-droid)
	- [Pitfall](#pitfall)
- [OpenLMIS docker image](#openlmis-docker-image)

<!-- /TOC -->

Jenkins was started on EC2 by running:

```
docker run -d -p 8080:8080 -p 50000:50000 \
  -v /home/ubuntu/ci/var/jenkins_home:/var/jenkins_home \
  -v /etc/localtime:/etc/localtime \
	-e JAVA_OPTS=-Duser.timezone=UTC+8 \
  -v /var/run/docker.sock:/var/run/docker.sock \
  --restart unless-stopped \
  lmis/jenkins-dood
```

This part ```-v /etc/localtime:/etc/localtime``` makes the docker container use the host machine's timezone.
This part ```-e JAVA_OPTS=-Duser.timezone=UTC+8``` is for Jenkins' Java process to use UTC+8 timezone.

This part ```-v /var/run/docker.sock:/var/run/docker.sock``` is to make Jenkins use docker socket of its host machine.

This part ```--restart unless-stopped``` is to make sure Jenkins would start after EC2 **reboots**.

The docker image used is ```lmis/jenkins-dood```, dood stands for docker outside of docker, which refers to the capability of sharing sharing the docker socket between the host and the container.
It enables Jenkins(that is running in a docker container itself) to run docker commands that will end up executed by its host machine.

# JavaDoc

JavaDoc of this library's APIs is generated for each build. To make that available for online browsing, we have to change Jenkins default content security policy settings.

```
/home/ubuntu/ci/var/jenkins_home/init.groovy.d/enableJavaDoc.groovy
```

This groovy script runs every time after Jenkins restarts, to change default content security policy settings.

# Backup

There is a job in Jenkins called "self-backup", it does what the name suggests, it backs Jenkins itself up to S3.

It backs up everything, by everything, it means:
* Jobs configuration
* Plugins installation
* Tools configuration
* Credentials for users and external systems
* Build history
* Gradle dependencies

The **only exception** is the workspace of jobs, which can be recreated easily by triggering the jobs after restore.

If Jenkins is ever to go down, we can:
* Retrieve a backup file
* Untar it
* Mount it to a docker container

Then have everything **exactly** as it was before, **without** any manual labor.

This job runs once every week, generating a tarball about 1.5GB. The file is uploaded to AWS S3, using the keys of an IAM user who **only** has access to S3, nothing else. And the S3 bucket has its files set to **private**.

Given the S3 price: https://aws.amazon.com/s3/pricing/, this will not cost too much.

# Ref UI publish to f-droid

A few things need to be in place to make an **automated** publication channel with f-droid:

1. A f-droid repository directory that contains your specific **configuration**
2. Automated process to **build** the app and put the **apk** file into the right directory
3. A way to **update** the f-droid repo directory
4. A way to **serve** the f-droid repo directory to the web

In the Ref UI's specific case, those things are:

1. https://github.com/clintonhealthaccess/lmis-mobile-core-refui/tree/master/publication_channel

  Use contents of this directory as template, modify ```config.py``` to fill in your passwords.

2. http://52.78.205.75:8080/view/Ref-UI/ the Ref UI Jenkins build pipeline.

  It build the app, generates the apk file, and copies the apk file to the repo directory mentioned above.

3. The f-droid server tool docker image

  ```
  docker run -d -v /home/ubuntu/ci/var/jenkins_home/workspace/publish-refui-to-fdroid/:/apk/ cuipengfei/docker-fdroid-rebuild
  ```

  This will **update** f-droid repository when there is an **apk file change**, so whenever there is a new apk file put in there, the f-droid repo will be updated to reflect that.

  I could also generate jks file based on config.py if a jks file is not already present.

4. The nginx docker image

  ```
  docker run -d -v /home/ubuntu/ci/var/jenkins_home/workspace/publish-refui-to-fdroid/repo:/usr/share/nginx/html:ro -p 8081:80 --restart unless-stopped nginx
  ```

  nginx will expose the repo to the web, so that fdroid client app can download metadata and apk files.

Notice that those two containers are mapped to **different directory**, the f-droid image needs the whole workspace directory to make a f-droid repo. The nginx container only needs to expose the repo directory(make sure you do **NOT** expose the whole directory through nginx, that will make your secrets public).

## Pitfall

The fdroid docker image from gotsunami is outdated. So use ```cuipengfei/docker-fdroid-rebuild```, it's rebuilt base on gotsunami's Dockerfile.

# OpenLMIS docker image

The OpenLMIS docker image is built continuously by this Jenkins job: http://52.78.205.75:8080/job/build-openlmis-docker-image/, every time there is a **successful(CI passes)** new push to the OpenLMIS moz branch, there will be a new tag here: https://hub.docker.com/r/lmis/openlmis2server/tags/.

This images's ```latest``` tag always points to the last successful push. The previous tags are also kept. Tags follow this Jenkins job's build number: https://52.69.16.156:8080/view/Open-lmis%20web/job/Lmis-cubes/.
