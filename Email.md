# JavaMail API

```java
import javax.mail.*;
import javax.mail.internet.*;

public class SendEmail {

    public static void main(String[] args) throws Exception {

        // Create a new MimeMessage object
        MimeMessage message = new MimeMessage(Session.getDefaultInstance(System.getProperties()));

        // Set the sender's email address
        message.setFrom(new InternetAddress("from@example.com"));

        // Set the recipient's email address
        message.setRecipient(Message.RecipientType.TO, new InternetAddress("to@example.com"));

        // Set the subject of the email
        message.setSubject("This is a test email");

        // Set the body of the email
        message.setText("This is the body of the email.");

        // Send the email
        Transport.send(message);

    }

}
```

>  where:

`from@example.com` is the sender's email address

`to@example.com` is the recipient's email address

This is a test email is the subject of the email

This is the body of the email. is the body of the email

---

# Google Cloud Function

```java
import com.google.cloud.functions.Context;
import com.google.cloud.functions.HttpFunction;
import com.google.cloud.functions.HttpRequest;
import com.google.cloud.functions.HttpResponse;
import com.google.cloud.functions.Mail;

public class SendEmailFunction implements HttpFunction {

  @Override
  public void call(HttpRequest request, HttpResponse response, Context context) {
    // Get the email address from the request body.
    String emailAddress = request.getBody();

    // Create a new Mail object.
    Mail mail = new Mail();

    // Set the email address to send the email to.
    mail.setFrom("from@example.com");
    mail.setTo(emailAddress);
    mail.setSubject("This is a test email.");
    mail.setBody("This is the body of the email.");

    // Send the email.
    mail.send();

    // Respond with a success message.
    response.setStatusCode(200);
    response.setBody("Email sent successfully.");
  }
}
```

---

# [Using GCP App Enging](https://cloud.google.com/appengine/docs/legacy/standard/java/mail/sending-mail-with-mail-api)


`To send an email using Java and Google Cloud Platform, you can use the following steps:`

```
Create a Google Cloud Platform project and enable the Cloud Messaging API.
Create a service account and download its JSON key file.
Create a Java project and add the following dependencies to your pom.xml file:
```

```xml
<dependency>
  <groupId>com.google.cloud</groupId>
  <artifactId>google-cloud-messaging</artifactId>
  <version>1.2.0</version>
</dependency>
```

```
Create a Java class that implements the GoogleCloudMessaging.MessageSender interface. The following is an example of a class that sends an email message:
```

```java
public class EmailSender implements GoogleCloudMessaging.MessageSender {

  @Override
  public void sendMessage(String toAddress, String subject, String body) {
    // Create a Cloud Messaging message.
    GoogleCloudMessaging.Message message = new GoogleCloudMessaging.Message();
    message.setTo(toAddress);
    message.setSubject(subject);
    message.setBody(body);

    // Send the message.
    GoogleCloudMessaging.send(message);
  }
}
```

```
In your main method, create an instance of the EmailSender class and call the sendMessage() method to send the email message.
EmailSender sender = new EmailSender();
sender.sendMessage("to@example.com", "Subject", "Body");
```

---

# [Through Gmail Server](https://developers.google.com/gmail/api/guides/sending)

## To send an email using Google App Script, you can use the following code:

```java
function sendEmail(to, subject, body) {
  var mail = GmailApp.createEmail();
  mail.setSubject(subject);
  mail.setBody(body);
  mail.setTo(to);
  mail.send();
}
```


```java
package org.Test19;

import javax.mail.*;
import javax.mail.internet.InternetAddress;
import javax.mail.internet.MimeMessage;
import java.util.Properties;

class Mailer {
    public static void send(String from, String password, String to, String sub, String msg) {
        //Get properties object
        Properties props = new Properties();
        props.put("mail.smtp.host", "smtp.gmail.com");
        props.put("mail.smtp.socketFactory.port", "465");
        props.put("mail.smtp.socketFactory.class", "javax.net.ssl.SSLSocketFactory");
        props.put("mail.smtp.auth", "true");
        props.put("mail.smtp.port", "465");

        //get Session
        Session session = Session.getDefaultInstance(props, new Authenticator() {
            protected PasswordAuthentication getPasswordAuthentication() {
                return new PasswordAuthentication(from, password);
            }
        });

        //compose message
        try {
            MimeMessage message = new MimeMessage(session);
            message.addRecipient(Message.RecipientType.TO, new InternetAddress(to));
            message.setSubject(sub);
            message.setText(msg);
            //send message
            Transport.send(message);
            System.out.println("message sent successfully");
        } catch (MessagingException e) {
            throw new RuntimeException(e);
        }

    }
}
```