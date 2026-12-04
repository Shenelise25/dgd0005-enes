# Homework 5 — Week 09 · Your Star, on Epic's Road

Branch: `p2p`. The shape is still a star (one host, guests around it); only the transport changed from Tugboat/Unity Relay to **FishyEOS**. The old version is on `main`.

## Step 1 — A product at Epic

- `.gitignore` ignores `Pong/Assets/StreamingAssets/EOS/` (the Unity project is in `Pong/`, so the line needs the `Pong/` prefix; the plain `Assets/StreamingAssets/EOS/` line is kept too).
- Epic Developer Portal product: `Pong-<name>`, one **Peer2Peer** client policy, one client.

## Step 2 — Two packages, five keys

- `com.playeveryware.eos` (EOS Plugin for Unity) and `com.etdofresh.fishyeos` are in `Pong/Packages/manifest.json`.
- The five values are only in `Pong/Assets/StreamingAssets/EOS/`, which is not on GitHub.

## Step 3 — Change the road

- `NetworkManager` has a **FishyEOS** component (Socket Name `FishyEOS`, Auto Authenticate on), and `TransportManager ▸ Transport = FishyEOS`.

1. I changed no scripts in this step; only the `NetworkManager` object in the scene got the FishyEOS component and the TransportManager now points at it.
2. In those seconds FishyEOS logs in to EOS Connect (Device ID login), receives this PC's Product User ID and opens the P2P socket, and only then does the server report `Started`.

## Step 4 — Two buttons and an id

`ConnectionHud` now has `_myId`, `_hostId`, `HostP2P()` and `JoinP2P()`. `OnServerState` fills `_myId` from `LocalProductUserId` when the server is `Started`. With nothing running the HUD shows **Host P2P**, a text field for the host id and **Join P2P**; while hosting it shows `MY ID: …` and **Copy**. **Stop Host** clears `_myId`.

## Step 5 — Your partner joins

| WHAT YOU DO | HOST PC | PARTNER PC |
|---|---|---|
| Host P2P, partner joins | TODO | TODO |
| Play | TODO | TODO |
| Stop Host | TODO | TODO |

Screenshots: TODO `Week09/evidence/host.png`, `Week09/evidence/partner.png`

1. Instead of an IP the guest pasted the host's 32-character Product User ID.
2. It proves a star, because the guest was connected only to the host, so when the host stopped there was nobody left to run the game for the guest.
3. With a third player (host + 2 guests) my star has 2 connections, while a mesh of 3 players would have 3 (n·(n−1)/2).

## Step 6 — Direct or relayed?

| SETTING | HOST CONSOLE SAYS | GUEST RTT |
|---|---|---|
| `AllowRelays` (default) | TODO `[P2P] …: DirectConnection / RelayedConnection` | TODO ms |
| `ForceRelays` | TODO `[P2P] …: RelayedConnection` | TODO ms |

1. TODO (after measuring): the direct road is normally faster because packets go straight from PC to PC instead of taking a detour through Epic's relay server.
2. With a direct line my partner learns my public IP address; the relay hides it.
3. For strangers I would use `ForceRelays`, so no player sees another player's IP address.

AI help: Claude (Anthropic) wrote the Step 3 scene change, the Step 4 and Step 6 code in `ConnectionHud.cs`, and a draft of these answers; I checked them in Unity and with my partner.
