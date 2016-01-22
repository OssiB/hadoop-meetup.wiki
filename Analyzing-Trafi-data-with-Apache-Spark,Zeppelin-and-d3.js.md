### Trafi data

### Installation

* sudo apt-get update
* sudo apt-get install git
* sudo apt-get install openjdk-7-jdk
* sudo apt-get install npm
* sudo apt-get install libfontconfig
* sudo apt-get install  unzip
* wget http://www.eu.apache.org/dist/maven/maven-3/3.3.3/binaries/apache-maven-3.3.3-bin.tar.gz
* sudo tar -zxf apache-maven-3.3.3-bin.tar.gz -C /usr/local/
* sudo ln -s /usr/local/apache-maven-3.3.3/bin/mvn /usr/local/bin/mvn
* git clone https://github.com/apache/incubator-zeppelin.git
* cd incubator-zeppelin
* mvn clean package -Pspark-1.5 -Phadoop-2.4 -Pyarn -Ppyspark -DskipTests 
