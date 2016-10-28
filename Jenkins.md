
Jenkins was started on EC2 by running:

```

docker run -d -p 8080:8080 -p 50000:50000 -v /home/ubuntu/ci/docker_jenkins_home/jh:/var/jenkins_home -v /etc/localtime:/etc/localtime -e JAVA_OPTS=-Duser.timezone=UTC+8 --restart unless-stopped jenkins

```

This part ```-v /etc/localtime:/etc/localtime -e JAVA_OPTS=-Duser.timezone=UTC+8``` is for Jenkins to use UTC+8 **timezone**.

This part ```--restart unless-stopped``` is to make sure Jenkins would start after EC2 **reboots**.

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

The **only exception** is the workspace of jobs, which can be recreated easily after restore by triggering the jobs.

If Jenkins is ever to go down, we can:
* Retrieve a backup file
* Untar it
* Mount it to a docker container

Then have everything **exactly** as it was before, **without** any manual labor.

This job runs once every week, generating a tarball about 1.3GB. The file is uploaded to AWS S3, using the keys of an IAM user who **only** has access to S3, nothing else. And the S3 bucket has its files set to **private**.

Given the S3 price: https://aws.amazon.com/s3/pricing/,
this will be nearly free.

## Ref UI publish to fdroid

The Ref UI repo is sharing the same CI with the core lib repo.

The publish to fdroid job is basically just copying apk file from upstream job and putting it to a special directory called **"repo"**.

The directory name **has to be** repo for fdroid to recognize it.

Having this job alone won't be enough, we also have to have something else that is running in the **host machine**:
```shell

docker run -d -v /home/ubuntu/ci/docker_jenkins_home/jh/workspace/publish-refui-to-fdroid/:/apk/ --restart unless-stopped cuipengfei/docker-fdroid-rebuild

docker run -d -v /home/ubuntu/ci/docker_jenkins_home/jh/workspace/publish-refui-to-fdroid/repo:/usr/share/nginx/html:ro -p 8081:80 --restart unless-stopped nginx

```

This docker image ```cuipengfei/docker-fdroid-rebuild``` will **keep refreshing** the job's workspace, so whenever there is a new apk file put in there, the fdroid repo will be updated.

This docker image ```nginx``` will expose the repo to the web, so that fdroid client app can download metadata and apk files.

Notice that those two containers are mapped to **different directory**, the fdroid image needs the whole workspace directory to be a fdroid repo. The nginx container only needs the repo directory.

### Pitfall

There are a few things to be careful of if you were to do anything similar.

1. It's hard to install fdroid server tools inside Jenkins, since Jenkins is running in a container that is based on a stripped linux distro.

2. It's nasty to try to run docker in docker, so stay away from running docker in Jenkins that itself is in a container.

3. The fdroid docker image from gotsunami is outdated. So use ```cuipengfei/docker-fdroid-rebuild```, it's rebuild base on gotsunami's Dockerfile.
