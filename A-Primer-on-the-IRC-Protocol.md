# Introduction

For those that are new to the **Internet Relay Chat (IRC)** Protocol, learning the commands can be a daunting task. A glance through the public [RFC 1459](https://tools.ietf.org/html/rfc1459) documentation reveals a `~65` page maze of cryptic  and strange jargon. Most IRC clients attempt to _simply_ this maze by defining their own command structures with shorter and easier to remember aliases.  Shorter commands means fewer keystrokes, which (most assume) translates to more productivity. The question ultimately becomes, why would anyone take the time learn these IRC Protocol commands?

The answer to this lies in the _power_ of each IRC Protocol command and the _flexibility_ that that is gained. By using the IRC Protocol commands, one is able to interact in a consistent manner across all IRC services and clients. This means, no matter what half-decent client you are connecting with, you should be able to send a messages and interact with the core IRC server without the need to learn custom commands.

# Basics

The following section will attempt to guide new users on the establishing a connection with an IRC server, joining additional channels and sending a few messages.  For the sake of simplicity, we will assume that `kirc` is the intended IRC client.

## Establishing a Connection

In order to establish a connection with an IRC server, we need to know a few basic details about the target IRC service.

*   __Host Address__: This is typically the _IP Address_ or _URL_ provided by the service provider. One of the most popular free and public services include the [Freenode](https://freenode.net/) and is the default server of `kirc`.  It’s important to note that all messages sent or received on a Freenode Server are in public domain and accessible to anyone (e.g. https://freenode.logbot.info/).
*   __Port Number__: The physical port address to which the server uses to connect. By default, most IRC servers use `6697`.
*   __Required Authentication Method__: Some services may require you to register for access credentials before making your initial connection.    In most cases, this can than be passed to the client as command arguments (e.g `-u` or `-k`). 
*   __Nickname__: In most cases, a nickname is required and must be passed to the IRC server before the access to credentials. Typically, it does not matter which nickname the user chooses as this can be changed later once a connection has been established.

Once the above information has been obtained, open a new command line terminal window or shell and enter the following:

```

```

## Sending Your First Message(s)

(wip)

## Joining Additional Channels

(wip)