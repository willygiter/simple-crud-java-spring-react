# Etapa 1: compilar con Gradle 6.4.1 y JDK 8
FROM gradle:6.4.1-jdk8 AS build
USER root
WORKDIR /app
COPY build.gradle settings.gradle ./
COPY src ./src
RUN gradle bootJar -x test --no-daemon

# Etapa 2: ejecutar solo el JAR con JRE 8
FROM eclipse-temurin:8-jre-alpine
WORKDIR /app
COPY --from=build /app/build/libs/*.jar app.jar
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "app.jar"]