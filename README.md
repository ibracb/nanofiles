# NanoFiles

> A peer-to-peer file-sharing application that combines a centralised Directory server (UDP) with direct file transfers between peers (TCP).

![Java](https://img.shields.io/badge/Java-8%2B-orange?logo=openjdk&logoColor=white)
![Universidad de Murcia](https://img.shields.io/badge/Universidad%20de%20Murcia-E03B23?style=flat&logo=graduation-cap&logoColor=white)

## About

NanoFiles is a **peer-to-peer** file-sharing application developed for the *Communications Networks* (Redes de Comunicaciones) module. The system combines a centralised **Directory server**, which indexes the files each peer offers over **UDP**, with **direct file transfers between peers** over **TCP**.

## Project structure

```
nanofiles/
├── docs/              Additional documentation
├── nf-shared/         Shared folder of the first peer (test data)
├── nf-shared2/        Shared folder of the second peer (test data)
├── src/es/um/redes/nanoFiles/
│   ├── application/   Entry points: NanoFiles.java (client) and Directory.java (server)
│   ├── logic/         Controllers: communication logic with the Directory and between peers
│   ├── shell/         Interactive command interpreter (NFShell, NFCommands)
│   ├── tcp/           Peer-to-peer protocol (client, server and message format)
│   ├── udp/           NanoFiles ↔ Directory protocol (client, server and message format)
│   └── util/          Utilities: shared-file database, hash computation, metadata
├── .gitignore         File exclusion rules
└── README.md          Main project documentation
```

## Requirements

- Java 8 or higher (JRE/JDK).

## Compilation

Compile directly with `javac` from the terminal:

```bash
mkdir -p bin
javac -d bin $(find src -name "*.java")
```

## Usage

### 1. Start the Directory

```bash
java -cp bin es.um.redes.nanoFiles.application.Directory
```

You can optionally simulate UDP datagram loss/corruption to test the robustness of the protocol using the `-loss` option:

```bash
java -cp bin es.um.redes.nanoFiles.application.Directory -loss 0.1   # 10% probability of corruption
```

**`-loss <probability>`** takes a value in the range **[0.0, 1.0]**, representing the probability that a received UDP datagram is discarded to simulate an unreliable link. Defaults to `0.0` (no loss). Note that the value is not validated at run time: a value greater than `1.0` discards every datagram, while a negative value never discards any.

### 2. Start one or more NanoFiles peers

Each client can optionally specify its shared folder (the default is [`nf-shared`](nf-shared)):

```bash
java -cp bin es.um.redes.nanoFiles.application.NanoFiles [<shared_folder>]
```

Both [`nf-shared`](nf-shared) and [`nf-shared2`](nf-shared2) are provided as example shared folders.

This opens an interactive shell with the following commands:

| Command | Description |
|---|---|
| `ping` | Checks that the Directory is reachable and compatible |
| `filelist` | Shows the list of files indexed on the Directory |
| `myfiles` | Shows the files in your local shared folder |
| `serve` | Starts your TCP file server and publishes your files on the Directory |
| `download <filename_substring> <local_filename>` | Downloads the file matching the first parameter and saves it with the name of the second parameter |
| `upload <filename_substring> <remote_server>` | Uploads the file matching the first parameter to the server indicated in the second parameter |
| `help` | Shows command help |
| `quit` | Exits the application |

### Typical flow example

1. Start `java -cp bin es.um.redes.nanoFiles.application.Directory` on a machine (or `localhost` for testing).
2. On each peer, run `java -cp bin es.um.redes.nanoFiles.application.NanoFiles` and use `serve` to publish the files in its shared folder.
3. From another peer, use `filelist` to see what is available and `download <file>` to fetch it directly from the peer that serves it.

## Documentation

- [Architecture](docs/architecture.md) — the roles of the system, the interaction diagrams and the project layout.
- [Communication protocol](docs/protocol.md) — the UDP (NanoFiles ↔ Directory) and TCP (peer-to-peer) protocols, and the ephemeral port on `serve`.

## Academic context

- **Subject:** Communications Networks
- **Degree:** BSc in Computer Engineering
- **University:** University of Murcia
- **Year:** 2024–2025

## Authors

- **Arturo Trinidad Hoyos** - [arthoyos](https://github.com/arthoyos)
- **Ibrahim Cherif Barry** - [ibracb](https://github.com/ibracb)