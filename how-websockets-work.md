# 🔌 How WebSockets Work

## 1. Introduction

A **WebSocket** is a communication method that lets a browser or app and a server keep one connection open and send messages to each other at any time.

With ordinary HTTP, a client usually sends a request and waits for a response. WebSockets are useful when information needs to move back and forth continuously, such as in a chat app or a live score board.

---

## 2. Real-Life Analogy

Think of ordinary HTTP like sending letters: each time you need an update, you send another request and wait for a reply.

A WebSocket is more like a phone call. Once both sides are connected, either side can speak whenever it has something to say.

---

## 3. How a WebSocket Connection Starts

A WebSocket connection begins with an HTTP request:

1. The browser asks the server to switch the connection to the WebSocket protocol.
2. The server accepts the request and replies that the protocol has switched.
3. The connection stays open so the browser and server can exchange messages in either direction.

After the connection is established, either side can send a message without waiting for the other side to request it first.

---

## 4. Message Flow Example

Imagine a live chat:

1. You open the chat and your app connects to the chat server.
2. You send “Hello” through the open WebSocket connection.
3. The server forwards the message to the other person's connected app.
4. The other person replies, and the server sends that message back through the same connection.

The app does not need to repeatedly ask, “Is there a new message?”

---

## 5. HTTP vs. WebSockets

| HTTP request and response | WebSocket |
|---|---|
| Commonly used for separate requests | Keeps a connection open |
| Client usually starts each exchange | Client or server can start sending messages |
| Good for loading pages or retrieving data | Good for live, two-way updates |

WebSockets often use `ws://` for an unencrypted connection and `wss://` for a connection protected with TLS, similar to how HTTPS protects regular web traffic. Secure sites should use `wss://`.

---

## 6. When WebSockets Are Useful

WebSockets can help with:

- Live chat and notifications
- Multiplayer games
- Live dashboards and sports scores
- Collaborative apps where users see changes quickly

For information that changes rarely, a normal HTTP request may be simpler. Keeping a connection open also uses server resources, so apps should close connections they no longer need.

---

## 7. Simple Summary

A **WebSocket** keeps a connection open between a client and a server so both can send messages in real time, without starting a new request for every update.
