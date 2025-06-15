# helloJava

## Install Java

```bash
sudo apt update
sudo apt install nala -y
sudo nala install openjdk-17-jdk -y

echo 'export JAVA_HOME=$(dirname $(dirname $(readlink -f $(which javac))))' >> ~/.bashrc
source ~/.bashrc

# or MS version of openjdk
wget https://aka.ms/download-jdk/microsoft-jdk-17.0.15-linux-x64.tar.gz
tar xzvf microsoft-jdk-17.0.15-linux-x64.tar.gz
sudo mkdir /opt/openjdk
sudo chown "$(whoami):$(id -gn)" /opt/openjdk
mv jdk-17.0.15+6/* /opt/openjdk
rm -rf jdk-17.0.15+6/

echo 'export PATH=$PATH:/opt/openjdk/bin' >> ~/.bashrc
source ~/.bashrc
```


## Install maven

https://maven.apache.org/download.cgi

```bash
# install from package manager
sudo nala install maven

# Or download from maven website
wget https://dlcdn.apache.org/maven/maven-3/3.9.10/binaries/apache-maven-3.9.10-bin.tar.gz
tar xzvf apache-maven-3.9.10-bin.tar.gz
sudo mkdir /opt/maven
sudo chown "$(whoami):$(id -gn)" /opt/maven
mv apache-maven-3.9.10/ /opt/maven/3.9.10
```

## updating bash shell path
```bash
echo 'export PATH=$PATH:/opt/maven/3.9.10/bin' >> ~/.bashrc
source ~/.bashrc
```

## updating fish shell path
```bash
set -Ua fish_user_paths /opt/maven/3.9.10/bin
source ~/.config/fish/config.fish
```

## Create project

https://maven.apache.org/archetypes/maven-archetype-quickstart/

Create maven project using "quick start" archetype

```bash
mvn archetype:generate "-DarchetypeGroupId=org.apache.maven.archetypes" "-DarchetypeArtifactId=maven-archetype-quickstart" "-DarchetypeVersion=1.5"
```
Then add group id, artifact id, version and package name

#### Guidelines
https://maven.apache.org/guides/mini/guide-naming-conventions.html

##### 1. group id
reverse domain name

`com.example`

`com.github.username`

##### 2. artifact id

Name of package (jarwar and etc), unique id within the group

lower case letter and hypens

`my-app`

`user-service`

##### 3. version

MAJOR.MINOR.PATH

-SNAPSHOT for unstable or development build

`1.0.1`

`1.0.-SNAPSHOT`

##### 4. package name

Combination of group id and artifact id

Do not use hypens(-), instead use underscore. (Java feature)

`com.example.android`

`com.apache.maven.plugin`

## Create package

```bash
cd hello-java
mvn package
```

## Make Jar Executable

Manually choosing class path

```bash
java -cp \ # class path
 example.jar com.github.example.App
```
OR

Adding main class inside MANIFEST.MF of artifactory/package file

https://maven.apache.org/shared/maven-archiver/examples/classpath.html

```xml
        ...
        <artifactId>maven-jar-plugin</artifactId>
            <configuration>
            <archive>
                <manifest>
                <addClasspath>true</addClasspath>
                <mainClass>com.gitlab.saviosailas.hello_java.App</mainClass>
                </manifest>
            </archive>
            </configuration>
        ...
```


## Install  Gitlab runner

#### Download the binary for your system
```bash
sudo curl -L --output /usr/local/bin/gitlab-runner https://gitlab-runner-downloads.s3.amazonaws.com/latest/binaries/gitlab-runner-linux-amd64
```

#### Give it permission to execute
```bash
sudo chmod +x /usr/local/bin/gitlab-runner
```

#### Create a GitLab Runner user
```bash
sudo useradd --comment 'GitLab Runner' --create-home gitlab-runner --shell /bin/bash
```

#### Install and run as a service
```bash
sudo gitlab-runner install --user=gitlab-runner --working-directory=/home/gitlab-runner
sudo gitlab-runner start
```

#### Command to register runner
```bash
gitlab-runner register --url https://gitlab.com --token xxxxxxxxxxxxxxxxxxxxxxxxxx
# Registration token is deprecated
# sudo gitlab-runner register --url https://gitlab.com/ --registration-token xxxxxxxxxxxxxxxxxxxxxxxxx
```
#### Run gitlab-runner

```bash
gitlab-runner run
```
#### Gitlab runner service
```bash
# start
systemctl start gitlab-runner.service

#stop
systemctl stop gitlab-runner.service

#status
systemctl status gitlab-runner.service
```
### Simple web app

#### Create simple web app
```bash
mvn archetype:generate -DarchetypeGroupId=org.apache.maven.archetypes -DarchetypeArtifactId=maven-archetype-webapp -DarchetypeVersion=1.5
```
```bash
Define value for property 'groupId': com.gitlab.saviosailas
Define value for property 'artifactId': my-web-app
Define value for property 'version' 1.0-SNAPSHOT: 0.1.beta
Define value for property 'package' com.gitlab.saviosailas: com.gitlab.saviosailas.my_web_app
```

#### Create package (.war)

```bash
mvn package
```

#### Install tomcat server (v10.0)
```bash
sudo nala install tomcat10
```

#### tomcat service start/stop/status
```bash
#start
systemctl start tomcat10.service

#stop
systemctl stop tomcat10.service

#status
systemctl status tomcat10.service
```

Tomcat configutation can be found at `/etc/tomcat10/`.

#### Update AWS EC2 configuration to allow network traffic

EC2 instance -> select the instance -> security group -> Edit bound rules

Add rule -> All TCP -> source (All/my ip) -> save rule

