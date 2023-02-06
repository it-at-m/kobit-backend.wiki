### Maven Installation

Set the environment variables for `MAVEN_HOME` to `C:\Program Files\apache-maven-3.8.1`

![image](https://user-images.githubusercontent.com/53316058/216994010-ddb302b9-697d-49d0-bec9-c4429167d9a6.png)

### Java JDK Installation

Java Version JDK 11.0.10 can be downloaded from the Oracle website https://jdk.java.net/java-se-ri/11

Then set the environment variables for `JAVA_HOME` to `C:\Program Files\Java\jdk-11`

![image](https://user-images.githubusercontent.com/53316058/216994059-348c3245-16a6-4cc8-aa26-5f2c5d45814c.png)

### Backend SpringBoot Kickstarter

To start in the local environment, in the IDE change the configuration at VM-Options:

`-Dspring.profiles.active=local,no-security`

or with the following command:

`mvn clean spring-boot:run -``Dspring-boot.run``.jvmArguments="-Dspring.profiles.active=local,no-security"`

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