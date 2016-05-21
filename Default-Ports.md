The following is a table describing the default ports needed between the various server components in a Bacta server.

| Port  | Protocol | Server         | Description                                                                       |
|-------|----------|----------------|-----------------------------------------------------------------------------------|
| 44453 |    UDP   | LoginServer    | Accepts login requests from the SwgClient.                                        |
| 44462 |    UDP   | GamePingServer | Services ping requests from the SwgClient to the GameServer.                      |
| 44463 |    UDP   | GameServer     | Handles game messages between the SwgClient and the GameServer.                   |
| 44490 |    TCP   | ChatServer     | Connection with GameServer that allows both to monitor each other's availability. |
| 44491 |    UDP   | ChatServer     | Listens for incoming chat requests, and issues responses.                         |