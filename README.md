# exp7java

A small Java (Maven) project used for the Jenkins CI/CD experiment. It has one
method, `App.add(int, int)`, a `main` method that prints a welcome message and a
sum, and a JUnit 5 test for `add`.

## Requirements

- Java 17
- Maven 3.x

## Build and test

```bash
mvn clean test
```

## Run

```bash
mvn -q compile
java -cp target/classes com.example.App
```

Expected output:

```
Welcome to Jenkins CI/CD
Sum = 40
```

## Jenkins

A Jenkins job for this repo can use these build steps:

```bash
mvn clean test
mvn package
```

The test results are written to `target/surefire-reports/`.
