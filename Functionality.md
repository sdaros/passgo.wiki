# Functionality

I will outline a quick list of required functionality here. All classes and important methods are either capitalised or italicised.

- A User _generates_ a Secret (ex. a password) by invoking gopass with the --generate option
- This Secret is _sealed_ (encrypted-then-authenticated) by a Sealer (an Interface) and is stored in an Envelope.
- An Envelope is associated with one or many Stamp(s) and this association is stored in a PostalBox (database, or a simple array) on a Server.
- A Stamper (an Interface) is used to generate a Stamp from a tag by _postmarking_ (scrypt hashing) the tag. 
- A tag is provided by the User as a way of labeling a _sealed_ secret in an Envelope. For instance, if we wanted to store a secret for the website `facebook.com`, we would generate a password, create the secret, seal the secret and then associate the tag `facebook` with the envelope that contains the _sealed_ secret. 

# Classes

![Class Diagram](https://cip.li/res/passgo_classes.png)

## Envelope

An Envelope contains a _sealed_ (encrypted-then-authenticated) Secret and associated Stamp(s).

## Secret

A Secret will usually be a password that we will want to store as a _sealed_ Envelope.

## Stamp

A Stamp is what we called a hashed (with scrypt) tag that is associated with an Envelope and is used to label the Secret in the Envelope. 

