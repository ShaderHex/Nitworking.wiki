# **Home - Welcome to the Nitworking framework**

## Overview
Welcome to the documentation for Nitworking, a powerful and flexible C++ framework designed for beginners to easily host websites.

### Key Features:
- **Easy to use.**
- **Achieve more with less effort.**
- **Easy to setup.**

This framework simplifies tasks such as [example task 1], [example task 2], and [example task 3].

---

## **Installation Guide**

### Prerequisites
Before you start, make sure you have the following software installed:
- C++ compiler (e.g., GCC or Clang)

### Installation Steps

1. Clone the repository:
   ```bash
   git clone https://github.com/ShaderHex/Nitworking.git
   ```

2. Navigate into the project folder:
   ```bash
   cd Nitworking
   ```
      You can either place your code in the `src` directory or simply copy the `Nitworking.h` header file and paste it into the directory where your source code is located.
---

## **Basic Usage**

Here is an example of how to use **[Your Framework Name]** in your C++ project.

### Example Code:
```cpp
#include "nitworking.h"
#include <iostream>

int main() {
#ifdef _WIN32
    initialize_winsock();
#endif
    int server_fd = create_server_socket();
    unsigned int port = 2000;

    bind_socket(server_fd, port);
    
    listen_for_connections(server_fd);
    std::cout<<"Listening on port "<< port <<std::endl;
    
    int client_fd = accept_connection(server_fd);
    client_socket(server_fd, client_fd);

    while (true) {
        html_buffer(client_fd, "Hello");
    }

    close_socket(client_fd);
    close_socket(server_fd);
}
```

---

## **Licenses and Legal**

This project is licensed under the [MIT License](LICENSE).

---

# **Documentation Navigation**

- [Home](Home)
- [Installation Guide](Installation-Guide)
- [API Reference](API-Reference)
- [Examples](Examples)
- [Contributing](Contributing)
- [License](License)
