# ✉️ How Email Works

## 1. Introduction

When you send an email, it usually travels from your mail app to your provider's mail server, then across the internet to the recipient's mail server. The recipient can read it later from a phone, computer, or web browser.

Several different systems work together behind the scenes to move and store the message.

---

## 2. Real-Life Analogy

Think of email like sending a letter through a postal system:

- Your mail app is where you write the letter.
- Your provider's outgoing mail server is the local post office.
- The recipient's mail server is the destination post office and mailbox.
- The recipient's mail app is how they check that mailbox.

---

## 3. The Journey of an Email

Suppose Alex sends an email to Sam:

1. **Write and send:** Alex writes the message in a mail app and presses **Send**.
2. **Submit to an outgoing server:** The app securely connects to Alex's provider's mail server. Email apps commonly use **SMTP** to send messages.
3. **Find the destination:** The sending server looks up the recipient's email domain. DNS **MX records** identify which mail servers receive email for that domain.
4. **Transfer the message:** The sending server delivers the email to the recipient's mail server, typically using SMTP between mail servers.
5. **Store the email:** The recipient's server places the message in the recipient's mailbox and may also check it for spam or harmful content.
6. **Read the email:** Sam's mail app syncs the mailbox, often using **IMAP**, or Sam opens it through webmail.

If both people use the same provider, the provider may route the message internally instead of sending it to another provider.

---

## 4. Common Email Protocols

| Protocol | Main job |
|---|---|
| SMTP | Sends email from an app to a mail server and between mail servers |
| IMAP | Keeps messages synchronized between the server and mail apps |
| POP3 | Downloads messages from a mailbox, often to one device |

Most people do not need to configure these protocols manually; their mail app handles the connection settings.

---

## 5. Why an Email May Be Delayed or Rejected

- The recipient address may not exist or may be typed incorrectly.
- A mail server may temporarily be unavailable, so the sending server may try again later.
- Spam or security checks may block or quarantine the message.
- A large attachment may exceed a provider's size limit.

---

## 6. Simple Summary

Email moves from a sender's app to mail servers using **SMTP**. DNS helps find the recipient's mail server, which stores the message until the recipient checks it with a mail app or webmail.
