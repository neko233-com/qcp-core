# qcp-core

Core protocol implementation of QCP in C/C++.

## Building

```bash
mkdir build && cd build
cmake ..
make
```

## Usage

```c
#include <qcp/qcp.h>

// Create QCP session
qcp_session_t *session = qcp_create(QCP_MODE_CLIENT);

// Connect to server
qcp_connect(session, "127.0.0.1", 9000);

// Send data
qcp_send(session, data, len);

// Receive data
qcp_recv(session, buffer, sizeof(buffer));

// Destroy session
qcp_destroy(session);
```

## API Reference

See `include/qcp/` headers for complete API documentation.

## License

MIT License
