Welcome to the SpringBootTemplate wiki!

## Env Vars required
```
export MARIADB_PASS=EXAMPLE_PASSWORD
export SONAR_TOKEN=SONAR_QUBE_TOKEN
export jwt_secret=JWT_SECRET
```

## Run locally (db running required)
 Generate Jar
```
./mvnw -DskipTests -Dspring.profiles.active=dev clean install
```
 Run Jar
```
java -jar -Dspring.profiles.active=dev target/springboot-api-template-0.0.1-SNAPSHOT.jar 
```
## Generate Sonar Report
```
./mvnw test -Dspring.profiles.active=test org.sonarsource.scanner.maven:sonar-maven-plugin:sonar -Dsonar.login=${SONAR_TOKEN} -Dsonar.projectKey=springboot_template
```
 [SonarCloud URL](https://sonarcloud.io/summary/overall?id=springboot_template)

 Jacoco Report Index:```SpringBootTemplate/target/jacoco-report/index.html```