# 🛡️ How a VPN Works

## 1. Introduction

A **VPN** (Virtual Private Network) creates an encrypted connection, often called a **tunnel**, between your device and a VPN server. It can help protect selected internet traffic while it travels across networks such as public Wi-Fi.

---

## 2. Real-Life Analogy

Imagine sending a letter through a locked tube that runs across a public room to a trusted delivery office. People in the room can see that the tube is there, but they cannot easily read the letter inside it.

The VPN tunnel protects traffic between your device and the VPN server. The VPN server then connects to the website or service you want to reach.

---

## 3. How a VPN Connection Works

1. You turn on a VPN app and connect to a VPN server.
2. Your device creates an encrypted tunnel to that server.
3. Selected internet traffic travels through the tunnel.
4. The VPN server forwards the traffic to the destination website.
5. The website's response returns through the VPN server and the tunnel to your device.

To the website, the connection usually appears to come from the VPN server's public IP address rather than your device's regular public IP address.

---

## 4. Example: Using Public Wi-Fi

Suppose you connect to Wi-Fi at a café and turn on a VPN:

- The café's network can see that your device is connected to a VPN server.
- The tunnel makes it harder for people on that local network to inspect the traffic inside it.
- The VPN server forwards your selected traffic to the websites you visit.

For website visits, **HTTPS still matters**: it protects the browser-to-website connection, while the VPN protects traffic on the route between your device and the VPN server.

---

## 5. VPN vs. HTTPS

| VPN | HTTPS |
|---|---|
| Protects selected traffic between your device and the VPN server | Protects data exchanged between your browser and a specific website |
| Routes traffic through a VPN server | Does not normally change the public IP address the website sees |
| Requires trusting the VPN provider | Relies on the website's TLS certificate and browser checks |

They can be used together; one does not replace the other.

---

## 6. What a VPN Does Not Do

A VPN does **not** make you completely anonymous. Websites can still recognize you when you sign in or through other tracking methods. The VPN provider also becomes an important party to trust, and a VPN cannot protect you from every scam, malware, or account-security problem.

---

## 7. Simple Summary

A **VPN** sends selected internet traffic through an encrypted tunnel to a VPN server, which then connects to websites on your behalf. It can improve privacy on the route, but it does not make you invisible online.
