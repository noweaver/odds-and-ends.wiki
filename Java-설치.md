```
wget https://cdn.azul.com/zulu/bin/zulu1.8.0_66-8.11.0.1-x86lx64.zip
sudo mkdir /usr/lib/jvm
sudo cp zulu1.8.0_66-8.11.0.1-x86lx64.zip /usr/lib/jvm/
sudo cd /usr/lib/jvm/
sudo unzip zulu1.8.0_66-8.11.0.1-x86lx64.zip


sudo mv zulu8.30.0.1-jdk8.0.172-linux_i686 zulu-8

sudo vi /etc/environment


// At the end of the PATH line add :/usr/lib/jvm/zulu-8/bin 
// JAVA_HOME="/usr/lib/jvm/zulu-8"

source /etc/environment

sudo update-alternatives --config java
```