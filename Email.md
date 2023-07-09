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

> where:

`from@example.com is the sender's email address`
`to@example.com is the recipient's email address`
`This is a test email is the subject of the email`
`This is the body of the email. is the body of the email`

---

# Through Gmail Server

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