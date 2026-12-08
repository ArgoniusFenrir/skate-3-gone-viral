# Analysis and Validation

Analysis and validation procedures confirming reverse engineering findings against live runtime execution.

## Trophy Details

PS3 games come with a `TROPHY.TRP` archive that describes every trophy the title can award.
Parsing this archive gives us the game-defined identifier for Gone Viral that we can then search for in the game executable.

The relevant entry from `TROPHY.TRP` is:

```
<trophy id="019" hidden="yes" ttype="B" pid="000">
  <name>Gone Viral</name>
  <detail>Catch the Skate Flu</detail>
</trophy>
```

| Field       | Value | Meaning |
|-------------|-------|---------|
| `trophy id` | `019` | Decimal trophy index within this title |
| `hidden`    | `yes` | Hidden in the XMB until earned |
| `ttype`     | `B`   | Bronze trophy |

Trophy ID 19 (`0x13`) is the unique identifier for Gone Viral within Skate 3.
This value is the handle the game engine uses when it calls the PS3 trophy service to award the trophy through a `sceNpTrophyUnlockTrophy` function call.

The same method gives the trophy IDs of other trophies of interest, such as Mantastic Voyage (`0xC`) and Trick Spammer (`0x7`).

## Reverse Engineered Call Graph

The call graph below is the path from joining an online freeskate lobby to the `sceNpTrophyUnlockTrophy` call for Gone Viral.
It only contains functions that were reached in the RPCS3 debugger or that were read from the binary and are marked as such.

The trophy worker thread and everything between the trophy hash and the SDK call were traced with the Mantastic Voyage trophy, because it can be earned over and over without a second player.
Gone Viral enters that same path at `FUN_004b11d4` with its own hash.

| Colour | Meaning |
|--------|---------|
| Green | Reached at runtime with Gone Viral |
| Blue | Reached at runtime with Mantastic Voyage; Gone Viral enters the same function |
| Grey, dashed | Static analysis only, not reached at runtime |

```mermaid
flowchart TD
    subgraph client["Game thread: themain_thread"]
        A["FUN_00481610 or code at 0x00482224<br/>calls FUN_00480838"]
        B["FUN_00467a38: infect-event builder<br/>gate 1: FUN_004ad4ec() != 0<br/>gate 2: roster not empty<br/>gate 3: a roster id is not in the cache at this+0xb40<br/>allocates 0x134-byte class A event, vptr 0x017acc90<br/>FUN_004bd1dc(event, 2, 'Infect')"]
        C["FUN_004a1abc posts the event<br/>indirect call via 0x0119ca04<br/>_opd_FUN_004b2dd8 adds BLAZE-SESSION and BLAZE-PLATFORM headers"]
    end

    subgraph http["Game thread: http_worker"]
        D["send() at 0x00828c88, one call per token<br/>POST /skate3/ws/SkateProfile.asmx/Infect<br/>body: platformId=2&userIds=..."]
    end

    subgraph server["Skate3BlazeServer fork"]
        E["HttpServer.cs: case 'Infect'<br/>200 text/xml<br/>BoolContainer, value = true"]
    end

    subgraph handler["Game client: event handling"]
        F["Response decoding, class A vtable<br/>slot +0x40 _opd_FUN_004b7b58<br/>slot +0x44 _opd_FUN_004b7638<br/>slot +0x48 _opd_FUN_0116f2ec<br/>BoolContainer (0x12bdaa8e): event+0x130 = value"]
        G["_opd_FUN_0046eb04: skate3_unlock_gone_viral<br/>listener vtable 0x017ac5f8, slot +0x38<br/>event slot +0x18 == 0x2b and byte event+0x130 != 0"]
    end

    subgraph trophy["Game thread: trophy_thread"]
        H["FUN_004b11d4: trophy request<br/>r3 = 0x17e8ac1014ab97a5, r4 = 0"]
        I["FUN_004b10a0: hash to trophy ID<br/>component registry lookup<br/>Gone Viral TrophyDefinition: trophyId = 0x13"]
        J["FUN_004a2e70<br/>global singleton vtable"]
        K["_opd_FUN_004acbc8 at 0x004acbc8<br/>node[2] = trophy ID<br/>sys_cond_signal via FUN_008f8c58 at 0x004acd44"]
        L["TrophyWorkerThread at 0x004bdb60<br/>wakes after sys_cond_wait at 0x008fa51c<br/>reads node[2]"]
        M["sceNpTrophyUnlockTrophy<br/>ctx+0x10, ctx+0x14, trophyId, &platflag"]
    end

    N(["Gone Viral unlocked"])

    A --> B --> C --> D --> E
    E -->|"HTTP response"| F
    F -.->|"How the response reaches the handler was not traced"| G
    G --> H --> I --> J --> K --> L --> M --> N

    classDef gv fill:#d4edda,stroke:#2e7d32,color:#000
    classDef mv fill:#d6e6f7,stroke:#1565c0,color:#000
    classDef st fill:#eeeeee,stroke:#757575,stroke-dasharray: 5 5,color:#000

    class B,C,D,G,H gv
    class I,J,K,L,M mv
    class A,F st
    class E,N gv
```

