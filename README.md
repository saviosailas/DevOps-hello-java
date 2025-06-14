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
```

#### docker image list

```bash
docker image list
```