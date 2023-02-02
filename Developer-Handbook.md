### Introduction

This manual is intended for programmers wishing to customize or extend KoBIT. Programmers wishing to extend or customize KoBIT are expected to know and understand the Java Springboot framework as well as object oriented design principles.

### Requirements

#### System Requirements

A developer PC with at least 16GB RAM (recommended 32GB RAM)

#### Developer Requirements

IDE IntelliJ or VSCode IDE

Java Version JDK: 11.0.10

Springboot Version: 2.7.5

Maven Apache Version: 3.8.1

### Installation

#### Maven Installation

Set the environment variables for `MAVEN_HOME` to `C:\Program Files\apache-maven-3.8.1`

#### Java JDK Installation

Java Version JDK 11.0.10 can be downloaded from the Oracle website https://jdk.java.net/java-se-ri/11

Then set the environment variables for `JAVA_HOME` to `C:\Program Files\Java\jdk-11`

#### Backend SpringBoot Kickstarter

To start in the local environment, in the IDE change the configuration at VM-Options:

`-Dspring.profiles.active=local,no-security`

or with the following command:

`mvn clean spring-boot:run -``Dspring-boot.run``.jvmArguments="-Dspring.profiles.active=local,no-security"`

---

Open with: http://localhost:39146/

Swagger: http://localhost:39146/swagger-ui.html

**Required controllers:**
CrudController.java
DownloadController.java
FaqController.java
GlossaryController
PartnerController
SupportOffersController
TrainingController
TreeController
UtilController
Benötigte Objekte:
Konfliktberatungsstellen
Ansprechpartner (von den jeweiligen Stellen)
Faq
TreeQuestion
TreeAnswer
Competence
CompetenceField
TreeEnd
Link
Contact
Department
SupportOffer
Email