### Runtime Evidence

Each row is a breakpoint that was hit in the RPCS3 debugger.

| Step | Breakpoint | Observation | Trophy | Session |
|------|------------|-------------|--------|---------|
| Builder | `0x00467a38` | Runs during lobby load, `r3 = 0x4208dfa0`, `LR = 0x0048088c` | Gone Viral | [11-17](sessions/session_20261117.md) |
| Flag store | `0x00467e80` | The builder stores `0` to `event+0x130` | Gone Viral | [11-17](sessions/session_20261117.md), [11-21](sessions/session_20261121.md) |
| HTTP send | `0x00828c88` | Thread `http_worker` sends `POST` with `r4 = event+8` | Gone Viral | [11-21](sessions/session_20261121.md) |
| Handler | `0x0046ec28` | Class A event, slot `+0x18` returns `0x2b`, `LR = 0x0046ebe0` (flag at `event+0x130` forced to `1`) | Gone Viral | [11-17](sessions/session_20261117.md) |
| Trophy request | `0x0046ed0c` | `r3 = 0x17e8ac1014ab97a5`, `r4 = 0` (flag at `event+0x130` forced to `1`) | Gone Viral | [11-17](sessions/session_20261117.md) |
| Hash lookup | `0x004b12c4`, `0x004b12c8`, `0x004b12d0` | Hash enters `FUN_004b10a0`, `r3 = 0xC` comes out and is forwarded to `FUN_004a2e70` | Mantastic Voyage | [10-21](sessions/session_20261021.md) |
| Enqueue | `0x004acbc8` | `r4 = 0xc` (`param_2` = trophy ID) | Mantastic Voyage | [10-20](sessions/session_20261020.md) |
| Signal | `0x004acd44` | `r30 = 0xc` | Mantastic Voyage | [10-20](sessions/session_20261020.md) |
| Signal wrapper | `0x008f8cd8` | `r3 = 0x86049400`, the condvar handle of the worker, called from `_opd_FUN_004acbc8` on `themain_thread` | Mantastic Voyage | [10-20](sessions/session_20261020.md) |
| Wake-up | `0x008fa520` | `r3 = 0x0`: woken by `sys_cond_signal`, not by a timeout | Mantastic Voyage | [10-20](sessions/session_20261020.md) |
| Worker | `0x004bdf4c` | `r31` = trophy ID: `0xC` for Mantastic Voyage, `0x7` for Trick Spammer | Mantastic Voyage, Trick Spammer | [10-20](sessions/session_20261020.md) |
| SDK call | `0x0144cec4` | `r5 = 0xc` | Mantastic Voyage | [10-20](sessions/session_20261020.md) |

### How the Gone Viral Hash Was Found

Trophies are not requested by ID. `FUN_004b11d4` takes a 64-bit hash and `FUN_004b10a0` turns it into the ID from `TROPHY.TRP`.

1. The hash to ID mapping is not a static table in the ELF.
   `FUN_004b10a0` looks up a `TrophyDefinition` object by hash in a runtime component registry (`FUN_0073f238(0x9cb9012080f727b9, hash)`).
   It then reads an enabled flag (key `0xce07c47e53576879`) and the trophy ID (key `0x4042d2f96c4e4b8c`) with `FUN_0073a040`.
2. Every `TrophyDefinition` has a property block that starts with the key `0x4042d2f96c4e4b8c`, followed by the trophy ID.
   The owning node stores the trophy hash at `node + 0x18`.
3. Searching the RPCS3 memory viewer for the 12 bytes `40 42 d2 f9 6c 4e 4b 8c 00 00 00 13` (key followed by trophy ID `0x13`) gave exactly one hit at `0x30903220`.
   The node that points to it is at `0x309791f0` and holds the hash `0x17e8ac1014ab97a5`.
4. In the binary this hash is used once: `_opd_FUN_0046eb04` calls `FUN_004b11d4(0x17e8ac1014ab97a5, 0)`.

To prove at runtime that this hash unlocks Gone Viral, the Mantastic Voyage hash in `FUN_00500734` was replaced with the Gone Viral hash using an RPCS3 [patch](../rpcs3/imported_patch.yml).
Three manuals in a single sequence then unlocked Gone Viral ([session 2026-10-22](sessions/session_20261022.md)).

