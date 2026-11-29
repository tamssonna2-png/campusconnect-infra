FROM maven:3.9-eclipse-temurin-21 AS build
WORKDIR /src
COPY config-server/pom.xml .
RUN mvn -q -B dependency:go-offline
COPY config-server/src ./src
RUN mvn -q -B package -DskipTests

FROM eclipse-temurin:21-jre
WORKDIR /app
COPY --from=build /src/target/*.jar app.jar
COPY config-repo /config-repo
EXPOSE 8888
ENTRYPOINT ["java", "-jar", "app.jar"]