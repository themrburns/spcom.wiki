# Download and installation
First, you must choose your release. I personally recommend for most applications choosing `spcom-min.lua` as it has a smaller size. To get it in minecraft run the following command in the computer terminal:
`wget https://raw.githubusercontent.com/themrburns/spcom/main/spcom-min.lua`.
You also need ecc.lua by PG23186706924 which can be downloaded by typing: `pastebin get ZGJGBJdg ecc.lua`.

# Using the library in your own code
Add the following line in the beginning of your lua file:
`local spcom = require("spcom-min")`

**NB:** require() should point to the filepath of the spcom file

# Functions
The spcom library reveals the following functions:
* init(save, passphrase)
* exchange(secret, public)
* createPacket(content, shared, secret)
* verifyPacket(packet, shared, public)

## spcom.init()
This function should be run before all other `spcom` functions. It generates a secret and public keypair and returns them as `{public="publicKey", secret="secretKey"}` and also creates a garbage file (will be necessary for packet validation).
It accepts two optional paramaters:
* save: boolean, whether to save the public and secret keys in separate files (default: false)
* passphrase: string, whether to generate the public and secret keypair from a passphrase seed (default: false)

Example usage:
```lua
keyPair = spcom.init(true, "mysupersecretpassphrase")
sk = keypair.secret
pk = keyPair.public
```

## spcom.exchange(secret, public)
This function creates a shared key between your secret key and the other computer's public key. Both paramaters are mandatory. Returns the key as a string

## spcom.createPacket(content, sharedKey, secretKey)
This function creates a packet for you to send via rednet or modem api (which you should handle yourself). It requires the following paramaters:
* content (string): the data you wish to send
* sharedKey (string): the two computers' shared key
* secretKey (string): your computer's secret key

It returns an object that looks like this:
```lua
packet = {
  subpacket = {msg="encrypted message", uuid="idempotency token", time="time of sending"}
  sig = "signature"
}
```
Example usage:
```lua
keypair = spcom.init()
sk = keypair.secret
pk = keypair.public
pk1 = "random stuff here" -- the other computer's public key

local shk = spcom.exchange(sk, pk1)
local packet = spcom.createPacket("hello", shk, sk) -- create a packet containing "hello"
```
## spcom.verifyPacket(packet, sharedKey, publicKey)
This function takes a packet and checks whether it is "valid". A packet is considered valid when:
* its signature matches its subpacket
* the time elapsed between sending and receiving is not more than 1 second (this can be adjusted depending on server lag)
* the idempotency token is unique (checks against the spcom-garbage.txt file)

The function returns either the packet's original message as a string, or `false` if it fails a check.

Example usage:
```lua
keypair = spcom.init()
sk = keypair.secret
pk = keypair.public
pk1 = "random stuff here" -- the other computer's public key

local shk = spcom.exchange(sk, pk1)
local packet = spcom.createPacket("hello", shk, sk) -- create a packet containing "hello"
local content = spcom.verifyPacket(packet, shk, pk) -- content == "hello"
```

**NB:** The publicKey parameter is the public key of the computer which created the packet.