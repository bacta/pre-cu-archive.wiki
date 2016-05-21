The following is a table describing the default ports needed between the various server components in a Bacta server.

| Port  | Protocol | Server         | Description |
|-------|----------|----------------|-------------|
| 44450 |    TCP   | LoginServer    | TCP Client connection that connects to the GameServer TCP server to announce itself.|
| 44453 |    UDP   | LoginServer    | Listens for incoming login server requests, and issues responses.|
| 44460 |    TCP   | GameServer     | A TCP server that accepts incoming TCP connections from whitelisted sources.|
| 44462 |    UDP   | GamePingServer | Listens for incoming pings, and issues pongs for GameServer.|
| 44463 |    UDP   | GameServer     | Listens for incoming game server requests, and issues responses.|
| 44480 |    TCP   | CustomerServiceServer | TCP Client connection that connects to the GameServer TCP server to announce itself. |
| 44481 |    UDP   | CustomerServiceServer | Listens for incoming customer service server requests, and issues responses. |
| 44490 |    TCP   | ChatServer     | TCP Client connection that connects to the GameServer TCP server to announce itself.|
| 44491 |    UDP   | ChatServer     | Listens for incoming chat server requests, and issues responses.|
