# 🧱 How Firewalls Work

## 1. Introduction

A **firewall** is a security tool that checks network traffic and decides what to allow or block. It can help protect one device or an entire network from unwanted connections.

A firewall follows rules set by its software, administrator, or device owner. It does not automatically understand whether every allowed message is safe.

---

## 2. Real-Life Analogy

Think of a firewall like a security guard at a building entrance. The guard checks who or what is trying to enter and follows rules about which visitors are allowed through.

A network firewall does something similar with data moving into or out of a device or network.

---

## 3. What a Firewall Checks

Depending on its type and settings, a firewall can check details such as:

- The source and destination IP addresses
- The network port being used
- The type of connection or protocol
- Whether the traffic is part of a connection that was already allowed

It then compares those details with its rules and allows, blocks, or sometimes records the traffic.

---

## 4. A Simple Example

Suppose you open a website from home:

1. Your device starts a connection to the website's server.
2. The firewall checks whether that outgoing connection is allowed.
3. If it is allowed, the website's reply can return as part of that connection.
4. An unexpected incoming connection that does not match an allowed rule may be blocked.

Rules can also intentionally allow incoming traffic—for example, when a server needs to accept connections on a specific port.

---

## 5. Types of Firewalls

| Type | What it protects |
|---|---|
| Device or host firewall | One computer, phone, or server; it may control traffic for individual apps |
| Network firewall | Devices or services connected through a network, such as a home or company network |

Home routers and computer operating systems commonly include firewall features.

---

## 6. What a Firewall Does Not Do

A firewall is not the same as antivirus software, and it does not encrypt traffic by itself. It can reduce unwanted network connections, but it cannot guarantee that every allowed connection is trustworthy or that a device is free of malware.

---

## 7. Simple Summary

A **firewall** checks network traffic against rules and allows or blocks connections. It is one layer of security, alongside practices such as keeping software updated and using secure connections.
