## Project Overview
This project implements a client-server calculator using Java socket programming.
- Supports four arithmetic operations (ADD, SUB, MUL, DIV)
- Uses a custom ASCII protocol for communication
- Server handles multiple clients with ThreadPool
- Client reads server IP and port from server_info.dat

## How to Run
1. Run CalcServerEx.java first
2. Run CalcClientEx.java
3. Input expressions (like `CALC ADD 10 5`)
4. Type `bye` to disconnect
