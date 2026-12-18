# Experiment 4 — TCP-Based Client–Server File Transfer

## Aim
To develop a TCP-based client–server application to transfer text or files reliably
between two systems, simulating file sharing within an organization.

## Learning Outcomes
- Understand connection-oriented communication using TCP.
- Create TCP client and server sockets using Python.
- Use `bind()`, `listen()`, `accept()`, `connect()`, `sendall()` and `recv()`.
- Transfer a file from a client to a server and verify the received file.

## Files
| File | Description |
|---|---|
| `tcp_server.py` | Receives the file and saves it into `received_files/`. |
| `tcp_client.py` | Sends the filename, size and file contents to the server. |
| `sample.txt` | Small sample file for testing. |
| `received_files/` | Destination folder created automatically by the server. |
| `screenshots/` | Server and client output screenshot used in the record sheet. |

## Wire format
| Field | Size | Encoding |
|---|---|---|
| Filename length | 2 bytes | `struct.pack("!H", ...)` |
| Filename | N bytes | UTF-8 |
| File size | 8 bytes | `struct.pack("!Q", ...)` |
| File data | remaining bytes | raw bytes |

Network byte order (`!`) is used so the format is portable.

## How to run (single computer)
```bat
cd Exp04_TCP_File_Transfer
python tcp_server.py
```
In a second Command Prompt:
```bat
python tcp_client.py
```
When prompted, enter the full path of a file, for example:
```
C:\Users\Student\Desktop\sample.txt
```
Check the server window for the received filename and size, then open
`received_files/` to verify the transferred file.

## How to run (two computers)
- Leave `SERVER_HOST = "127.0.0.1"` in `tcp_client.py` for single-PC testing.
- For two PCs, set `SERVER_HOST` in the client to the server's IPv4 address.
- The server binds to `0.0.0.0`, so it accepts connections on any interface.
- Allow TCP port 5001 through the firewall.

## Sample output
```
TCP File Server listening on port 5001...
Connected by: ('127.0.0.1', 54321)
Received sample.txt (1250 bytes)
```
```
Enter the full path of the file to send: sample.txt
Connected to TCP server.
Server: File received successfully
File transfer completed.
```

## Reliability features
- `receive_exact()` reads the header completely instead of assuming one `recv()` returns all bytes.
- `sendall()` transmits every byte.
- `os.path.basename()` prevents path traversal in received filenames.
- `SO_REUSEADDR` allows quick restarts of the server.
