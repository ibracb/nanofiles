# Communication protocol

NanoFiles uses two protocols: one between the peers and the **Directory** over UDP, and another **peer-to-peer** protocol over TCP for direct file transfer.

## NanoFiles ↔ Directory protocol (UDP)

- Messages are **plain text** following a `field:value` scheme (e.g. `operation:ping\n\n`).
- Both the client and the server implement a **state machine** to parse and build the messages correctly.

## Peer-to-peer protocol (TCP)

- A dedicated **message format** and **state machine** handle the direct upload and download of files between peers.

## Ephemeral port on the `serve` command

- Each peer's file server does not rely on a fixed port (10000/TCP); it can use **any available port**, allocated at runtime.