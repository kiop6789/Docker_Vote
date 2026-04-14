# Use the slim (alpine) Maven image as build
FROM maven:3.5-jdk-8-alpine AS build
# Set the container application directory to /app
WORKDIR /app
# ~~~ Installation des dépendances ~~~
# Copy pom.xml from the current folder to /app/pom.xml in the container
COPY pom.xml /app/pom.xml
# Execute the following commands in the container :
# mvn dependency:resolve
# mvn verify
RUN mvn dependency:resolve && mvn verify
# ~~~ Installation des sources ~~~
# Copy src/ folder to /app/src/ folder in the container
COPY src/ /app/src/
# Execute the command "mvn package" in the container
RUN mvn package -DskipTests
# ~~~ Exécution de l'application ~~~
# Now change the base Docker image to eclipse-temurin 8 (jre alpine version)
FROM eclipse-temurin:8-jre-alpine
# Copy from the 'build' container the produced jar to the root of this container
COPY --from=build /app/target/worker-jar-with-dependencies.jar /
# Define the command to be run when launching the container
CMD ["java", "-jar", "/worker-jar-with-dependencies.jar"]
