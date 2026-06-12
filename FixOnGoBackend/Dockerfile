FROM eclipse-temurin:21-jdk-alpine

WORKDIR /app

COPY target/FixOnGoBackend-0.0.1-SNAPSHOT.jar /app/FixOnGoBackend-0.0.1-SNAPSHOT.jar

EXPOSE 8080

ENTRYPOINT ["java","-jar","/app/FixOnGoBackend-0.0.1-SNAPSHOT.jar"]