![unlock_gone_viral_through_hash](media/unlock_gone_viral_through_hash.gif)

Two further RPCS3 patches made this practical: one stubs `sceNpTrophyUnlockTrophy` and one skips the local unlock bitset update.
Together they allow a trophy to be triggered again and again without restarting the game ([session 2026-10-18](sessions/session_20261018.md)).

## How the Server-Side Response Was Found

Reaching the handler `_opd_FUN_0046eb04` from the game side was not enough: it only calls `FUN_004b11d4` when the byte at `event+0x130` is not zero.
The remaining question was what makes that byte `1` in a real infection.

### 1. The handler works, the flag is the only gate

At the first freeskate join the cache at `this+0xb40` is empty, so the builder `FUN_00467a38` reaches `0x00467e80`.
Setting `r0 = 1` there with the RPCS3 register editor made `0x0046ec28` and then `0x0046ed0c` hit with the Gone Viral hash, and the trophy unlocked ([session 2026-11-17](sessions/session_20261117.md)).
Left alone, the builder always stores `0` to `event+0x130` (`li r0,0` at `0x00467e74`, `stb` at `0x00467e80`).
The flag setter `_opd_FUN_0116f2ec` was never hit in the runs of [session 2026-11-21](sessions/session_20261121.md).

### 2. The event is an HTTP request

- The builder calls `FUN_004bd1dc(event, 2, "Infect")`.
  This leads to the URL builder `FUN_004b3d38`, which uses an inline jump table at `0x004b3da4`.
  Ghidra cannot recover it, so it was decoded by hand from the ELF bytes.
  Index `2` selects the format string `/skate3/ws/SkateProfile.asmx/%s`.
  The other indexes select `SkateReel` (1), `SkateDLC` (3), `SkateCAS` (4), `SkateMsg` (5), `SkateTeam` (6), `SkateFeed` (7) and `SkateStats` (8), all as `/skate3/ws/<name>.asmx/%s`.
- Method id `4` is stored at `event+0x1c` and `FUN_0080e6cc` maps it to `POST`.
- The game imports no `cellHttp` request functions. It builds the request itself and writes it with many small `send` calls.
- Breakpoints at `0x00468094`, `0x004a1b34`, `0x004b2dd8` and `0x00828c88` followed the event from the builder to `send` in the `http_worker` thread.

A packet capture (`tcpdump -i any -A -s0 'tcp port 80'`) with the public `Skate3BlazeServer` showed:

| Direction | Content |
|-----------|---------|
| Out, 4 bytes | `POST` |
| Out | `/skate3/ws/SkateProfile.asmx/Infect HTTP/1.1` |
| In, 25 bytes | `HTTP/1.1 100 Continue` |
| Out, 25 bytes | Body `platformId=2&userIds=6766` |
| In, 341 bytes | `HTTP/1.1 404 Not Found` |

`6766` is `0x1a6e`, the local id in the roster and cache.
The public server answered `404` because its `HttpServer.cs` has no `Infect` case, and its `default` branch returns `404`.

### 3. The response type

The class A vtable (`0x017acc90`) decodes a response in three steps:

| Slot | Code | Role |
|------|------|------|
| `+0x40` | `_opd_FUN_004b7b58` | Builds an `XmlSerializerImpl` deserializer and calls slot `+0x44` with the container |
| `+0x44` | `_opd_FUN_004b7638` | Stores the field for an `ErrorContainer` (`0x2ff145ec`), otherwise calls slot `+0x48` |
| `+0x48` | `_opd_FUN_0116f2ec` | If the container is a `BoolContainer` (`0x12bdaa8e`), copies the byte at `container+8` into `event+0x130` |

The type name `BoolContainer` is a string in the game binary at `0x014998b0`, next to `IntegerContainer`, `LongContainer`, `StringContainer` and `ErrorContainer`.
The server already answered with `<IntegerContainer><value>..</value></IntegerContainer>` and `<LongContainer>` in the same shape, but its source had no `BoolContainer`.
This chain is from static analysis only.
No direct call to slot `+0x40` on a class A event was found, because the call is virtual, and the flag setter was never hit under the public server (which answered `404`).
How the reply reaches the event was therefore not traced.
The only runtime proof is that the reply `BoolContainer` with `true` unlocks the trophy.
The string `hasFlu` in the `ProfileInfo` container was checked, but nothing links it to the `Infect` request or the trophy.

### 4. The server patch

