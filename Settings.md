## Logging
By default CryptoNet prints messages to the terminal about everything that happens on the server.
This behaviour can be disabled with the following functions.

#### getLoggingEnabled()
Returns a boolean.

#### setLoggingEnabled(enabled)
Takes a boolean.

---

## Message Repeating
Rednet can use the built-in [`repeat`](https://computercraft.info/wiki/Repeat) program to re-send messages across
a network, vastly increasing the range over which messages can be sent by transmitting them via several machines.
By default CryptoNet messages are also repeated on Rednet's repeater channel, however for security reasons
you may want to disable this behaviour to avoid sending messages over a known channel.
You can do so with these functions.

#### getRepeatMessages()
Check whether CryptoNet will repeat messages from this machine.
#### setRepeatMessages(repMsgs)
Set the boolean flag to repeat messages.

---

## Working Directory
By default CryptoNet resolves all file paths relative to the root directory, however
it is possible to tell CryptoNet to look for files in a certain working directory.

#### getWorkingDirectory()
Returns a string.

#### setWorkingDirectory(dir)
Takes a string.
