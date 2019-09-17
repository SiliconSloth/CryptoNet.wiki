## Creating Servers
CryptoNet servers are created and hosted with the `host()` function.
The server objects returned can be used as arguments to other functions.

#### host(serverName, discoverable, hideCertificate, modemSide, certificate, privateKey, userTablePath)

Create and host a CryptoNet server, which other machines can remotely connect
to. This function will load the certificate and private key of the server
from the specified files, or generate new ones if no existing files are found.
Note that `serverName` is the only required parameter; all the others have
sensible defaults.

**Parameters:**
- `serverName` (string, required): <br/>
 	The name of the server, which clients will use to connect to it.
 	Also determines the channel that the server communciates on.

- `discoverable` (boolean, default: `true`): <br/>
	Whether this server responds to `discover()` requests.
	Disabling this is more secure as it means clients can't connect unless
	they already know the name of the server.

- `hideCertificate` (boolean, default: `false`): <br/>
 	If `true` the server will not distribute its certificate to clients,
    either in `discover()` or `connect()` requests, meaning clients can only
    connect if they have already been given the certificate manually.
    Useful if you only want certain manually authorised clients to be able to connect.

- `modemSide` (`string`, default: a side that has a modem): <br/>
 	The modem the server should use.

- `certificate` (table or string, default: `"<serverName>.crt"`): <br/>
 	The certificate of the server. This can either be the certificate table itself,
	or the name of a file that contains it. If the certicate and key files do not
    exist, new ones will be generated and saved to the specified files.

- `privateKey` (table or string, default: `"<serverName>_private.key"`): <br/>
	The private key of the server. This can either be the key table itself,
    or the name of a file that contains it. If the certicate and key files do not
    exist, new ones will be generated and saved to the specified files.

- `userTablePath` (string, default: `"<serverName>_users.tbl"`): <br/>
     Path at which to store the user login details table,
     if and when users are added to the server.

**Returns:** The server table, containing the following information:
-  `name`: The server name
-  `certificate`: The server's certificate
-  `privateKey`: The server's private key
-  `modemSide`: The modem used by the server
-  `channel`: The channel number the server communicates on
-  `hideCertificate`: Whether the server distributes its certificate to clients
-  `discoverable`: Whether the server responds to discover() requests
-  `userTable`: The table of user login details for the server,
  		loaded from file or empty by default
-  `userTablePath`: The name of the user table file
-  `sockets`: The table of the server's sockets, used to communicate with clients.
			Starts empty and is populated as clients connect.

---

## Connecting to Servers

Once a server has been started, clients can connect to it using the `connect()` function.
The socket objects returned can be used as arguments to other functions
to communicate with the server.

#### connect(serverName, timeout, certTimeout, certificate, modemSide, certAuthKey, allowUnsigned)

Open an encrypted connection to a CryptoNet server, returning a socket object
that can be used to send and receive messages from the server.

**Parameters:**
- `serverName` (string, default: inferred from certificate): <br/>
     The name of the server to connect to.

- `timeout` (number, default: `5`): <br/>
     The number of seconds to wait for a response to the connection request.
     Will terminate early if a response is received.

- `certTimeout` (number, default: `1`): <br/>
     The number of seconds to wait for certificate responses,
     if no certificate was provided.

- `certificate` (table or string, default: `"<serverName>.crt"`): <br/>
     The certificate of the server. Can either be the certificate of
     the server itself, or the name of a file that contains it.
     If no valid certificate is found a certificate request
     will be sent to the server.

- `modemSide` (string, default: a side with a modem): <br/>
     The modem to use to send and receive messages.

- `certAuthKey` (table or string, default: `"certAuth.key"`): <br/>
     The certificate authority public key used to verify signatures,
     or the path of the file to load it from. If no valid key is found
     the connection will still go ahead, but signatures will not be checked.

- `allowUnsigned` (boolean, default: `false`): <br/>
     Whether to accept certificates with no valid signature.
     If no valid cert auth key is provided this is ignored, as the certificates
     cannot be checked without a key.
     This only applies to certificates obtained from certificate requests;
     caller-provided certificates are never checked.

**Returns:** A socket object that can be used to communicate with the server,
with the following attributes:
-  `sender`: The encrypted session key of this socket, which acts as the client's
  		temporary identity to the server
-  `target`: The name of the server
-  `key`: The session key for this socket's session
-  `modemSide`: The modem used by the socket
-  `channel`: The channel the server (and this socket) use to communicate
-  `permissionLevel`: The permission level of the user logged into the socket,
 		initialized to `0`.
