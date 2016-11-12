
Jenkins was started on EC2 by running:

```
docker run -d -p 8080:8080 -p 50000:50000 \
  -v /home/ubuntu/ci/docker_jenkins_home/jh:/var/jenkins_home \
  -v /etc/localtime:/etc/localtime \
  -e JAVA_OPTS=-Duser.timezone=UTC+8 \
  -v /var/run/docker.sock:/var/run/docker.sock \
  --restart unless-stopped \
  lmis/jenkins-dood
```

This part ```-v /etc/localtime:/etc/localtime -e JAVA_OPTS=-Duser.timezone=UTC+8``` is for Jenkins to use UTC+8 **timezone**.

This part ```--restart unless-stopped``` is to make sure Jenkins would start after EC2 **reboots**.

This part ```-v /var/run/docker.sock:/var/run/docker.sock``` is to make Jenkins share docker daemon with its host machine.

The docker image used is ```lmis/jenkins-dood```, dood stands for docker outside of docker, which refers to the capability of sharing daemon with the host. It enables Jenkins(that is running in a docker container itself) to run docker commands.

## JavaDoc

JavaDoc of this library's APIs is generated for each build. To make that available for online browsing, we have to change Jenkins default content security policy settings.

```
/home/ubuntu/ci/docker_jenkins_home/jh/init.groovy.d/enableJavaDoc.groovy
```

This groovy script runs every time after Jenkins restarts, to change default content security policy settings.

## Backup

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

## Ref UI publish to f-droid

3 things need to be done to make an **automated** publication channel with f-droid:

1. Automated process to build the app and put the apk file into the right directory
2. A way to refresh the f-droid repo directory **periodically** or **on demand**
3. A way to serve the f-droid repo directory to the web

In the Ref UI's specific case, those 3 things are:

1. http://52.78.205.75:8080/view/Ref-UI/ the Ref UI Jenkins build pipeline.

  It build the app, generates the apk file, and copies it to a specific location.

2. The f-droid server tool docker image

  ```

  docker run -d -v /home/ubuntu/ci/docker_jenkins_home/jh/workspace/publish-refui-to-fdroid/:/apk/ --restart unless-stopped cuipengfei/docker-fdroid-rebuild

  ```

  This will **refresh** the Jenkins job's workspace when there is an **apk file change**, so whenever there is a new apk file put in there, the f-droid repo will be updated to reflect that.

3. The nginx docker image

  ```

  docker run -d -v /home/ubuntu/ci/docker_jenkins_home/jh/workspace/publish-refui-to-fdroid/repo:/usr/share/nginx/html:ro -p 8081:80 --restart unless-stopped nginx

  ```

  nginx will expose the repo to the web, so that fdroid client app can download metadata and apk files.

Notice that those two containers are mapped to **different directory**, the fdroid image needs the whole workspace directory to be a fdroid repo. The nginx container only needs the repo directory.

### Pitfall

The fdroid docker image from gotsunami is outdated. So use ```cuipengfei/docker-fdroid-rebuild```, it's rebuilt base on gotsunami's Dockerfile.

## 
