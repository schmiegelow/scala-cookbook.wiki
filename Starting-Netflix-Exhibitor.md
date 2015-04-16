1. Download pom.xml from https://raw.github.com/Netflix/exhibitor/master/exhibitor-standalone/src/main/resources/buildscripts/standalone/maven/pom.xml

2. run mvn clean package

3. run java -jar target/exhibitor-1.5.5.jar -c zookeeper --zkconfigconnect localhost:2181 --zkconfigzpath /exhibitor/config -port 9080