-  `receivedMessages`: The encrypted messages received by this socket,
  		used to prevent replay attacks using duplicate messages.
  		Every time a message is encrypted the encrypted version will be different
  		due to randomness in the algorithm, so if the socket gets the exact same message
   	    twice it is probably a malicious duplicate.
 
 ---
 
 ## Looking for Servers
 
 You can list all visible servers on the network using the `discover()` function.
 
 #### discover(timeout, certAuthKey, allowUnsigned, modemSide)
 
Request the certificates of all online CryptoNet servers on the network.
Some servers may have been set to not respond to discovery requests,
and some will only contain the server name in the certificate, excluding
the public key required to connect to the server.

This function can optionally use a certificate authority public key
to verify the signatures of certificates, only returning certificates
with valid signatures. By default `discover()` looks for the public key
in `"certAuth.key"`.

**Parameters:**
- `timeout` (number, default: `1`):
     The time in seconds to spend listening for responses.

- `certAuthKey` (table or string, default: `"certAuth.key"`):
     The certificate authority public key used to verify signatures,
     or the path of the file to load it from. If no valid key is found
     the discovery will still go ahead, but signatures will not be checked.

- `allowUnsigned` (boolean, default: `false`):
     Whether to include certificates with no valid signature in the results.
     If no valid cert auth key is provided this is ignored, as the certificates
     cannot be checked without a key.

- `modemSide` (string, default: a side with a modem):
     The modem to use to send and receive messages.

**Returns:** A table of the certificates received, all of which will include
the name of server and possibly also the public key and signature.

---

You can use `requestCertificate()` to request the certificate of a specific server.

#### requestCertificate(serverName, timeout, certAuthKey, allowUnsigned, modemSide)

Request the certificate of a server with the given name.
Note that some servers may not respond to these requests,
expecting trusted clients to have been given the certificate manually.
All the certificates returned will contain the public key of their server.

If multiple certificates are received with the same server name,
there is no way to tell which one is the real server (the others are probably
malicious fakes), so none of them are returned. To avoid this situation,
this function can optionally use a certificate authority public key to
verify the signatures of received certificates, ignoring any with invalid
signatures. By default `requestCertificate()` looks in `"certAuth.key"`
for the key.

If multiple signed certificates are received, this implies that
the certificate authority has authorized an impersonator, so none of them
are returned as we don't know which is the real one.

**Parameters:**
- `serverName` (string, required):
     The name of the server to request the certificate of.

- `timeout` (number, default: `1`):
     The length of time in seconds to wait for responses.
     The function will always wait the full time, to allow for duplicates.

- `certAuthKey` (table or string, default: `"certAuth.key"`):
     The certificate authority public key used to verify signatures,
     or the path of the file to load it from. If no valid key is found
     the request will still go ahead, but signatures will not be checked.

- `allowUnsigned` (boolean, default: `false`):
     Whether to accept certificates with no valid signature.
     If no valid cert auth key is provided this is ignored, as the certificates
     cannot be checked without a key.

- `modemSide` (string, default: a side with a modem):
     The modem to use to send and receive messages.

**Returns:** The certificate of the server if exactly one is received, or nil
if zero or more than one acceptable certificates are found.
Also returns a table of all acceptable certificates received.

---

## Sending Messages
The `send()` function sends an encrypted message from a client to a server or vice versa over a socket.
The `sendUnencrypted()` function can send unencrypted messages, but it is recommended that you use the
encrypted version for security reasons.

#### send(socket, message)
Send an encrypted message over the given socket. The message can be pretty much
any Lua data type (except `function` and `userdata`).

#### sendUnencrypted(socket, message)
Send an unencrypted message over CryptoNet. Useful for streams of high speed,
non-sensitive data. Unencrypted messages have no security features applied,
so can be easily exploited by attackers. Only use for non-critical messages.

---

## Closing Servers and Sockets
After you've finished with a socket or server, you can close it to make it stop listening for messages.

#### close(socket)
Close a socket or server, such that it will not listen for messages anymore.
Closing a server closes all its sockets.

#### closeAll()
Close all sockets and servers on this machine.

---

## List all Clients and Servers

The following functions return lists of all the servers and client sockets on this machine respectively:

#### getAllServers()
#### getAllClientSockets()

---

## Channels
Each CryptoNet server communicates on its own channel, derived from the server name.
This makes it hard for attackers to intercept even unencrypted messages without knowing the server name.

#### getChannel(serverName)
Decides which channel a server should communicate on, based on its name.
This function will always return the same channel for a given server name,
allowing clients to find out the channel of a server without any prior
communications with it.

#### channelInUse(channel, modemSide)
Check if any servers or sockets on this machine are using the specified channel
on the specified modem.