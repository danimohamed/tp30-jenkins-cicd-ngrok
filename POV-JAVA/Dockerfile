ARG JAVA_RUNTIME=eclipse-temurin:17-jre
FROM ${JAVA_RUNTIME}
WORKDIR /App
COPY target/*.jar app.jar
EXPOSE 8282
ENTRYPOINT ["java","-jar","app.jar"]
