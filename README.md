# Node.js HTTP Server - Request/Response Demo

A lightweight Node.js HTTP server implementation using the native `http` module. This project demonstrates core HTTP concepts including request handling, response generation, routing, and status code management without external frameworks.

## 📋 Table of Contents

- [Features](#-features)
- [Prerequisites](#-prerequisites)
- [Installation](#-installation)
- [Usage](#-usage)
- [Architecture](#-architecture)
- [API Documentation](#api-documentation)
- [Request/Response Flow](#requestresponse-flow)
- [Code Explanation](#code-explanation)
- [Project Structure](#project-structure)
- [Technologies Used](#technologies-used)
- [Development](#development)
- [Troubleshooting](#troubleshooting)
- [Contributing](#contributing)
- [License](#license)

## ✨ Features

- **Native HTTP Module**: Uses Node.js built-in `http` module (no external dependencies)
- **Routing System**: Implements basic URL-based routing with nested conditionals
- **HTTP Status Codes**: Proper status code handling (200 OK, 404 Not Found)
- **Content-Type Headers**: Sets appropriate headers for HTML responses
- **Request Handling**: Demonstrates access to `req.url` and `req.headers`
- **Response Generation**: Creates and sends HTML responses

## 📋 Prerequisites

- **Node.js**: Version 12.x or higher (LTS recommended)
- **npm**: Version 6.x or higher (comes bundled with Node.js)
- **Git**: For cloning the repository

### Verifying Installation

```bash
node --version    # Should show v12.x or higher
npm --version     # Should show 6.x or higher
```

## �️ Installation

### Clone the Repository

```bash
git clone <your-repo-url>
cd app.js--req-res
```

### Install Dependencies

```bash
npm install
```

**Note**: This project uses minimal dependencies. The `http` package in `package.json` is a placeholder - Node.js includes the `http` module natively.

## � Usage

### Starting the Server

```bash
node app.js
```

Expected output:
```
Server is created
Server is running
```

### Accessing Endpoints

Once the server is running, open your browser or use `curl`:

```bash
# Using curl
curl http://localhost:3000/
curl http://localhost:3000/home
curl http://localhost:3000/about
curl http://localhost:3000/node
curl http://localhost:3000/invalid  # Returns 404
```

Or navigate in your browser:
- `http://localhost:3000/` - Root endpoint
- `http://localhost:3000/home` - Home page
- `http://localhost:3000/about` - About page
- `http://localhost:3000/node` - Node.js project page
- Any other route - Returns 404

### Stopping the Server

Press `Ctrl+C` in the terminal to stop the server.

## � Architecture

### Server Creation Flow

```
1. HTTP Server Created
   └── http.createServer() called
   └── Request handler function registered
   
2. Server Listening
   └── server.listen(3000) starts listening
   └── Callback executes on successful start
   
3. Request Handling
   └── Incoming request received
   └── req.url checked against routes
   └── Response generated and sent
```

### Routing Logic

The server uses nested if-else statements to check routes in order:
1. Check if `req.url === '/'`
2. Else check if `req.url === '/home'`
3. Else check if `req.url === '/about'`
4. Else check if `req.url === '/node'`
5. Else return 404

## 📡 API Documentation

### Endpoints

| Endpoint | HTTP Method | Status Code | Content-Type | Response Body |
|----------|-----------|-------------|--------------|---------------|
| `/` | GET | `200` | `text/html` | `<h1>Hello World</h1>` |
| `/home` | GET | `200` | `text/html` | `<h1>Welcome home</h1>` |
| `/about` | GET | `200` | `text/html` | `<h1>Welcome to About Us</h1>` |
| `/node` | GET | `200` | `text/html` | `<h1>Welcome to my Node Js project</h1>` |
| `/*` (any other) | GET | `404` | `text/html` | `<h1>Page Not Found</h1>` |

### Request Object Properties

The server has access to (commented in code):
- `req.url` - The request URL path
- `req.headers` - HTTP headers object
- `req.method` - HTTP method (GET, POST, etc.)

### Response Methods Used

- `res.setHeader(name, value)` - Sets HTTP response headers
- `res.statusCode` - Sets HTTP status code
- `res.end(data)` - Sends response and closes connection

## 🔄 Request/Response Flow

```
Client Request
    │
    ▼
HTTP Server (app.js)
    │
    ├─► Parse req.url
    │
    ├─► Route Matching
    │   ├─► '/' → 200 + "Hello World"
    │   ├─► '/home' → 200 + "Welcome home"
    │   ├─► '/about' → 200 + "Welcome to About Us"
    │   ├─► '/node' → 200 + "Welcome to my Node Js project"
    │   └─► Other → 404 + "Page Not Found"
    │
    └─► Send Response
         │
         ▼
    Client Response
```

## 💻 Code Explanation

### Key Components

#### 1. Server Creation

```javascript
const server = http.createServer((req, res) => {
    // Request handler
});
```

- Creates an HTTP server instance
- Registers a request handler callback
- Handler receives `req` (request) and `res` (response) objects

#### 2. Header Setting

```javascript
res.setHeader('Content-Type', 'text/html');
```

- Sets the `Content-Type` header before sending response
- Tells the client to expect HTML content
- Must be called before `res.end()`

#### 3. Routing Logic

```javascript
if(req.url === '/') {
    res.statusCode = 200;
    res.end('<h1>Hello World</h1>');
} else {
    // Nested checks...
}
```

- Checks `req.url` property for route matching
- Sets `statusCode` before ending response
- `res.end()` sends response and closes connection

#### 4. Server Listening

```javascript
server.listen(3000, () => {
    console.log('Server is running');
});
```

- Starts server listening on port 3000
- Callback executes when server is ready
- Server continues running until stopped

## � Project Structure

```
app.js--req-res/
│
├── app.js              # Main server implementation
│   └── HTTP server logic, routing, request handling
│
├── package.json        # Project metadata and dependencies
│   ├── name: "app.js--req-res"
│   ├── version: "1.0.0"
│   └── dependencies: http (placeholder)
│
└── README.md          # Project documentation
```

## 💻 Technologies Used

### Core Technologies

- **Node.js**: JavaScript runtime built on Chrome's V8 JavaScript engine
  - Provides `http` module for creating HTTP servers
  - Event-driven, non-blocking I/O model

- **HTTP Module**: Node.js built-in module
  - `http.createServer()` - Creates HTTP server
  - `http.Server` - Server class
  - No external dependencies required

### Why Native HTTP Module?

- **Learning**: Understanding HTTP fundamentals without framework abstraction
- **Lightweight**: No external dependencies
- **Performance**: Direct access to Node.js HTTP capabilities
- **Control**: Full control over request/response handling

## 🔧 Development

### Modifying Routes

To add a new route, edit `app.js`:

```javascript
if(req.url === '/newroute') {
    res.statusCode = 200;
    res.end('<h1>New Route</h1>');
} else {
    // Existing routes...
}
```

### Adding Different Content Types

```javascript
// JSON response
res.setHeader('Content-Type', 'application/json');
res.end(JSON.stringify({ message: 'Hello' }));

// Plain text
res.setHeader('Content-Type', 'text/plain');
res.end('Hello World');
```

### Development Workflow

1. Edit `app.js`
2. Save changes
3. Stop server (`Ctrl+C`)
4. Restart server (`node app.js`)
5. Test changes

### Recommended Improvements

For production or advanced use cases, consider:
- Using Express.js for better routing
- Implementing middleware support
- Adding request body parsing
- Implementing proper error handling
- Adding logging/monitoring
- Using environment variables for configuration
- Implementing async/await patterns

## 🔧 Troubleshooting

### Port Already in Use

**Error**: `Error: listen EADDRINUSE: address already in use`

**Solution**:
```bash
# Find process using port 3000
# Windows:
netstat -ano | findstr :3000

# Kill the process or change port in app.js
server.listen(3001, () => { ... });  # Use different port
```

### Server Not Starting

**Check**:
- Node.js is installed: `node --version`
- No syntax errors in `app.js`
- Port is available

### 404 on All Routes

**Check**:
- Server is running (check console for "Server is running")
- Using correct URL format (`http://localhost:3000/route`)
- No typos in route paths

## 🤝 Contributing

Contributions are welcome! Please follow these guidelines:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmzingFeature'`)
4. Push to the branch (`git push origin feature/AmzingFeature`)
5. Open a Pull Request

### Code Style

- Use consistent indentation (2 or 4 spaces)
- Add comments for complex logic
- Follow existing code structure

## 📄 License

This project is licensed under the ISC License - see the LICENSE file for details.

## 👤 Author

**Yashav Shukla**

---

## 📚 Additional Resources

- [Node.js HTTP Module Documentation](https://nodejs.org/api/http.html)
- [MDN Web Docs - HTTP](https://developer.mozilla.org/en-US/docs/Web/HTTP)
- [Express.js Documentation](https://expressjs.com/) (for advanced routing)

---

**Note**: This is an educational project demonstrating HTTP server fundamentals. For production applications, consider using established frameworks like Express.js, Fastify, or Koa for better routing, middleware, and error handling capabilities.
