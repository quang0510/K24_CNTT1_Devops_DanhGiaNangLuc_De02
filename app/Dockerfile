# Giai đoạn build: dùng image có sẵn Gradle và JDK 17
FROM gradle:8.10-jdk17-alpine AS build
WORKDIR /src
COPY build.gradle settings.gradle ./
COPY src ./src
RUN gradle bootJar --no-daemon

# Giai đoạn chạy: chỉ chứa JRE 17 và tệp jar
FROM eclipse-temurin:17-jre-alpine
ARG APP_VERSION=dev
ENV APP_VERSION=${APP_VERSION}

RUN addgroup -S shop && adduser -S shop -G shop
WORKDIR /app
COPY --from=build --chown=shop:shop /src/build/libs/shoplite.jar /app/shoplite.jar

USER shop
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "/app/shoplite.jar"]
