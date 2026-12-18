# 📲 How Push Notifications Work

## 1. Introduction

A **push notification** is an alert that an app or website can send to your device even when you are not actively using it.

For example, a messaging app may show “You have a new message” on your lock screen. The notification is delivered through operating-system services rather than by the app constantly checking for updates itself.

---

## 2. Real-Life Analogy

Think of a push-notification service like a mail-sorting center. An app's server hands the center an alert and says which device should receive it. The center routes the alert to that device, even if the app is not open.

---

## 3. How a Push Notification Reaches Your Device

1. **Permission:** The app asks whether it may send notifications. You can allow or deny this.
2. **Device address:** If allowed, the operating system's notification service gives the app a device token—a changing identifier used to route notifications to that app installation.
3. **App server:** The app sends that token to its own server so it can request a notification later.
4. **An event happens:** For example, someone sends you a message or a delivery status changes.
5. **Notification request:** The app's server sends the alert and device token to the platform's push service.
6. **Delivery:** The push service routes the alert to the device, and the operating system can display it or pass it to the app.

On Apple devices, Apple's Push Notification service (APNs) handles delivery. Android apps commonly use Firebase Cloud Messaging (FCM).

---

## 4. Example: A New Chat Message

When a friend messages you:

1. The messaging app's server receives the new message.
2. If your device is not actively using the app, the server asks the push service to alert it.
3. Your phone may show a notification on the lock screen.
4. When you open the app, it can fetch the latest conversation from its server.

The alert is often just a short signal or preview; it is not necessarily the full message itself.

---

## 5. Push Notifications vs. Constant Checking

| Push notifications | Repeated checking (polling) |
|---|---|
| A service sends an alert when there is something new | An app repeatedly asks a server whether there is something new |
| Can reduce unnecessary requests and battery use | Frequent checks can use extra network and battery resources |
| Delivery may be delayed or blocked by device settings | The app only sees updates when it checks again |

Push delivery is not guaranteed to be instant. Network conditions, battery-saving settings, notification permissions, and platform rules can affect when an alert appears.

---

## 6. Simple Summary

A **push notification** travels from an app's server through a platform push service to your device, where the operating system can show the alert—even when the app is not open.
