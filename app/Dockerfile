# Giai đoạn build: Gradle + JDK 17
FROM gradle:8.10.2-jdk17-alpine AS build
USER root
WORKDIR /workspace
COPY build.gradle settings.gradle ./
COPY src ./src
RUN gradle --no-daemon bootJar -x test

# Giai đoạn chạy: chỉ có JRE 17 và tệp jar
FROM eclipse-temurin:17-jre-alpine
WORKDIR /app

RUN addgroup -g 1001 -S app && adduser -u 1001 -S app -G app

COPY --from=build --chown=1001:1001 /workspace/build/libs/shoplite.jar /app/shoplite.jar

ARG APP_VERSION=dev
ENV APP_VERSION=${APP_VERSION}

USER 1001
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "/app/shoplite.jar"]
