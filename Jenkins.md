Jenkins was start on EC2 by running:

```

docker run -d -p 8080:8080 -p 50000:50000 -v /home/ubuntu/ci/docker_jenkins_home/jh:/var/jenkins_home -v /etc/localtime:/etc/localtime -e JAVA_OPTS=-Duser.timezone=UTC+8 --restart unless-stopped jenkins

```

This part ```-v /etc/localtime:/etc/localtime -e JAVA_OPTS=-Duser.timezone=UTC+8``` is for Jenkins to use UTC+8 timezone.

This part ```--restart unless-stopped``` is to make sure Jenkins would start after EC2 reboots.
