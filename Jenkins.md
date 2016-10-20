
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
