CryptoNet generates an event whenever a message is received, a connection is opened or closed,
or a user logs in or out (or tries to).  The preferred way to listen for these events is with
CryptoNet's built in event loop.

### All CryptoNet Events
Each CryptoNet event includes the socket and server objects that caused it.
On the client side the server will always be `nil`.

#### connection_opened
`"connection_opened", socket, server`

Invoked on a server when a client successfully opens a connection.

#### connection_closed
`"connection_closed", socket, server`

Invoked on a client or server when a socket is closed by the other end.

#### encrypted_message
`"encrypted_message", message, socket, server`

Invoked when a message sent by the `send()` function is received.

#### plain_message
`"plain_message", message, socket, server`

Invoked when a message sent by the `sendUnencrypted()` function is received.

#### login
`"login", username, socket, server`

Invoked on both client and server when a user logs in successfully.
The username and permission level of the logged in user are also stored in the socket.

#### login_failed
`"login_failed", username, socket, server`

Invoked on both client and server when a user makes a failed login attempt.

#### logout
`"logout", username, socket, server`

Invoked when a user logs out.

---

## The Event Loop
CryptoNet includes a powerful event loop system in which a user-provided event handler
function is called every time an event occurs, even non-CryptoNet ones.
Every event is handled in its own thread, meaning blocking calls such as `os.sleep()`
and `os.pullEvent()` can safely be used without stopping the program from handling other events.
The event loop also performs CryptoNet's internal message processing in the background.

#### startEventLoop(onStart, onEvent)

Run a background loop that listens for events of any kind, and calls
the given event handler (which should take one argument) on them.
Errors raised during event handling are printed without terminating the whole program,
so errors processing one event won't bring down the entire system.

Any `modem_message` events are also sent to CryptoNet for handling,
allowing all sockets and servers on this machine to listen for messages
in the background. Both the `modem_message` event itself and any CryptoNet events invoked
by it are sent to the event handler, on separate iterations of the event loop.

The `onStart` function is called once after the loop starts,
after the threading system has been started.
`onStart` and `onEvent` are both optional.
`os.startThread()` can be called from within `onStart` and `onEvent`
(and any functions called by them) to start new threads without blocking
the current one.

---

## Alternative Method: Listening Loop
While the event loop is the recommend way to listen for messages in CryptoNet,
it is also possible to listen for messages with a more conventional `while` loop setup.
The `listen()` function can be used to wait until a CryptoNet event occurs,
and then return the event details. When using a listening loop CryptoNet can only process
messages (including connection and login requests) while `listen()` is running, meaning
blocking calls in the loop will prevent CryptoNet opening connections or handling other
messages.

#### listen()

Listens for and handles CryptoNet messages for all sockets and servers
on this machine. Returns when a message is received that invokes a
user-facing CryptoNet event, with the details of said event.
Should ideally be executed inside a while loop alongside event handling logic.

It is recommended that users use `startEventLoop()` over a `listen()` loop,
as it creates a new thread for each event received, allowing for calls to `sleep()`
and `pullEvent()` in event handling code without freezing the rest of the server.