# Socket prototype (Dec 2023)

This is just a basic socket server set to run a local network for multiple users, has been tested with the help of dummy objects.
More of a simple component that might be useful in more complex projects.

The server waits for three players, sends each client a pickled `Player` object, and then reads messages using a fixed-length header protocol. This became the networking layer of the terminal poker game one level up.

```bash
python server.py   # then, in other terminals:
python client.py
```

Like the main game, the server IP is hard-coded to `192.168.1.4` (port `5050`) in both files.
