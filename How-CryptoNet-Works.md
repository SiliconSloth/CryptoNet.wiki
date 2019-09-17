## Why not use Rednet?
Rednet works by sending messages to computers based on their unique IDs.
Since computers only receive messages sent to their ID, it's impossible for anyone to read
messages meant for another computer, right?

Unfortunately it isn't that simple. While Rednet itself does not provide a way to intercept the
messages of other computers, the Moden API can. In fact, you don't even need to use the Modem API.
Try running the following code:

`os.getComputerID = function() return 20 end`

This will trick Rednet into using a different ID to send and receive messages, making it very easy
for attackers to intercept Rednet messages. But now that I've shown you how to attack other people's
systems, how can you protect your own? That is where CryptoNet comes in.

## Encryption
#### Symmetrical Encryption
The idea behind CryptoNet is simple: encrypt the messages being sent between computers,
so that even if someone manages to intercept them they won't be able to work out what they mean.
CrytpoNet uses symmetrical encryption, in which the same session key is used to encrypt
and decrypt messages.  If two computers know the session key (which is basically a random string
of numbers) they can send each other messages that only they can read and create, preventing anyone
else from joining in on the communications.

Unfortunately this approach creates something of a chicken and egg problem: how do we make sure
both computers have the session key? We can't use symmetrical encryption, as that would require
us to already have a session key, which we don't, and we can't send it without encryption, because
then anyone could steal and use it. For this we need a new kind of encryption: asymmetrical encryption.

#### Asymmetrical Encryption
Unlike symmetrical encryption, asymmetrical encryption uses a different key for encrypting and
decrypting messages. The keys used for asymmetrical encryption are generated in pairs,
referred to as the public and private keys. A key can only decrypt messages encrypted with the
other key in the pair; a key cannot decrypt messages it encrypted itself.

When a CryptoNet server is created it generates its own key pair. The private key remains
hidden on the server, while the public key is freely distributed to any machine that requests it
in the server's certificate. To initiate an encrypted connection with the server, a client must
randomly generate a session key, then use the server's public key to encrypt it and send it to
the server. Only the server can decrypt this message, as only it knows the private key, meaning
it can receive the session key without any other machines being able to obtain it. Once this is
done, CryptoNet is ready to start sending encrypted messages as described above.

## Certificate Signing
So, when a client wants to connect to a server, it requests the certificate of the server
based on the server name it wants to connect to, then uses that to initiate a secure encrypted
connection to the server. There's one problem with this: how do we know that the server that sent
us its certificate was actually the server we wanted to connect to? There's nothing stopping
an attacker from setting up a server with the same name as the one we want to connect to, tricking
the client into sharing data with an attacker and not the actual server.

Luckily CryptoNet has a solution for this: certificate signing. The basic idea is that we get
a trusted player to sign the certificates of all trusted servers, so that we know we are
connecting to the real one. Setting up certificate signing is a little involved, so CryptoNet
does not use it by default, however if you want this extra level of security check out
[[Certificate Signing]].