The fork [ArgoniusFenrir/Skate3BlazeServer](https://github.com/ArgoniusFenrir/Skate3BlazeServer/tree/main.gone_viral) ([commit `d55d405`](https://github.com/ArgoniusFenrir/Skate3BlazeServer/commit/d55d405c8fc90ca4fffac54caf19a3928f01986f)) changes `Skate Custom Server/Servers/HTTP/HttpServer.cs`:

- A new `case "Infect":` reads the request body, logs it and answers with a `BoolContainer` holding `true`.
- The `default` branch logs `[ASMX 404] <method> <path>` before it returns `404`.

Server log from joining a freeskate session in RPCS3:

```
[14:40 22/11/2026] [Infect] POST /skate3/ws/SkateProfile.asmx/Infect body: platformId=2&userIds=1
[14:40 22/11/2026] [Infect] response: 200 text/xml body:
<BoolContainer>
  <value>true</value>
</BoolContainer>
```

With this response the trophy unlocked without patching the game.
The `userIds` value was `6766` in the earlier capture and `1` here. The cause was not investigated.

The patch answers `true` to every `Infect` request and does not decide whether a player was actually infected.
How the official EA server decided this was not investigated.
The goal was to make the unattainable Gone Viral trophy unlockable, not to match the EA implementation.

## Validation

### RPCS3

RPCS3 was connected to a locally compiled Skate3BlazeServer with the `Infect` patch.
The `IP/Hosts switches` setting was changed to:

```
gosredirector.ea.com=127.0.0.1&&downloads.skate.online.ea.com=127.0.0.1
```

None of the patches from `imported_patch.yml` mentioned in the earlier sessions were enabled, to keep the environment as close as possible to real PS3 hardware.
In the recording, RPCS3 joins a freeskate lobby on the left and the server log is on the right. The `POST` shows up in the log, the server answers it, and a moment later Gone Viral unlocks ([session 2026-11-22](sessions/session_20261122.md)).

![unlock_gone_viral_rpcs3](media/unlock_gone_viral_rpcs3.gif)

### Real PS3 Hardware

A real PS3 was pointed at the same server through DNS ([session 2026-12-04](sessions/session_20261204.md)):

1. The hostnames `gosredirector.ea.com` and `downloads.skate.online.ea.com` resolve to the server (done in a pfSense router).
2. In `settings.json`, `LocalHost` is `true` and `LocalIPAddress` is the IP address of the server.
3. The PS3 network settings use the custom DNS server.
4. Skate 3 is started and logs into EA Nation.

Joining a freeskate lobby gave the same result as in RPCS3: the game sent the `POST` request, the server answered it the same way and Gone Viral unlocked.
The recording is low quality because no capture card was available.

![unlock_gone_viral_ps3](media/unlock_gone_viral_ps3.gif)

## Online Trophies on Real PS3 Hardware

All online trophies and whether the fork of Skate3BlazeServer can unlock them in its current state, tested on real PS3 hardware.
A second PS3 was connected to the same `Skate3BlazeServer` instance for the trophies that need one.
Blaze component `11` with commands `1600` and `2700` were also called by the game, but neither is implemented.

| Name | Detail | Obtainable | Comment |
| ---- | ------ | ---------- | ------- |
| It takes a really big village… | Reach community board sales target | Yes | Unlocks when you start the game and connect to EA Nation or after playing for a bit |
| Constructive Criticism | Rate 5 skate.Parks, 5 Films, and 5 Photos | No | `POST /skate3/ws/SkateProfile.asmx/SetUserDLC` is not implemented by `Skate3BlazeServer` |
| Artsy Fartsy | Upload 5 Films and 5 Photos, and 3 skate.Parks | No | `POST /skate3/ws/SkateProfile.asmx/SetUserDLC` is not implemented by `Skate3BlazeServer` |
| Sellout! | Create a Logo and put it on your Skater | No | `GET /skate3/ws/SkateProfile.asmx/GetUserLogos` is not implemented by `Skate3BlazeServer` |
| Gone Viral | Catch the Skate Flu | Yes | Unlocks when joining a freeskate session |
| Talking bout Team practice | Play in a 6-player Team Freeskate session | No | Teams are currently not supported |
| You’re Winner! | Win a Ranked Online Solo Challenge | Yes | Unlocks with a second PS3 connected to the same `Skate3BlazeServer` instance and completing the requirement |
| Co-Operator | Complete an Online Career challenge | Yes | Unlocks with a second PS3 connected to the same `Skate3BlazeServer` instance and completing the requirement |
| Throw Down | Win a Ranked Online Team Challenge | No | Teams are currently not supported |
| Team Up | Be part of a team with two or more skaters | No | Teams are currently not supported |
| Lot Pwners | Win a Ranked Team Own The Lot | No | Teams are currently not supported |
| High Five! | Win any 5 Ranked Challenges | Yes | Unlocks with a second PS3 connected to the same `Skate3BlazeServer` instance and completing the requirement |
