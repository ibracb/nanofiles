# Architecture

NanoFiles is a **peer-to-peer** file-sharing application with a centralised **Directory** server. The two roles of the system are described below, along with how the peers and the directory interact.

## Roles

- **Directory** ([`es.um.redes.nanoFiles.application.Directory`](../src/es/um/redes/nanoFiles/application/Directory.java)): the central server that listens for **UDP** traffic. Peers register with it (`serve`), ask which files are available on the network (`filelist`) and receive the list of peers that can serve a given file.
- **NanoFiles** ([`es.um.redes.nanoFiles.application.NanoFiles`](../src/es/um/redes/nanoFiles/application/NanoFiles.java)): the client that every user runs. It talks to the Directory over UDP and, at the same time, runs its own **TCP server** so other peers can download files from it directly (a "directory server + pure P2P exchange" design, similar to eDonkey/BitTorrent with a tracker).

## Interaction diagram

```mermaid
graph TB
    subgraph "Peer A"
        A_NF[NanoFiles]
        A_TCP[TCP server<br/>ephemeral port]
        A_DB[(Shared files)]
        A_NF --- A_TCP
        A_TCP --- A_DB
    end

    subgraph "Peer B"
        B_NF[NanoFiles]
        B_TCP[TCP server<br/>ephemeral port]
        B_DB[(Shared files)]
        B_NF --- B_TCP
        B_TCP --- B_DB
    end

    D[Directory<br/>file index]

    A_NF <-->|UDP: serve / filelist| D
    B_NF <-->|UDP: serve / filelist| D
    A_TCP <-->|TCP: download / upload| B_TCP
```

Typical flow:

```mermaid
sequenceDiagram
    participant A as Peer A
    participant D as Directory (UDP)
    participant B as Peer B

    A->>D: serve (publishes its files)
    B->>D: filelist (queries for available files)
    D-->>B: file list + the peers that serve them
    B->>A: download (direct TCP connection)
    A-->>B: file transfer (TCP)
```