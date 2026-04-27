# Maven-Docker-Project

## 📌 Project Overview

This project demonstrates how to build a simple Java application using **Maven** and containerize it using **Docker**. It is designed as a beginner-friendly DevOps project to understand build automation and containerization.

---

## 🛠️ Tech Stack

* Java (JDK 17)
* Apache Maven
* Docker

---

## 📂 Project Structure

```
docker-demo/
 ├── src/
 │   └── main/java/com/example/App.java
 ├── target/
 │   └── docker-demo-1.0-SNAPSHOT.jar
 ├── Dockerfile
 ├── pom.xml
 ├── .gitignore
 └── README.md
```

---

## ⚙️ Prerequisites

Make sure the following are installed:

* Java (JDK 17 or above)
* Maven
* Docker

Check versions:

```
java -version
mvn -version
docker --version
```

---

## 🔨 Build the Project (Maven)

Compile and package the application:

```
mvn clean package
```

After build, JAR file will be available in:

```
target/docker-demo-1.0-SNAPSHOT.jar
```

---

## 🐳 Docker Setup

### 📌 Step 1: Create Docker Image

```
docker build -t docker-demo .
```

### 📌 Step 2: Run Docker Container

```
docker run docker-demo
```

### ✅ Output

```
Hello from Docker + Maven 🚀
```

---

## 📄 Dockerfile

```
# 🚀 Maven + Docker Project

## 📌 Project Overview

This project demonstrates how to build a simple Java application using **Maven** and containerize it using **Docker**. It is designed as a beginner-friendly DevOps project to understand build automation and containerization.

---

## 🛠️ Tech Stack

* Java (JDK 17)
* Apache Maven
* Docker

---

## 📂 Project Structure

```
docker-demo/
 ├── src/
 │   └── main/java/com/example/App.java
 ├── target/
 │   └── docker-demo-1.0-SNAPSHOT.jar
 ├── Dockerfile
 ├── pom.xml
 ├── .gitignore
 └── README.md
```

---

## ⚙️ Prerequisites

Make sure the following are installed:

* Java (JDK 17 or above)
* Maven
* Docker

Check versions:

```
java -version
mvn -version
docker --version
```

---

## 🔨 Build the Project (Maven)

Compile and package the application:

```
mvn clean package
```

After build, JAR file will be available in:

```
target/docker-demo-1.0-SNAPSHOT.jar
```

---

## 🐳 Docker Setup

### 📌 Step 1: Create Docker Image

```
docker build -t docker-demo .
```

### 📌 Step 2: Run Docker Container

```
docker run docker-demo

    output



<img width="2880" height="1800" alt="image" src="https://github.com/user-attachments/assets/6669925b-426d-46c7-b301-a3e52f94f16b" />




Hello from Docker + Maven 🚀
```

---

## 📄 Dockerfile

```


    # ---------- Stage 1: Build ----------
    FROM maven:3.8.7-openjdk-11 AS builder

    WORKDIR /app

    # Copy project files
    COPY pom.xml .
    COPY src ./src

    # Build the JAR
    RUN mvn clean package -DskipTests

    # ---------- Stage 2: Run ----------
    FROM openjdk:11-jdk-slim

    WORKDIR /app

    # Copy JAR from builder stage
    COPY --from=builder /app/target/docker-demo-1.0-SNAPSHOT.jar app.jar

    # Expose port (optional if your app uses it)
    EXPOSE 8080

    # Run the application
    ENTRYPOINT ["java", "-jar", "app.jar"]



    ---

   ## 📦 Useful Commands

   | Command      | Description        |
   | ------------ | ------------------ |
   | mvn clean    | Clean build files  |
   | mvn package  | Build JAR          |
   | docker build | Build Docker image |
   | docker run   | Run container      |

    ---

## 🎯 Learning Outcomes

* Understand Maven project structure
* Build Java applications using Maven
* Create Docker images
* Run applications inside containers

---

## 🚀 Future Improvements

* Add Jenkins CI/CD pipeline
* Use multi-stage Docker build
* Deploy on Kubernetes
`

---

## 📦 Useful Commands

| Command      | Description        |
| ------------ | ------------------ |
| mvn clean    | Clean build files  |
| mvn package  | Build JAR          |
| docker build | Build Docker image |
| docker run   | Run container      |

---

## 🎯 Learning Outcomes

* Understand Maven project structure
* Build Java applications using Maven
* Create Docker images
* Run applications inside containers

---

## 🚀 Future Improvements

* Add Jenkins CI/CD pipeline
* Use multi-stage Docker build
* Deploy on Kubernetes

---

## 👨‍💻 Author

jeny

---

