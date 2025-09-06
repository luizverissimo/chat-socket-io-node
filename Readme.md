🗨️ Node.js Chat App with Socket.IO

This repository contains a simple real-time chat application built with Node.js and Socket.IO, designed to test and explore WebSocket-based communication.

🚀 Features

Real-time bidirectional communication using WebSockets.

Supports multiple connected clients.

Basic chat room interface with message broadcasting.

Lightweight backend with Express + Socket.IO.

Easy to extend for learning and experimenting.

🛠️ Tech Stack

Node.js – Backend runtime

Express.js – Minimal server framework

Socket.IO – Real-time WebSocket communication

HTML/CSS/JavaScript – Simple client interface

📂 Project Structure
/chat-app
├── server.js # Express + Socket.IO server
├── public/
│ ├── index.html # Chat UI
│ ├── style.css # Basic styling
│ └── client.js # Socket.IO client-side logic
└── package.json

▶️ Getting Started

Clone the repository:

git clone https://github.com/your-username/node-socket-chat.git
cd node-socket-chat

Install dependencies:

npm install

Start the server:

node server.js

Open your browser at:

http://localhost:3000

Open multiple tabs or browsers to test real-time messaging.

🎯 Purpose

This project is intended for:

Learning how WebSockets work in practice.

Experimenting with Socket.IO events.

Providing a base template for more advanced chat applications (private rooms, authentication, persistence, etc.).
