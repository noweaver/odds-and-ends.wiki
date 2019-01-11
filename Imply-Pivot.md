```
get https://cdn.azul.com/zulu/bin/zulu8.33.0.1-jdk8.0.192-linux_x64.tar.gz

sudo mkdir /usr/lib/jvm

sudo cp zulu8.30.0.1-jdk8.0.172-linux_i686.tar.gz /usr/lib/jvm/
sudo cd /usr/lib/jvm/
sudo tar -xzvf zulu8.30.0.1-jdk8.0.172-linux_i686.tar.gz


sudo mv zulu8.30.0.1-jdk8.0.172-linux_i686 zulu-8

sudo vi /etc/environment


// At the end of the PATH line add :/usr/lib/jvm/zulu-8/bin 
// JAVA_HOME="/usr/lib/jvm/zulu-8"

source /etc/environment

sudo update-alternatives --config java




```