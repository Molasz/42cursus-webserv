# webserv

_This project has been created as part of the 42 curriculum by molasz-a & akozin._

> Part of [42 Barcelona — molasz-a](https://github.com/Molasz/42), a monorepo centralizing every project completed at 42 Barcelona.

## Description

**webserv** is a challenging project from the 42 curriculum that requires the creation of a complete HTTP web server from scratch in C++. The server must be able to handle multiple client connections simultaneously and serve static web pages.

This project provides a deep understanding of network programming, HTTP protocols, and the complexities of building a robust and scalable web server.

---

## Features

- **HTTP/1.1 Compliance:** The server aims to be compliant with the HTTP/1.1 protocol, handling various request methods (GET, POST, DELETE).
- **Multi-client Handling:** Uses `poll()` to manage multiple client connections simultaneously without blocking.
- **Configuration File:** The server is highly configurable through a custom configuration file, allowing you to define multiple virtual servers, each with its own root directory, error pages, and other settings.
- **Static Content:** Serves static files (HTML, CSS, images, etc.) from the specified root directory.
- **CGI (Common Gateway Interface):** Can execute CGI scripts to generate dynamic content.
- **Request Parsing:** A robust parser is implemented to handle incoming HTTP requests.
- **Response Generation:** Generates appropriate HTTP responses, including status codes, headers, and content.
- **Keep-Alive Connections:** Supports persistent connections to reduce latency.

---

## Architecture

![Skills](https://skillicons.dev/icons?i=cpp,linux)

The server is built around a non-blocking I/O model using `poll()`. This allows it to efficiently handle a large number of connections. The main components of the server are:

- **`Server`:** The core class that manages the server's lifecycle, including listening for incoming connections and handling events.
- **`ServerConfig`:** A class responsible for parsing the configuration file and storing the server's settings.
- **`Connect`:** Represents a client connection, managing the state of the request and response.
- **`RequestHeadParser`:** Parses the headers of incoming HTTP requests.
- **`ResponseGenerator`:** Generates the appropriate HTTP response based on the request.

This modular architecture allows for clear separation of concerns and makes the server easier to maintain and extend.

---

## ⚙️ Instructions

```bash
# Compile the web server
make

# Run the server with a configuration file
./webserv config/default.conf

# Cleanup
make clean
make fclean

# Recompile
make re
```

The `config` directory contains example configuration files that you can use to test the server.

---

_molasz-a | akozin · 42 Barcelona_
