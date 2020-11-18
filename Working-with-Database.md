## Step 1 :: Add dependency of [Maria DB Client](https://mvnrepository.com/artifact/org.mariadb.jdbc/mariadb-java-client)
File = build.gradle
```
...
implementation 'org.mariadb.jdbc:mariadb-java-client:2.7.0'
...
```
## Step 2 :: Edit file application.properties
```
spring.datasource.url=jdbc:mariadb://${DB_HOST}:3306/demo
spring.datasource.username=${DB_USER}
spring.datasource.password=${DB_PASSWORD}
spring.datasource.driver-class-name=org.mariadb.jdbc.Driver

#none, update, create, create-drop
spring.jpa.hibernate.ddl-auto=create-drop 
spring.jpa.show-sql=true
```

Run
```
$set DB_HOST=<ip/host>
$set DB_USER=<user>
$set DB_PASSWORD=<password>
$gradlew bootRun
```