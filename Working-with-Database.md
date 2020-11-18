## Step 1 :: Edit file application.properties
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