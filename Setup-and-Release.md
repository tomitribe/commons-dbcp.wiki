## Prerequisites:
* Java 7
* Maven 3.3.9

## Build and test
```  
 mvn clean install
```

## Release and deploy
   
```
mvn -DpreparationGoals=clean release:prepare -DreleaseVersion=2.1-TT.1 -DdevelopmentVersion=2.1-TT.2-SNAPSHOT
#Provide the Git TAG number when prompted
mvn release:perform
git push
git push tomitribe --tags
```