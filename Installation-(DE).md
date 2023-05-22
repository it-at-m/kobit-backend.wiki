### Maven-Installation

Setzen Sie die Umgebungsvariablen für `MAVEN_HOME` auf `C:\Programmdateien\apache-maven-3.8.1`

![image](https://user-images.githubusercontent.com/53316058/216994010-ddb302b9-697d-49d0-bec9-c4429167d9a6.png)

Gehen Sie in den Wurzelbereich des Projekts und installieren Sie die Abhängigkeiten über `mvn install`.

### Java JDK-Installation

Die Java Version JDK 11.0.10 kann von der Oracle Website https://jdk.java.net/java-se-ri/11 heruntergeladen werden.

Dann setzen Sie die Umgebungsvariablen für `JAVA_HOME` auf `C:\Program Files\Java\jdk-11`

![image](https://user-images.githubusercontent.com/53316058/216994059-348c3245-16a6-4cc8-aa26-5f2c5d45814c.png)

### IntelliJ Lokale Umgebungskonfiguration

Klicken Sie zunächst unter Run auf Edit Configurations:

![image](https://user-images.githubusercontent.com/53316058/217601369-ba3faae0-3bae-4eca-b684-c6c3ba35afc7.png)

Erstellen Sie eine neue Anwendung mit dem Namen Kobit-Backend:

![create_application](https://user-images.githubusercontent.com/53316058/217594718-ae91b969-4a4c-4dfa-aea1-bd1261b52d99.JPG)

Fügen Sie den Pfad zu Ihrer JAVA JRE 11 hinzu:

![java_jre](https://user-images.githubusercontent.com/53316058/217595015-d2154769-6877-47ad-840d-0296045a819b.JPG)

Füllen Sie dann mit der JAVA Hauptklasse `de.muenchen.kobit.backend.MicroServiceApplication` :

![fill_application](https://user-images.githubusercontent.com/53316058/217595606-533c0160-d484-4b37-8e77-ba2580f2f368.JPG)

Fügen Sie das Spring-Profil `-Dspring.profiles.active=local` mit Modify Options und Add VM options hinzu:

![image](https://user-images.githubusercontent.com/53316058/217602173-59b9d9c5-092d-401e-93a0-55c6ac83d237.png)

Setzen Sie das Arbeitsverzeichnis auf das gesamte Backend: `C:\Benutzer\Ihr_Benutzername\Projekte\kobit\kobit-backend`

Fügen Sie schließlich die folgenden Umgebungsvariablen hinzu:

Für SSO:

`CLIENT_ID=IHRE_SSO_CLIENT_ID;`

`KEY_URI=IHR_SSO_KEY_URI;`

Für die Datenbank:

`DATENBANK_ADRESSE=IHRE_DATENBANK_ADRESSE;`

`DATENBANK_PASSWORT=IHR_DATENBANK_PASSWORT;`

`DATENBANK_BENUTZERNAME=IHR_DATENBANK_BENUTZERNAME;`

Für AWS S3 Bucket:

`AWS_S3_BUCKET_NAME=IHR_AWS_S3_BUCKET_NAME;`

`AWS_S3_ACCESS_KEY=IHR_AWS_S3_ACCESS_KEY;`

`AWS_S3_SECRET_KEY=IHR_AWS_S3_SECRET_KEY;`

`AWS_S3_HOSTNAME=IHR_AWS_S3_HOSTNAME;`

Für E-Mail:

`NO_REPLY_MAIL=IHRE_NO_REPLY_EMAIL;`

`SMTP_HOST=udn;`

`SMTP_PORT=25;`

`USER_URI=DEIN_BENUTZER_URI`

### Backend SpringBoot Kickstarter

Um in der lokalen Umgebung zu starten, ändern Sie in der IDE die Konfiguration unter VM-Optionen:

`-Dspring.profiles.active=local,no-security`

oder mit dem folgenden Befehl:

`mvn clean spring-boot:run -``Dspring-boot.run``.jvmArguments="-Dspring.profiles.active=local,no-security"`

Öffnen mit: http://localhost:39146/

Swagger: http://localhost:8080/swagger-ui.html