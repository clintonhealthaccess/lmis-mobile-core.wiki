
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
