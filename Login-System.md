While CryptoNet's encrypted messaging prevents malicious users from intercepting
messages sent between clients and servers, it provides no way to verify who the client sending
the messages actually is. To overcome this, CryptoNet provides a login system that allows
clients to log into the server using a username and password, so that servers can choose to only
service authorized users. Passwords are hashed before they are sent over the network, and hashed
again before they are stored to disk, preventing attackers from finding out the passwords even if
they have access to the user table. This makes CryptoNet's login system much more secure than
the plain text comparisons often used by other ComputerCraft programs.

As well as a username and password, each user on a CryptoNet server also has a permission level
associated with them. Users have a permission level of `1` by default, although this can
be set to higher values to indicate higher access levels, such as administrator accounts.
Different permission levels have no special meaning in CryptoNet, but you can make use of them
when writing your own servers. Sockets that are not logged in as any user have a permission level
of `0`.

If a socket logs in again when it is already logged in as another user, the username will change
but the permission level will be set to the maximum or the new and old levels. This can be used
to log into normal user accounts with a higher access level, which can be useful if you want
all users to have elevated privileges from a certain computer or perform administrative actions
on a normal user account.

CryptoNet invokes events when a user attempts to log in, successfully or otherwise, and when they
log out. For details of these events see [[Messages and Events]].

The `server` parameter in all the functions below can be left blank if exactly one server is
running on this machine, as CryptoNet will default to using it. Note that `login()`
and `logout()` are the only functions below that can be run remotely; all the other functions
must be executed on the machine the server is running on.

#### addUser(username, password, permissionLevel, server)
Add a user with the specified username and password to this server.
The permission level can be omitted and defaults to `1`.

#### deleteUser(username, server)
Delete a user from the user table.

#### userExists(username, server)
Check if the given username exists on the server.

#### login(socket, username, password)
Log into the server connected to this socket, remote or local,
with the specified username and password.
The password will be hashed before sending for extra security.
If executed on a server socket, the event details of the attempt are returned.

If successful, the user's details are stored in
`socket.username` and `socket.permissionLevel`.

#### logout(socket)
Log out of the user account currently logged in on the socket.
If executed on a server socket, the event details are returned.
The username is removed from the socket and the permission level reverts to `0`.

#### checkPassword(username, password, server)
Check if the given password matches the one in the user table. Returns a boolean.

---

## Accessing User Details
Use the following functions to read and modify user details in the server's user table.

#### getPasswordHash(username, server)
Get the hashed password stored in the table.
It is not possible to retrieve the original password.

#### getPermissionLevel(username, server)
Get a user's stored permission level.

#### setPassword(username, password, server)
Change a user's password, which will be hashed before storage.

#### setPermissionLevel(username, permissionLevel, server)
Change a user's stored permission level.

---

## Password Hashing
At some point you may find yourself wanting to send passwords over CryptoNet for purposes
other than simply logging in. While it is possible to just send the raw password in an encrypted
CryptoNet message, it is more secure to hash it before sending so that even if an attacker
somehow reads the message they will not know the original password. You can hash a password
in the same way that `login()` does internally using `hashPassword()`.

Since the password received by the server will be hashed, any functions above that take
passwords will not work on the hashed versions. Instead you must use the hashed versions
of the functions, listed below.

#### hashPassword(username, password, serverName)
Hash a password so that it can be securely sent over the network. The names of the user
and server being logged into must be provided for the hashing algorithm to work.

#### addUserHashed(username, passHash, permissionLevel, server)
#### loginHashed(socket, username, passHash)
#### checkPasswordHashed(username, passHash, server)
#### setPasswordHashed(username, passHash, server)

