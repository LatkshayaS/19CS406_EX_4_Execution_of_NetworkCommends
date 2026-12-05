# 19CS406_Ex_4.Execution_of_NetworkCommands
## AIM :Use of Network commands in Real Time environment
## Software : Command Prompt And Network Protocol Analyzer
## Procedure: To do this EXPERIMENT- follows these steps:
<BR>
In this EXPERIMENT- students have to understand basic networking commands e.g cpdump, netstat, ifconfig, nslookup ,traceroute and also Capture ping and traceroute PDUs using a network protocol analyzer 
<BR>
All commands related to Network configuration which includes how to switch to privilege mode
<BR>
and normal mode and how to configure router interface and how to save this configuration to
<BR>
flash memory or permanent memory.
<BR>
This commands includes
<BR>
• Configuring the Router commands
<BR>
• General Commands to configure network
<BR>
• Privileged Mode commands of a router 
<BR>
• Router Processes & Statistics
<BR>
• IP Commands
<BR>
• Other IP Commands e.g. show ip route etc.
<BR>
##Program:
server:
```
import socket

server = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
server.setsockopt(socket.SOL_SOCKET, socket.SO_REUSEADDR, 1)
server.bind(("localhost", 8081))
server.listen(1)

print("Server running on http://localhost:8081...")

while True:
    c, addr = server.accept()
    try:
        request = c.recv(1024).decode()
        if not request:
            c.close()
            continue

        print("\n--- Request Received ---")
        print(request)

        if "GET" in request:
            try:
                with open("index.html", "r") as f:
                    data = f.read()
                response = (
                    "HTTP/1.1 200 OK\r\nContent-Type: text/html\r\n\r\n"
                    + data
                )
            except FileNotFoundError:
                response = (
                    "HTTP/1.1 404 Not Found\r\n\r\n<h1>404 File Not"
                    " Found</h1>"
                )
            c.send(response.encode())

        elif "POST" in request:
            parts = request.split("\n\n", 1)
            data = parts[1] if len(parts) > 1 else ""
            with open("upload.txt", "w") as f:
                f.write(data)
            response = "HTTP/1.1 200 OK\r\n\r\nFile Uploaded"
            c.send(response.encode())

    finally:
        c.close()

```
clent:
```
import socket


def send_get():
    s = socket.socket()
    s.connect(("localhost", 8081))
    s.send("GET / HTTP/1.1\r\nHost: localhost\r\n\r\n".encode())
    print("--- GET Response ---")
    print(s.recv(1024).decode())
    s.close()


def send_post(data_to_send):
    s = socket.socket()
    s.connect(("localhost", 8081))
    request = f"POST / HTTP/1.1\r\nHost: localhost\r\n\r\n{data_to_send}"
    s.send(request.encode())
    print("--- POST Response ---")
    print(s.recv(1024).decode())
    s.close()


if __name__ == "__main__":
    send_get()
    send_post("Hello, this text is uploaded from client!")
```
## Output
![output](output.png)

## Result
Thus Execution of Network commands Performed 
