<p>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/ciranda-dev/.github/main/profile/ciranda-horizontal-white.svg">
    <img alt="Ciranda" src="https://raw.githubusercontent.com/ciranda-dev/.github/main/profile/ciranda-horizontal-black.svg" height="48">
  </picture>
</p>

Ciranda builds peer-to-peer software in the open. People connect directly, their data stays on their own devices, and no server needs to read it.

[Website](https://ciranda.dev) · [Myna](https://myna.ciranda.dev) · [Kolo](https://kolo.ciranda.dev) · [Docs](https://docs.kolo.ciranda.dev) · [Capy](https://capy.ciranda.dev)

## What we build

| | |
|---|---|
| **[Myna](https://myna.ciranda.dev)** | Our first product: a desktop app that sends one video to YouTube, TikTok, LinkedIn, Instagram, Facebook Pages, Bluesky and X, schedules it and shows the stats, or lets an AI agent do it. Your keys, your computer, no server of ours. Built with Kolo. Open source under AGPL-3.0, in beta. [Code](https://github.com/ciranda-dev/myna) · [Download](https://myna.ciranda.dev/download/) · [Your own relay](https://github.com/ciranda-dev/myna-relay) |
| **[Kolo](https://kolo.ciranda.dev)** | A peer-to-peer stack in Go: identity, encrypted connections, peer discovery, signed data, encrypted groups, files and live audio and video. Small libraries, open source, one job each. |
| **[Capy](https://capy.ciranda.dev)** | Peer-to-peer meeting rooms for desktop, phone and Apple Watch (no iPhone needed nearby), with your own rooms and your company's in one app. Calls and huddles with shared notes, Q&A and a whiteboard, and live notes, translated captions, noise suppression and read aloud made on your own device. Open source under AGPL-3.0: [desktop](https://github.com/ciranda-dev/capy), [phone](https://github.com/ciranda-dev/capy-mobile), [watch](https://github.com/ciranda-dev/capy-watch), [worker](https://github.com/ciranda-dev/capy-worker) and [capy-kit](https://github.com/ciranda-dev/capy-kit), a company's own network pieces. [Capy Enterprise](https://capy.ciranda.dev/enterprise) adds an organization for your company, under a commercial license. [Download](https://capy.ciranda.dev/downloads) · [Releases](https://github.com/ciranda-dev/capy/releases) |
| **Kolo examples** | Five desktop apps built only with the Kolo libraries: [Chat](https://github.com/ciranda-dev/kolo-chat-wails3-example), [Board](https://github.com/ciranda-dev/kolo-board-wails3-example), [Meet](https://github.com/ciranda-dev/kolo-meet-wails3-example), [Share](https://github.com/ciranda-dev/kolo-share-wails3-example) and [Group](https://github.com/ciranda-dev/kolo-group-wails3-example). |

## The Kolo stack

Each library depends only on the layers above it. Take one, or stack several. The full list is in [awesome-kolo](https://github.com/ciranda-dev/awesome-kolo).

| Identity | Connections | Discovery | Data | Groups | Files | Audio and video | Bridges |
|---|---|---|---|---|---|---|---|
| [kolo-id](https://github.com/ciranda-dev/kolo-id) | [kolo-transport](https://github.com/ciranda-dev/kolo-transport) | [kolo-dht](https://github.com/ciranda-dev/kolo-dht) | [kolo-log](https://github.com/ciranda-dev/kolo-log) | [kolo-gossip](https://github.com/ciranda-dev/kolo-gossip) | [kolo-blobs](https://github.com/ciranda-dev/kolo-blobs) | [kolo-moq](https://github.com/ciranda-dev/kolo-moq) | [kolo-ipc](https://github.com/ciranda-dev/kolo-ipc) |
| [kolo-codec](https://github.com/ciranda-dev/kolo-codec) | [kolo-secure](https://github.com/ciranda-dev/kolo-secure) | [kolo-swarm](https://github.com/ciranda-dev/kolo-swarm) | [kolo-store](https://github.com/ciranda-dev/kolo-store) | [kolo-mls](https://github.com/ciranda-dev/kolo-mls) | [kolo-files](https://github.com/ciranda-dev/kolo-files) | [kolo-media](https://github.com/ciranda-dev/kolo-media) | [kolo-rpc](https://github.com/ciranda-dev/kolo-rpc) |
| | [kolo-http](https://github.com/ciranda-dev/kolo-http) | [kolo-relay](https://github.com/ciranda-dev/kolo-relay) | [kolo-kv](https://github.com/ciranda-dev/kolo-kv) | | | [kolo-audio](https://github.com/ciranda-dev/kolo-audio) | [kolo-ffi](https://github.com/ciranda-dev/kolo-ffi) |
| | | [kolo-node](https://github.com/ciranda-dev/kolo-node) | [kolo-sync](https://github.com/ciranda-dev/kolo-sync) | | | [kolo-video](https://github.com/ciranda-dev/kolo-video) | [@ciranda/kolo](https://www.npmjs.com/package/@ciranda/kolo) |
| | | [kolo-invite](https://github.com/ciranda-dev/kolo-invite) | [kolo-pin](https://github.com/ciranda-dev/kolo-pin) | | | | |
| | | | [kolo-braid](https://github.com/ciranda-dev/kolo-braid) | | | | |

Kolo is in beta: the libraries are at 0.1.1, except kolo-id, kolo-codec, kolo-log, kolo-store, kolo-gossip, kolo-mls, kolo-audio and kolo-video at 0.1.0, and the API can change before 1.0.0. kolo-gossip and kolo-mls are experimental. [kolo-http](https://github.com/ciranda-dev/kolo-http) (HTTP between peers, and a gateway for browsers) is public at 0.1.0. The bridges [kolo-ipc](https://github.com/ciranda-dev/kolo-ipc) (local connections to a Kolo program), [kolo-rpc](https://github.com/ciranda-dev/kolo-rpc) (a Kolo node driven from any language) and [kolo-ffi](https://github.com/ciranda-dev/kolo-ffi) (a C library, and the JavaScript package [`@ciranda/kolo`](https://www.npmjs.com/package/@ciranda/kolo) on top of it, on npm) are public at 0.1.0. Start with the [guides](https://docs.kolo.ciranda.dev): a [desktop chat](https://github.com/ciranda-dev/kolo-chat-wails3-starter), a [video call](https://github.com/ciranda-dev/kolo-meet-wails3-starter), a [shared document](https://github.com/ciranda-dev/kolo-braid-starter) or [file sharing](https://github.com/ciranda-dev/kolo-share-example).

## Building blocks for Bare and Pear

Open-source modules we use in Capy and share with everyone building on the Holepunch ecosystem.

| Module | What it does |
|---|---|
| [tombstone](https://github.com/ciranda-dev/tombstone) | Delete in a replicated, append-only log |
| [ballots](https://github.com/ciranda-dev/ballots) | Open, named ballots for apps on an append-only log |
| [hyperswarm-dht-relay](https://github.com/ciranda-dev/hyperswarm-dht-relay) | The Hyperswarm DHT over other transports, such as WebSocket |
| [dht-relay-http](https://github.com/ciranda-dev/dht-relay-http) | The Hyperswarm DHT over plain HTTP, for hosts that have nothing else |
| [backdrop](https://github.com/ciranda-dev/backdrop) · [backdrop-react-native](https://github.com/ciranda-dev/backdrop-react-native) | Background blur and replacement for camera streams, on the web, Electron and mobile |
| [bare-watchos](https://github.com/ciranda-dev/bare-watchos) | A peer-to-peer shared switch on watchOS, with Bare (upstream supports watchOS since Bare 1.37.1) |

## Built with

Capy's on-device transcription, translation and notes run on [QVAC](https://github.com/tetherto/qvac), Tether's local AI. Our work stands on [Holepunch](https://github.com/holepunchto) (Hyperswarm, Bare, Pear), [Wails](https://wails.io) and [MoQ](https://datatracker.ietf.org/group/moq/about/).

## Support the work

Myna, Capy and the Kolo libraries are free and open source. If they save you time, you can help us keep going.

<a href="https://ko-fi.com/ciranda"><img alt="Support us on Ko-fi" src="https://img.shields.io/badge/Ko--fi-support%20us-FF5E5B?logo=ko-fi&logoColor=white&style=for-the-badge"></a>
<a href="https://buymeacoffee.com/ciranda"><img alt="Buy us a coffee" src="https://img.shields.io/badge/Buy%20Me%20a%20Coffee-support%20us-FFDD00?logo=buymeacoffee&logoColor=black&style=for-the-badge"></a>

## Contact

[hello@ciranda.dev](mailto:hello@ciranda.dev) · [YouTube](https://www.youtube.com/@cirandalabs) · [X](https://x.com/cirandalabs) · [Bluesky](https://bsky.app/profile/cirandalabs.bsky.social) · [LinkedIn](https://www.linkedin.com/company/cirandalabs)
