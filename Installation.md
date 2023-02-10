### Maven Installation

Set the environment variables for `MAVEN_HOME` to `C:\Program Files\apache-maven-3.8.1`

![image](https://user-images.githubusercontent.com/53316058/216994010-ddb302b9-697d-49d0-bec9-c4429167d9a6.png)

Go into the root part of the project and install the dependencies via `mvn install`.

### Java JDK Installation

Java Version JDK 11.0.10 can be downloaded from the Oracle website https://jdk.java.net/java-se-ri/11

Then set the environment variables for `JAVA_HOME` to `C:\Program Files\Java\jdk-11`

![image](https://user-images.githubusercontent.com/53316058/216994059-348c3245-16a6-4cc8-aa26-5f2c5d45814c.png)

### IntelliJ Local Environment Configuration

First under Run click on Edit Configurations:

![image](https://user-images.githubusercontent.com/53316058/217601369-ba3faae0-3bae-4eca-b684-c6c3ba35afc7.png)

Create a new application with the name Kobit-Backend:

![create_application](https://user-images.githubusercontent.com/53316058/217594718-ae91b969-4a4c-4dfa-aea1-bd1261b52d99.JPG)

Add the path to your JAVA JRE 11:

![java_jre](https://user-images.githubusercontent.com/53316058/217595015-d2154769-6877-47ad-840d-0296045a819b.JPG)

Then fill with JAVA main class `de.muenchen.kobit.backend.MicroServiceApplication` :

![fill_application](https://user-images.githubusercontent.com/53316058/217595606-533c0160-d484-4b37-8e77-ba2580f2f368.JPG)

Add the Spring profile `-Dspring.profiles.active=local` with Modify Options and Add VM options:

![image](https://user-images.githubusercontent.com/53316058/217602173-59b9d9c5-092d-401e-93a0-55c6ac83d237.png)

Set the working directory to the entire backend: `C:\user\your_username\projects\kobit\kobit-backend`

Finally add the following environment variables:

`CLIENT_ID=YOUR_SSO_CLIENT_ID;`

`DATABASE_ADDRESS=YOUR_LOCALHOST_DATABASE_ADDRESS;`

`DATABASE_PASSWORD=YOUR_LOCAL_DATABASE_PASSWORD;`

`DATABASE_USERNAME=YOUR_LOCAL_DATABASE_USERNAME;`

`KEY_URI=YOUR_SSO_KEY_URI;`

`NO_REPLY_MAIL=YOUR_NO_REPLY_EMAIL;`

`SMTP_HOST=udn;`

`SMTP_PORT=25;`

`USER_URI=YOUR_USER_URI`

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