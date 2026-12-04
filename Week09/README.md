# Homework 5 — Week 09 · Your Star, on Epic's Road

Everything is on the `p2p` branch. My game is still a star: one host in the middle, guests around it. I only changed the road to FishyEOS. The old Tugboat/Relay version is in the commits before `Homework 5: start`.

## Step 1 — A product at Epic

I made a product called `Pong-<name>` on the Epic portal, with one Peer2Peer policy and one client.
I added the EOS folder to `.gitignore`. My Unity project is inside `Pong/`, so I had to write `Pong/Assets/StreamingAssets/EOS/` too, because the normal line did not match.

## Step 2 — Two packages, five keys

I installed the EOS Plugin and FishyEOS from git URLs. The newest EOS Plugin (6.3.x) gave a red error inside FishyEOS (`LoginCredentialType` has no `Password`), so I used EOS Plugin `#v6.2.0`. I put the five keys in EOS Configuration. They stay in `Pong/Assets/StreamingAssets/EOS/` and they are not on GitHub.

## Step 3 — Change the road

I added FishyEOS to my NetworkManager and set it as the Transport. Socket Name is `FishyEOS` and Auto Authenticate is on.

1. I didn't change any script here, I only added the FishyEOS component and picked it in the TransportManager.
2. In those seconds FishyEOS logs in to Epic, gets my Product User ID and opens the P2P socket, and after that the server says `Started`.

## Step 4 — Two buttons and an id

I added `_myId`, `_hostId`, `HostP2P` and `JoinP2P` to `ConnectionHud`. When the server is `Started`, I take my id from `LocalProductUserId`. When nothing is running, the HUD shows Host P2P, a box for the id, and Join P2P. When I host, it shows `MY ID: …` and a Copy button. Stop Host clears the id.

## Step 5 — My partner joins

| WHAT I DO | HOST PC | PARTNER PC |
|---|---|---|
| Host P2P, partner joins | `MY ID: 0002badc…` shows, I sent it to my partner. Then `Clients: 2` and `Client 1 joined: RIGHT` | Pasted my id, clicked Join P2P. `Client: Started`, `my id = 1`, `You: RIGHT` |
| Play | Ball and both paddles move, score went to `LEFT 4 : 0`, RTT 33 ms | Same game on their screen, `LEFT 4 : 1` and later `LEFT 8 : 1`, RTT 67–93 ms |
| Stop Host | In the middle of a rally I clicked Stop (my HUD shows Stop Server, because FishyEOS reports the host client as `Stopped`). `[Server] Stopped`, back to the buttons | `[ClientPeer] Connection to server closed.`, `[Client] Stopped`, the game is gone and the HUD is back to Host P2P / Join P2P |

Screenshots: [host](evidence/host.webp), [partner](evidence/partner.jpg), [partner at 8 : 1](evidence/partner-8-1.jpg), [partner after Stop Host](evidence/partner-host-left.jpg)

1. My partner didn't type an IP, they just pasted my 32-character id.
2. It's a star, because the guest only talks to the host, so when the host leaves the game is gone for the guest too.
3. With 3 players my star has 2 connections, but a mesh would have 3.

## Step 6 — Direct or relayed?

| SETTING | HOST CONSOLE SAYS | GUEST RTT |
|---|---|---|
| `AllowRelays` (default) | `[P2P] 000234a2…: DirectConnection` | 67–93 ms |
| `ForceRelays` | `[P2P] 000234a2…: RelayedConnection` | 147 ms |

My partner used their own internet connection, not my network. For `ForceRelays` we both ticked Force relay before connecting.

Screenshots: [host, force relay, partner joined](evidence/host-forcerelay-joined.webp), [host, force relay](evidence/host-forcerelay.webp), [partner, force relay](evidence/partner-forcerelay.jpg)

1. Direct was faster (67–93 ms vs 147 ms), because the packets go straight to my PC and don't go around through Epic's relay.
2. With a direct line my partner can see my IP address, the relay hides it.
3. For strangers I would pick `ForceRelays`, so nobody sees my IP.

AI help: I used Claude for the FishyEOS setup and the HUD code. I tested it in Unity with my partner.