#### tomcat default webpage
[http://localhost:8080/](http://localhost:8080/)

[https://your-aws-ip:8080](http://localhost:8080/)

#### host on tomcat server

```bash
# copy war file
sudo cp target/my-web-app.war /var/lib/tomcat10/webapps/
```
Simple web app: [http://localhost:8080/my-web-app](http://localhost:8080/my-web-app)


#### Allow gitlab-runner sudo access
Runner need write access to deploy package (.war) in `/var/lib/tomcat10/webapps/`

```bash
sudo usermod -aG tomcat gitlab-runner
sudo systemctl restart gitlab-runner
sudo chown -R tomcat:tomcat /var/lib/tomcat10/webapps/
sudo chmod -R g+w /var/lib/tomcat10/webapps/
```
 - [x] This one worked!
```bash
sudo chown -R gitlab-runner /var/lib/tomcat10/webapps/
sudo chgrp -R gitlab-runner /var/lib/tomcat10/webapps/
```

### Ansible

Manage infrastructure as code using playbook.

Playbook is written using YAML file.

Each playbook will have  multiple plays.

Each play will have set of task

Each task is a terminal command with (without) arguments

Add Virtual info on config file and create machine based on need.

#### Install Ansible

```bash
sudo nala install ansible -y

# or install via python

sudo apt install -y python3-pip
sudo apt install -y build-essential libssl-dev libffi-dev python3-dev
sudo apt install python3-venv
python3 -m venv py-agent
cd ~/environments/
mkdir ~/environments

echo 'export PATH=$PATH:$HOME/environments/py-agent/bin' >> ~/.bashrc
source ~/.bashrc

python -m pip install ansible

```

Ansible is using yaml file and every playbook start with ---

```bash
---
- name: "My simple Ansible hello world"
  hosts: localhost
  tasks:
    - name: "A simple print statement"
      command: echo "Hello from Ansible"

```

### Run Ansible playbook
```bash
ansible-playbook MyHelloAnsible.yaml
```

Ansible config file with IP and group name
```bash
sudo mkdir /etc/ansible
sudo touch /etc/ansible/host
```

Ansible apt doc: https://docs.ansible.com/ansible/latest/collections/ansible/builtin/apt_module.html

### Docker

```bash
sudo apt install docker.io -y

docker --version

docker version
```

#### docker image list

```bash
docker image list
```
## Docker commands
<pre>
  run         Create and run a new container from an image
  exec        Execute a command in a running container
  ps          List containers
  pull        Download an image from a registry/repository
  images      List images
</pre>


## pull docker image
```bash
sudo docker pull httpd

# or
podman pull docker.io/library/httpd
```

## List running container
```bash
sudo docker ps

# or 
podman ps
```

## List containers (including stoped)
```bash
sudo docker ps -a

# or 
podman ps -a

## format output in JSON
podman ps -a --format json
```


## Create and Run container from image
```bash
sudo docker run httpd

# or
podman run httpd
```

## Create and Run container in ditached mode from image
```bash
sudo docker run -dit httpd

# or
 podman run -dit httpd
 ```

 ## Run container
 ```bash
 sudo docker start <container_id/container_name>

 # or

 podman start <container_id/container_name>

 podman start my-running-app
 podman start 53c6fd80a732

 ## Podman stop
 ```bash
$ podman ps
CONTAINER ID  IMAGE                           COMMAND           CREATED             STATUS             PORTS       NAMES
253c9777c32c  docker.io/library/httpd:latest  httpd-foreground  About a minute ago  Up About a minute              festive_banzai

podman stop 253c9777c32c
```

## Port binding and custom name 
```bash
sudo docker run -dit --name my-running-app -p 8080:80 httpd

# or 
podman run -dit --name my-running-app -p 8080:80 httpd
```

```bash
 curl http://localhost:8080/
```

## Interactive docker shell
```bash
docker exec -it <container_id/app name> /bin/bash

# or 
podman exec -it <container_id/app name> /bin/bash

podman exec -it my-running-app /bin/bash
```

## Delete docker image 
```bash
sudo docker image rm <image_id/image_name>

sudo docker image rm httpd
sudo docker image rm 97662d24417b

# sudo docker images

podman image rm <image_id/image_name>

podman image rm httpd
podman image rm 97662d24417b

# podman images
```

### universal read write access
```bash
chmod 666 myfile.txt
```

### Allow docker to run without sudoF
```bash
sudo chmod 666 /var/run/docker.sock
```

## Allow HTTP trafic for EC2 instance

1. EC2 > instances 
2. Click on insatnce hyperlink (`i-0ff11b89cc5168fa1`) > security tab
3. Hyplink under "Security groups" section (`sg-026dfc2efaa34401c`)
4. Edit inbounds rules > 
5. Type = All TCP, Source = My IP
6. Save rule


## Jenkinks

Documention: https://github.com/jenkinsci/docker/blob/master/README.md

```bash
docker run -p 8080:8080 -p 50000:50000 --restart=on-failure jenkins/jenkins:lts-jdk17
```

```bash
docker run -p 8080:8080 -p 50000:50000 --restart=on-failure -v jenkins_home:/var/jenkins_home jenkins/jenkins:lts-jdk17
```

```bash
podman pull docker.io/jenkins/jenkins:lts-jdk17
```

##### Jenkin intial setup

open EC2 instance public IP with port 8080

[http://34.229.157.0:8080/](http://34.229.157.0:8080/)

Copy the first admin password from ssh terminal or copy from local file.
`/var/jenkins_home/secrets/initialAdminPassword`


Insatll suggested plugin

Jenkins URL > Not now



