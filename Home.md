Welcome to the nfms-utils wiki!



## Maven configuration

This project is configured to use the the nfms _maven repository_.

### Fetch nfms libs from the nfms repository:
In the ```<repositories>``` element add the nmfs4redd repo:
```
        <repository>
            <id>nfms4redd</id>
            <name>nfms4redd maven repository</name>
            <url>http://maven.nfms4redd.org/</url>
        </repository>
```
### Deploy nfms libs into the nfms repository:
In the ```<distributionManagement>``` element you have to declare:
```
    <distributionManagement>
        <repository>
            <id>nfms4redd</id>
            <url>ftp://maven.nfms4redd.org/repo</url>
            <uniqueVersion>false</uniqueVersion>
        </repository>
    </distributionManagement>
```

Credentials are not disseminated along with the pom file, so you need to create the ```settings.xml``` file in your ```{HOMEDIR}/.m2/settings.xml```.  
In the ```<servers>``` you need to define the nfms4redd server creds:
```
    <server>
      <id>nfms4redd</id>
      <username>MAVENUSER</username>
      <password>MAVENPW</password>
    </server>
```
MAVENUSER and MAVENPW are defined inside the private docs.

In order to build and deploy a new version (or snapshot) of the artifact you have toissue the command
```
   mvn clean install deploy
```