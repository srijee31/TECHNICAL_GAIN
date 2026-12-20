# ☁️ How Cloud Storage Works

## 1. Introduction

**Cloud storage** lets you save files on computers run by a service provider and access them over the internet. Instead of keeping the only copy on one phone or laptop, you can use the service to reach your files from different devices.

---

## 2. Real-Life Analogy

Think of cloud storage like a secure storage locker in a large facility:

- You place a file in the locker by uploading it.
- The storage service keeps track of which file belongs to your account.
- You sign in from another device to retrieve it.

The “cloud” is not in the sky—it is made of servers in data centers.

---

## 3. How a File Gets to the Cloud

1. **Choose a file:** You select a photo, document, or other file in an app or browser.
2. **Upload:** Your device sends the file to the provider over the internet.
3. **Store:** The service saves the file on its storage systems and associates it with your account and file details, such as its name and size.
4. **Sync:** If syncing is enabled, the service can make the file available to your other signed-in devices.
5. **Download or open:** When you request the file, the service checks access and sends the file back to your device.

Some providers keep extra copies or use other recovery methods, but the exact protection depends on the service and its settings.

---

## 4. Cloud Storage vs. a Database

| Cloud storage | Database |
|---|---|
| Commonly stores files such as photos and documents | Organizes information such as users, orders, and messages |
| Often returns a file when you open or download it | Often returns selected records or fields in response to a query |

An app may use both: a database can store a photo's description while cloud storage holds the photo itself.

---

## 5. Sync Is Not Always the Same as Backup

**Sync** keeps files aligned across devices. If a file is deleted or changed, that change may sync everywhere. A **backup** is a separate recovery copy designed to help restore data after loss or damage. Check the provider's version history, recycle bin, and backup settings rather than assuming sync alone is a backup.

---

## 6. Simple Summary

Cloud storage saves files on a provider's internet-connected servers so you can retrieve and sync them across devices. Your account controls access, and the provider's recovery and backup features depend on its design and settings.
