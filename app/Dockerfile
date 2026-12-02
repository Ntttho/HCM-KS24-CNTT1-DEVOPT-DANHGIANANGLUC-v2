FROM gradle:8.10.2-jdk17 AS build

USER root
WORKDIR /app
COPY . .
RUN gradle --no-daemon bootJar

FROM eclipse-temurin:17-jre-alpine

WORKDIR /app
RUN apk add --no-cache curl && \
    addgroup -S shoplite && \
    adduser -S shoplite -G shoplite
COPY --from=build /app/build/libs/shoplite.jar app.jar
ARG APP_VERSION=dev
ENV APP_VERSION=${APP_VERSION}
USER shoplite
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "app.jar"]
