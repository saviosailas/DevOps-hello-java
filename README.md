# helloJava



## Install maven

https://maven.apache.org/download.cgi

```bash
# install from package manager
sudo apt install maven

# Or download from maven website
wget https://dlcdn.apache.org/maven/maven-3/3.9.10/binaries/apache-maven-3.9.10-bin.tar.gz
tar xzvf apache-maven-3.9.10-bin.tar.gz
sudo mkdir /opt/maven
sudo chown "$(whoami):$(id -gn)" /opt/maven
mv apache-maven-3.9.10/ /opt/maven/3.9.10

# updating shell path ($SHELL fish)
set -Ua fish_user_paths /opt/maven/3.9.10/bin
source ~/.config/fish/config.fish
```