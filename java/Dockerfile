# образ с установленной Java
FROM openjdk:17-ea-jdk-slim
WORKDIR /java
COPY test.java .
# компилируем исходный файл
RUN javac test.java
CMD [ "java", "test" ]