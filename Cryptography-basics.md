# the basics

Before getting into the implementation itself I will explain a few terms which I will be using in this documentation:
* private and public keys (keypair)
* shared key
* packet
* signature
* idempotency and timestamping

## Private and Public Keys

Public key cryptography is a method of encrypting or signing data with two different keys and making one of the keys, the public key, available for anyone to use. The other key is known as the private key. Data encrypted with the public key can only be decrypted with the private key. (from [cloudflare](https://www.cloudflare.com/learning/ssl/how-does-public-key-encryption-work/#:~:text=Public%20key%20cryptography%20is%20a,decrypted%20with%20the%20private%20key.))

It is imperative (including in this implementation) to **NEVER** give out your secret (private) key. Doing so, you will allow anyone to create messages, pretending to be you, which in the context of tanks would mean that they would be able to decrypt and read your messages, interfere with your communication and even take control of your tank. 

## Shared Key

It is a way of creating a *common* key between two keypairs with each side only knowing their own keys and the public key of the other side.

## Packets

This library makes use of cryptographic functions and bundles packets for the user, which are transmitted and received separately.

## Signature

In cybersecurity one of the oldest issues was someone intercepting your message and altering it. In modern cryptography, this is solved with a so-called "signature", which is basically a very long string which uses the sender's secret key and the original message. On arrival to the receiver, the sender's private key is used to validate the original message.

## Idempotency and time-stamping

These are both techniques that seek to prevent respectively replay and on-path (man in the middle) attacks. An idempotency token is a unique string, which is recorded by the receiver on arrival and is checked against a list of already-received tokens, to see if the message is *identical*. Time-stamping allows the receiver to discern how much time the packet has been "in transit" and can be used to detect various attacks if the time elapsed is too great. 