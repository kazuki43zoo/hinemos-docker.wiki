```
docker run --rm -v $(pwd):/work -v $HOME/.m2:/root/.m2 -it -w /work -e LANG=C.utf8 -e JAVA_HOME=/opt/java/openjdk eclipse-temurin:21-jdk ./mvnw clean package -DskipTests
```
