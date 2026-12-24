<!-- SPDX-License-Identifier: GPL-2.0-or-later -->
# Goodix USB 27c6:5125 technical manual

This is the authoritative public technical reference for this repository's
Goodix USB `27c6:5125` support. It explains the current implementation from the
USB reader to Fedora authentication consumers, including the secure session,
image and biometric pipeline, system integration, installation, recovery, and
qualification boundary.

The Goodix USB `27c6:5125` driver provides native fingerprint acquisition,
biometric recognition and integration with Fedora KDE. Its native biometric
engine is ChicagoHS (Type 24), which replaces the earlier SIGFM implementation.
The original USB/TLS, pairing and desktop-integration contracts remain in
scope. Initial live verification of enrollment, matching and Fedora KDE
authentication was completed on one reader.
The limited observations do not establish biometric accuracy statistics,
multi-device reliability or physical uniqueness. The software contracts below
are independent of any such performance claim.

The implementation is intentionally narrow. A successful result on the
qualified target must not be generalized to a different Goodix reader,
unlisted firmware, distribution, desktop, or authentication policy. Start with
[Installation](docs/INSTALLATION.md) for deployment instructions and use this
manual when reviewing, maintaining, or diagnosing the design.

## Contents

1. [Purpose and support scope](#1-purpose-and-support-scope)
2. [Hardware and device identity](#2-hardware-and-device-identity)
3. [System architecture and ownership](#3-system-architecture-and-ownership)
4. [libfprint driver architecture](#4-libfprint-driver-architecture)
5. [Host pairing state and secure transport](#5-host-pairing-state-and-secure-transport)
6. [Device initialization and secure-session lifecycle](#6-device-initialization-and-secure-session-lifecycle)
7. [Finger detection, capture, release, and cancellation](#7-finger-detection-capture-release-and-cancellation)
8. [Image decoding and preprocessing](#8-image-decoding-and-preprocessing)
9. [Biometric features, templates, and matching](#9-biometric-features-templates-and-matching)
10. [Enrollment, verification, and identification](#10-enrollment-verification-and-identification)
11. [Templates, storage, and multi-user behavior](#11-templates-storage-and-multi-user-behavior)
12. [fprintd integration](#12-fprintd-integration)
13. [Authentication consumers](#13-authentication-consumers)
14. [SELinux and host integration](#14-selinux-and-host-integration)
15. [Build and runtime dependencies](#15-build-and-runtime-dependencies)
16. [Installation, update, and rollback](#16-installation-update-and-rollback)
17. [Removal and emergency recovery](#17-removal-and-emergency-recovery)
18. [Factory preservation, security, and privacy](#18-factory-preservation-security-and-privacy)
19. [Qualification and known limitations](#19-qualification-and-known-limitations)
20. [Troubleshooting and diagnostic principles](#20-troubleshooting-and-diagnostic-principles)
21. [Developer invariants, licensing, and references](#21-developer-invariants-licensing-and-references)

## 1. Purpose and support scope

The project adds one image-based fingerprint reader to Fedora's existing
`libfprint`/`fprintd` architecture. It is not a generic Goodix driver family and
does not replace Fedora's authentication stack.

### 1.1 Target and inherited baseline scope

| Dimension | Current boundary |
| --- | --- |
| USB identity | Goodix `27c6:5125` |
| Recognized reader applications | `GF_ST411SEC_APP_12509` and `GF_ST411SEC_APP_12508` |
| Initial live functional scope | One USB `27c6:5125` reader running APP12509 in a Fedora KDE VM |
| Host | Fedora 44 KDE, x86_64 |
| Accounts | Local accounts |
| Mandatory access control | SELinux Enforcing |
| Daemon and consumers | Fedora `fprintd`, PAM, Plasma, KScreenLocker, sudo, and PolicyKit |
| Reader population | One integrated reader within the qualified target scope |

Other configurations are **not qualified**. That wording means there is not
enough evidence to claim support; it does not prove that every other
configuration is incompatible.

Contributor observations of ChicagoHS on APP12508 are summarized in
[Qualification and known limitations](#19-qualification-and-known-limitations).
They extend the hardware evidence without expanding the Fedora KDE support scope.

### 1.2 Support boundary

The implementation enforces parser, state, lifecycle and ownership checks.
These checks do not establish statistical recognition accuracy or compatibility
with unlisted systems. Support is limited to the hardware/software scope above;
the [validation reference](docs/VALIDATION.md) records the release support basis.

## 2. Hardware and device identity

The driver registers only USB vendor/product ID `27c6:5125`; discovery itself is
based on that ID. Opening the device is inert. A biometric activation claims the
USB interface and proceeds only after the bounded read-only preflight has
confirmed one of the two exact supported application identities and target
binding, and has established the host pairing state the secure session will rely
on.

The preflight `A8` typed response selects the application; USB discovery alone
does not select a firmware revision:

| Exact device identity | Application tag (`app`) | `identity_length` |
| --- | --- | ---: |
| `GF_ST411SEC_APP_12509` | `APP12509` | 22 bytes, including the terminating NUL |
| `GF_ST411SEC_APP_12508` | `APP12508` | 22 bytes, including the terminating NUL |

Preflight stores the exact bytes in `identity` with their length and application
tag. Unknown revisions, truncated or oversized responses, and missing or altered
NUL terminators are rejected. Pairing activation requires `app`, `identity` and
`identity_length` to agree exactly and checks the buffer bounds before copying;
missing or inconsistent evidence fails before state reservation or `E0`
construction. There is no fallback revision for invalid preflight evidence.

The device layer passes the selected tag to the runtime coordinator. Both the
coordinator and activation boundary bind state-v2 to that tag and supply the
corresponding exact identity to the secure session. Its subsequent `A8` response
must match that selected identity byte-for-byte, including length; a different
allowlisted revision cannot satisfy the check.

Interface 0 supplies the bulk transport used by the implementation:

| Property | Current value |
| --- | --- |
| Bulk OUT endpoint | `0x01` |
| Bulk IN endpoint | `0x81` |
| Bulk endpoint maximum packet size | 64 bytes |
| Observed interrupt IN endpoint | `0x82`; not used as a separate protocol-event channel by this implementation |
| Outbound B0 TLS chunk | Fixed 64-byte submission, zero-padded as needed |
| Canonical image geometry | 80 × 64 pixels |
| Canonical sample count | 5,120 |
| Driver identifier | `goodix_27c6_5125_chicago` |

The `IRQ` labels used later in this manual name Goodix protocol notifications,
not a separately used USB interrupt endpoint. Host commands, responses, secure
records, and acquisition notifications are all coordinated over bulk IN/OUT by
one router.

The implementation does not claim a physical DPI, pixels-per-millimetre value,
or final human-facing orientation. The 80 × 64 raster has a stable canonical
orientation for preprocessing and matching; that is different from a calibrated
physical orientation claim.

Firmware flashing, application replacement, OTP writes, factory-data writes, and
persistent identity or mode changes are outside the supported path. The single
persistent mutation the driver performs is one bounded host-pairing write,
qualified in
[Factory-preserving command boundary](#181-factory-preserving-command-boundary).

### 2.1 USB transport and A0/B0 framing

The 64-byte endpoint maximum packet size is a USB bus-packet property, not a
Goodix frame-length rule. The host USB stack may packetize one bulk submission;
the receive router correspondingly accumulates bounded input and recognizes A0
or B0 frames from their declared logical lengths rather than from transfer
boundaries.

An A0 logical frame has this production layout:

| Offset | Size | Field | Current rule |
| --- | ---: | --- | --- |
| `0` | 1 | Outer type | `0xA0` |
| `1..2` | 2 | Outer payload length | Little-endian; `body_length + 4` |
| `3` | 1 | Outer additive tag | `(0xA0 + length_low + length_high) mod 256` |
| `4` | 1 | Wire control | Command or response control carried on the wire |
| `5..6` | 2 | Inner length | Little-endian; body plus the final checksum |
| `7..n-2` | variable | Body | Phase-specific bounded bytes |
| `n-1` | 1 | Inner additive checksum | Chosen so `checksum_control + inner_length_low + inner_length_high + sum(body) + checksum` is `0xAA` modulo 256 |

The codec deliberately accepts a wire control and a checksum control as
separate inputs. The required checksum coordinate is defined by the specific
builder and phase; it must not be inferred generically from the wire control.
Ordinary pre-TLS secure-session commands use the wire control itself, while D1
carries wire control `0xD1` with checksum control `0xD0`. The post-TLS lifecycle
builder uses `control & 0xFE`, for example wire control `0xAF` with checksum
control `0xAE`. These encoding rules imply no broader control-bit semantics.

Current production has two A0 physical-submission regimes. The pre-TLS
secure-session builder submits each complete logical frame directly at its
exact length. The post-TLS lifecycle builder requires a logical frame no longer
than 64 bytes, copies it into a zero-initialized 64-byte buffer, and submits all
64 bytes. USB packetization beneath either bulk request is separate. B0 has the
same four-byte outer shape with type `0xB0`, and its payload is exactly one
complete TLS record. B0 is only a Goodix transport wrapper: it adds no cipher,
authentication, compression, or key layer beyond TLS itself.

| Quantity | Meaning in the current implementation |
| --- | --- |
| TLS record length | Exact record emitted by OpenSSL, including the TLS record's own header; becomes the B0 payload length |
| B0 logical-frame length | Four-byte Goodix header plus the complete TLS record |
| Pre-TLS A0 USB submission length | Exact A0 logical-frame length in one bulk request |
| Post-TLS A0 USB submission length | Fixed 64 bytes; the zero-filled tail follows the logical frame |
| B0 USB submission length | Always 64 bytes per staged request; the last request copies the remaining logical bytes into a zero-initialized 64-byte buffer |

Only one physical OUT is outstanding. For B0, the next 64-byte staging chunk is
submitted only after the preceding completion succeeds for the active action
generation; the record is complete only after every chunk completion. Stale
generation callbacks cannot advance the current record. Consecutive outbound
B0 logical records are separated by 10 ms after the preceding record completes;
this processing interval is required between records, not between the 64-byte
chunks of one record. On receive, the single router similarly owns one
outstanding bulk IN, tolerates fragmented or coalesced USB completions, and
delivers a frame only after its complete bounded logical length is present.

## 3. System architecture and ownership

The public runtime keeps the normal Fedora ownership boundaries. Only the
device-specific `libfprint` implementation, its narrowly required private
libraries, host pairing state, and a small Plasma Login selector are
project-owned.

```mermaid
flowchart LR
    Reader["Goodix USB 27c6:5125"]
    Driver["Project libfprint runtime<br/>USB, TLS, image, matching"]
    Daemon["Fedora fprintd<br/>D-Bus ownership and storage"]
    PAM["Fedora PAM"]
    KDE["Plasma Login and KScreenLocker"]
    CLI["sudo"]
    PK["PolicyKit agents"]

    Reader <--> Driver
    Driver <--> Daemon
    Daemon <--> PAM
    PAM --> KDE
    PAM --> CLI
    PAM --> PK
```

| Layer | Responsibility | Explicit non-responsibility |
| --- | --- | --- |
| Reader | Sensing, Goodix command protocol, TLS client role | Linux user identity and host template storage |
| Goodix driver | USB framing, secure session, capture, preprocessing, biometric extraction/matching, cancellation fences | D-Bus authorization, PAM policy, account lifecycle |
| `libfprint` | Device/action abstraction and print serialization | System user authorization |
| Fedora `fprintd` | D-Bus API, exclusive client claim, action orchestration, per-user template files | Goodix pairing-state or USB-protocol management |
| Fedora PAM and KDE | Authentication policy and user interaction | USB or biometric algorithm implementation |
| Installer/recovery tools | Build, validation, system integration, safe replacement/removal | Biometric authentication and reader reprogramming |

The stock daemon remains `/usr/libexec/fprintd`. A systemd drop-in sets only a
private `LD_LIBRARY_PATH` so that this daemon resolves the project-built
`libfprint` with its statically linked native biometric backend. The project does not ship a
forked `fprintd`, greeter, sudo, PolicyKit service, or global PAM policy.

This separation matters during failure: a driver action may fail without
granting authentication; a PAM consumer may refuse a fingerprint even when the
driver works; and removal can expose current Fedora authentication files without
restoring an obsolete snapshot.

## 4. libfprint driver architecture

The device is implemented as an image device with enroll, verify, identify,
press/release reporting, and cancellation support. One per-open device context
owns the resources that must agree about an action:

| Context member | Role |
| --- | --- |
| Runtime state view | Validated target identity, TLS/session inputs, configuration, and FDT data derived from host pairing state |
| USB backend | Bounded asynchronous bulk transfers on interface 0 |
| Frame router | Sole owner of physical bulk-IN reception and A0/B0 demultiplexing |
| Secure-session machine | Ordered pre-TLS bootstrap and response validation |
| TLS engine | In-memory TLS 1.2 PSK server state and recordization |
| Post-TLS lifecycle | Baseline, FDT preparation, finger detection, image, release, and STOP |
| Biometric pipeline | Decode, preprocess, extract features or match templates |
| Action fences | Generation tokens, cancellation state, callback drains, and poison state |

### 4.1 Open and close boundary

Opening the libfprint device only allocates the context. It deliberately reads no
host pairing state, claims no USB interface and submits no USB traffic, so
enumeration, discovery, boot and an uninitialized login cannot reach the reader.
Activation is the boundary that selects the runtime state source, claims USB
interface 0, and starts receive synchronization and the secure reader
preparation for an enroll, verify, or identify action.

The transport epoch covers physical ownership of interface 0 and the associated
protocol state. It can end while the libfprint device remains open and fprintd
retains the client's [D-Bus Claim](#121-claim-and-action-lifetime). Device close
fences new work, invalidates the generation, drains host callbacks, releases
any remaining interface claim and clears context and secret state.

### 4.2 Single receive owner

There is never a competing USB reader for command and TLS traffic. The router
owns the physical bulk-IN stream and directs validated frames to either:

- A0 command/response processing; or
- B0 TLS-record processing.

Logical protocol lengths are not inferred from the size of one USB transfer.
Parsers accumulate bounded input, validate framing and checksums, reject trailing
or out-of-phase data, and only then deliver a typed event to the active state
machine.

### 4.3 Action generations and stale work

Every activation has a generation. Asynchronous callbacks and results are
accepted only for the generation that created them. Cancellation invalidates
that generation and waits for outstanding host callbacks to drain.

Generation checks prevent an old callback from completing a new action. Neither
host drain nor the bounded quiet-IN interval before each secure session proves
that the reader cannot still emit old bytes. A poisoned epoch cannot resume.
Only the explicit recovery paths in section 6 allow the driver to discard it
and start a fresh epoch without closing the libfprint device.

## 5. Host pairing state and secure transport

The driver is self-contained. It needs no externally supplied reader secret,
configuration file or calibration cache: everything the secure session requires is
either read from the reader during a bounded read-only preflight or derived
locally from that evidence. Installation performs no reader access and no
pairing; the host pairing state directory is created empty and root-only.

Three pure, side-effect-free boundaries supply the session inputs:

| Boundary | Input | Output and rejection rule |
| --- | --- | --- |
| Pairing crypto | The 32-byte Linux PSK | The 102-byte `BB010003` envelope and its 32-byte `BB020003` SHA-256 validator. Fixed profile shared by APP12509 and APP12508; no USB or persistence surface |
| CONFIG90 derivation | `chip_id` plus a strict 64-byte OTP record | The complete 224-byte Type 12 configuration plus the calibration record it applied. Rejects unknown chip profiles, OTP CRC failures and ambiguous calibration fields |
| `BB010002` validator | The live 332-byte record | Structural acceptance of the common DPAPI-shaped layout. Treats the protected regions as opaque; neither decrypts nor synthesizes them |

The pairing derivation uses the same fixed producer/KDF key, GCM AAD and
envelope format for both recognized revisions. Selecting an application identity
does not select a different cryptographic profile or alter the pairing write,
readback or TLS proof requirements.

The 224-byte configuration record ends with a little-endian 16-bit finalizer.
Interpreting the first 222 bytes as 111 little-endian 16-bit words:

```text
finalizer = (-0xa5a5 - (word[0] + ... + word[110])) mod 65536
```

The OTP record is accepted only after three independent CRC-8 group checks, each
using polynomial `0x07`, no reflection and an inverted result, over a fixed
selection of record bytes and compared against the stored byte at offset `60`,
`61` and `63` respectively. The derivation output is byte-identical to the
qualified target configuration.

The production runtime enters the read-only coordinator only after an explicit
libfprint action. Enumeration, ordinary open, installer, boot and an
uninitialized login do not load state or claim USB. The coordinator selects the
matching host pairing generation when one is already usable; every biometric
capture action then runs the bounded read-only preflight, which derives CONFIG90,
constructs the full target binding and confirms what the secure session may rely
on. An action that has neither usable host state nor a coordinator decision
requiring that preflight fails closed before USB claim. If neither the live
validator nor the host state can establish an already-active Linux pairing, the
production activation boundary reserves and executes one qualified pairing
transaction.

The bounded read-only preflight applies to every biometric capture action:
enroll, identify (including the identify that stock fprintd uses as its
enrollment duplicate check) and verify. Host pairing selection is bound to target
evidence that only the preflight can reconstruct.
It validates the target, reads `BB010002` and the current `BB020003` validator,
and derives CONFIG90 before the strict secure session is allowed to rely on
stored pairing state. A structurally valid `BB020003` record whose 32-byte value
differs from the expected validator is a pairing-state mismatch, not a malformed
typed response. A matching validator continues with the stored pairing;
an authorized mismatch transfers ownership to the activation graph.
This pre-session graph and the secure-session graph share the
same bounded USB router and canonical A0 codec. They remain separate state
machines because the secure-session graph requires an already selected
PSK/validator/configuration and proceeds into runtime configuration and TLS,
whereas the preflight gathers the evidence needed either to select stored pairing
state or to construct a fully bound pairing transaction.

The activation graph generates a local CSPRNG PSK only for an absent state, or
reuses the existing Linux PSK after a proven external replacement. Before an E0
frame can be constructed, it durably writes and reloads a `PREPARED` receipt
that reserves the sole logical write. It then permits exactly one E0, requires
the qualified ACK and completion, reads back `BB010002` byte-for-byte and the
derived `BB020003` validator, and only then starts TLS. There is no automatic E0
retry. TLS proof promotes `PREPARED` to `ACTIVE`; only after that proof does the
runtime continue into the zero-seed FDT boundary.

This host-pairing write is the only persistent reader mutation in the supported
path and is qualified on the target. A reader whose identity, application, chip
profile, OTP or `BB010002` falls outside that qualified boundary fails closed
instead of being written; the driver never synthesizes a `BB010002`, never uses
a null or dummy PSK, and never exports the Linux PSK to another operating
system.

The host pairing store uses two fixed-size generations. Each generation
contains a 32-byte PSK record and a receipt authenticated by that PSK. The
receipt binds VID:PID, exact application, chip profile, OTP digest and CONFIG90
digest. Pairing-generated receipts also bind the SHA-256 digest of the preserved
live `BB010002`. The receipt records `PREPARED`, `ACTIVE` or
`RECOVERY_REQUIRED` transaction state plus the minimum optional 12-byte FDT
table. Files are regular,
non-linked, root-owned mode `0600` below a root-owned mode `0700` directory;
loads use no-follow opens and writes synchronize each temporary file, atomic
rename and containing directory. A complete older generation remains the only
choice until the replacement secret and receipt both validate. After an
interrupted pairing attempt, reconciliation compares the live validator and,
when present, the journaled `BB010002` digest with the candidate and optional
prior validator. A candidate match retries TLS without E0, a prior match after a
reserved transaction requires explicit recovery, and any other result requires
recovery. It never authorizes a speculative second pairing write. The production
coordinator can select an ACTIVE match or a PREPARED
candidate for TLS retry and can perform the host-only ACTIVE promotion after
TLS proof. The coordinator itself exposes no pairing write. Ordinary ACTIVE
reopen uses the journaled Linux PSK with zero E0. Prior-generation and ambiguous
recovery results fail closed; a proven external replacement is handled only by
the separately bounded activation graph.

In the legacy material loader, a schema-parsed
`goodix-5125-device-materials-v1` manifest accepts either full application
identity and carries that selection into the secure-session material view.
The separate policy path that pins the manifest by length and digest retains
its APP12509 identity; it does not infer APP12508 from the manifest. This legacy
loader is not a prerequisite of the self-contained public installation.

Do not attach the host pairing state directory, its contents, raw USB captures,
or derived secrets to a bug report.

### 5.1 TLS roles and boundaries

The reader is the TLS client and the host driver is the TLS server. The session
uses TLS 1.2 with the Linux PSK held in the host pairing state. OpenSSL runs over
memory BIOs; TLS
records are carried inside the validated B0 transport rather than on a socket.
The implementation pins `PSK-AES128-GCM-SHA256` (TLS codepoint `0x00A8`),
disables session tickets, and requires the exact client identity
`Client_identity`.

The implementation:

- accepts only the expected PSK identity/secret relationship;
- copies the PSK into the TLS engine through one controlled callback;
- clears temporary secret buffers after the TLS engine has copied them;
- retains one TLS engine for post-handshake control and image records;
- rejects unexpected record types, lengths, phase changes, and extra bytes; and
- fails closed rather than downgrading or inventing replacement pairing state.

The pre-TLS compatibility validator and the PSK have different roles. A valid
compatibility response does not reveal or replace the secret, and no externally
supplied file is treated as the unique identity of a physical reader.

## 6. Device initialization and secure-session lifecycle

In the stock fprintd path, each explicit biometric action starts a fresh
transport epoch. The driver reacquires runtime material or obtains the
coordinator's permission to proceed without it to preflight. It claims
interface 0 and starts a new generation. Quiet-IN synchronization, read-only
preflight, `A2` re-entry, TLS and FDT preparation must succeed again.
No prior TLS session or learned FDT state carries over. A compiled prepared-login
interface is a separate exception discussed in
[Preparation latency](#122-preparation-latency); no current public consumer
invokes it.

```mermaid
flowchart TD
    Opened["Open: inert, no USB traffic"] -- Explicit action --> Syncing
    subgraph Action["Activation and capture"]
        Syncing["Runtime material, USB claim and quiet IN"] --> Preflight["Target preflight and pairing selection"]
        Preflight --> Bootstrap["A2 re-entry, bootstrap and TLS 1.2 PSK"]
        Bootstrap --> Prepare["FDT readings and baseline preparation"]
        Prepare --> Armed["Finger detection armed"]
        Armed --> Image["Finger down and complete image"]
        Image -- Enroll --> Stage["Stage decision and enrollment release"]
        Stage -- Next sample requested --> Armed
        Image -- Verify or identify --> Result["Host result plus release, STOP and drain"]
    end
    Result -- MATCH or NO_MATCH --> CloseCapture["Fence, release USB and close capture epoch"]
    Stage -- Enrollment complete --> Pending["Fence generation and drain host work"]
    Action -. Cancellation or failure .-> Recovery{"Clean cancellation or eligible<br/>transient within budget?"}
    Recovery -- Yes --> Pending
    Recovery -- No --> Blocked["No reopen until device close"]
    Pending -- Drain or teardown error --> Blocked
    Pending -- Next explicit action --> Teardown["Finish epoch teardown and release USB"]
    Teardown -- Success --> Syncing
    Teardown -- Failure --> Blocked
    CloseCapture -- Failure --> Blocked
    CloseCapture -- Success and next explicit action --> Syncing
```

The driver limits transient recovery under the same Claim to four conditions
during an active production USB action.

- A channel delta exceeds the returned threshold between FDT readings 1–2 or 2–3.
- The second or third `0x36` / IRQ `0x0100` baseline reading has nonzero
  touch bits confined to the six known channels.
- A third IRQ0080 with the expected event format and allowed flags arrives
  during one wait for the first verify/identify IRQ0002 or an enrollment IRQ0002.
- The ChicagoHS [pre-contact enrollment guard](#102-original-twelve-stage-enrollment-policy)
  rejects the first primary image.

The affected action fails. The driver allows up to eight transient reopens
per open device context between counter resets. The counter increments when
a later explicit action successfully tears down the failed epoch, before the
new epoch starts. It resets when the driver records a successful verify or
identify result (`MATCH` or `NO_MATCH`) or completes enrollment successfully.
Cancellation alone leaves it unchanged. After eight such reopens without a
reset, a ninth transient failure blocks further actions until device close.
This host policy is independent of firmware, the per-wait IRQ0080 limit,
PAM retries and enrollment stages.

An independent critical failure or a biometric processing error overrides
recovery eligibility, even during cancellation. Malformed frames, reserved
flag bits, USB, pairing or TLS errors and failed teardown or re-entry require
device close. No recovery path resumes the failed action.

### 6.1 Pre-session receive synchronization

Activation first arms the receive path and looks for a bounded quiet boundary.
Received bytes are discarded during this synchronization phase and the receive
is rearmed; no protocol command is sent first. A zero-byte USB timeout after the
250 ms quiet interval, with the backend drained, is the successful boundary.

This is not an unlimited flush. At most 16 received completions, 64 KiB of data,
or two seconds total are allowed. A non-timeout transfer error, an empty
successful completion, or exhaustion of a hard bound fails closed and poisons
the epoch.

The code does not use blind USB resets, clear-halt loops, factory writes, or
unbounded command retries to force progress. Those operations would hide the
actual state and could cross the factory-preservation boundary.

### 6.2 Pre-TLS bootstrap

The secure bootstrap is a strict phase machine. Its durable responsibilities are:

1. recover the supported application command context;
2. confirm the exact application identity;
3. validate target compatibility against the selected host pairing state;
4. read and bind the expected chip/factory responses without writing them;
5. perform the required operations treated as session/runtime mode and register setup;
6. send the validated configuration record; and
7. enter the transport state in which the reader initiates TLS.

The bounded read-only preflight and, when no active Linux pairing exists, the
single pairing transaction run before this bootstrap and are described in
[Host pairing state and secure transport](#5-host-pairing-state-and-secure-transport).

The current phase order is:

```text
REENTRY_RECOVERY_A2
→ A8
→ E4
→ OEM_COLD_START_A2_1
→ CHIP_82
→ OTP_A6
→ OEM_COLD_START_A2_2
→ MODE_70
→ DAC_220 → DAC_236 → DAC_238 → DAC_23A
→ CONFIG_90
→ D1
→ TLS
```

The phase contracts are deliberately narrower than informal command names:

| Phase/control | Known role | Required response contract | Runtime/persistence evidence boundary |
| --- | --- | --- | --- |
| Re-entry `A2` | Establish the bounded project re-entry state before identification | ACK plus the target-pinned three-byte typed A2 response | Temporary session preparation; not a USB reset, retry loop, or factory reset |
| `A8` | Return and confirm the selected supported application identity | ACK plus the exact typed identity selected by preflight (`GF_ST411SEC_APP_12509` or `GF_ST411SEC_APP_12508`), including its NUL terminator | Read/check only |
| `E4` | Validate the existing target/pairing compatibility binding | ACK plus the expected typed validator response | Does not expose, replace, or provision the PSK |
| Cold-start `A2` #1 | First supported sensor-reset step in the known cold-start path | ACK plus the target-pinned three-byte typed A2 response | Exact request resets the sensor side in current evidence; classified as volatile, not absolute NVM readback proof |
| `0x82` | Read and bind a four-byte target response | ACK plus a four-byte digest-pinned typed response | Read/check; not claimed to be an immutable chip identifier |
| `A6` | Read and bind factory/OTP-related data | ACK plus a 64-byte digest-pinned typed response | Read/check, never an OTP write |
| Cold-start `A2` #2 | Second supported sensor-reset step in the known cold-start path | ACK plus the same target-pinned A2 response shape | Same bounded volatile classification as the first cold-start A2 |
| `0x70` | Select the supported runtime mode | ACK only | Runtime/session mode; no absolute NVM non-mutation claim |
| Four `0x80` DAC writes | Apply validated values to registers `0x0220`, `0x0236`, `0x0238`, and `0x023A` | ACK only for each write | Validated runtime register values; not firmware, OTP, identity, or provisioning |
| `0x90` | Download/write the validated 224-byte configuration | ACK plus exact typed success body `01 00` | Configuration write path classified as runtime for the exact supported replay; it is not a read and not universal NVM proof |
| `D1` | Change from A0 command traffic to B0-wrapped TLS | No ordinary A0 ACK; the reader's B0/TLS ClientHello is required | Transport transition only |

For every ACK-bearing phase above, current production accepts only status
`0x01` or `0x07`, requires the exact command echo and two-byte ACK body, and
does not assign invented names or bit meanings to those status values. The ACK
itself is an A0 outer frame with inner control `0xB0`; that must not be confused
with an outer B0 TLS wrapper. ACK-plus-typed phases require two distinct logical
responses in order, while ACK-only phases complete on the strict ACK. D1 instead
changes the expected outer class directly to B0/TLS.

`CHIP_82` is an implementation phase name for a checked four-byte
target-bound response, not a claim that the value is an immutable chip ID.
During discovery, bytes 1 and 2 encode the supported little-endian chip
profile (`0x2503` or `0x2504`); bytes 0 and 3 remain opaque and are preserved.
The host pairing receipt binds the 16-bit chip profile, while bytes 0 and 3 stay
opaque, so discovery must not invent fixed values for those two coordinates.
`OTP_A6` is a read and check of a 64-byte factory/OTP-related response; it does
not write OTP. The four DAC phases apply the validated runtime values for
registers `0x0220`, `0x0236`, `0x0238`, and `0x023A`, and `CONFIG_90` sends the
validated 224-byte configuration.

The command-level conversation, including the phase names needed for protocol
review, is documented in the public
[real Goodix conversation appendix](docs/learning/appendix_real_goodix_conversation.md).
That appendix is descriptive; protected payloads and secrets remain outside the
repository.

### 6.3 Post-TLS preparation

After the TLS handshake, the driver drains the handshake boundary before
starting the post-handshake control and protected-data exchange. It then:

1. selects and validates the expected post-TLS controller state;
2. gathers the first two fresh FDT readings;
3. reads the returned threshold and classifies the first measured delta;
4. obtains a no-finger baseline image;
5. gathers a third reading and validates the second delta; and
6. arms finger detection.

The current post-TLS bootstrap is:

```text
A0 D4
→ A0 AF and typed AE controller state
→ A0 0x36 with current table → IRQ 0x0100 → first fresh reading
→ A0 0x50/NAV
→ A0 0x36 → IRQ 0x0100 → second fresh reading
→ post-TLS A0 0x82 → threshold and first-delta classification
→ A0 0x20 → B0/TLS no-finger baseline image
→ A0 0x36 → IRQ 0x0100 → third fresh reading
→ second-delta check
→ A0 0x32 arm
```

FDT preparation is part of each fresh action's trusted state. A threshold or
baseline from an uncertain epoch is not silently reused.

The lifecycle represents a missing persisted FDT seed explicitly. In that
mode, the first `0x36` carries an all-zero 12-byte table; it is not confused
with a supplied seed. Exactly three clean no-finger readings are allowed and
there is no automatic retry. Only after both measured deltas pass does the
lifecycle expose the learned 12-byte FDT table as a candidate for later local
state persistence. A reserved touch bit, a touch bit in the second or third
reading, malformed or duplicate frames, timeout, or temperature/drift
classification failure terminate the attempt and clear that candidate. The
decoded image baseline remains action-local and is never part
of the persistence interface. Host pairing activation uses the authenticated
12-byte table when present and represents an absent table as a zero seed. The
explicit missing-seed lifecycle is qualified on the target, so FDT initialization
needs no imported cache; each action learns its own table and the learned table
is not carried across actions.

### 6.4 FDT table derivation and arming

FDT state is fresh, action-local, and generation-scoped. Each accepted event
must belong to the active generation and have exactly six little-endian 16-bit
raw channel words. Reserved touch-flag bits outside the low six bits fail
closed. Let `R[i]` be raw channel word `i` and `T[i]` its touch bit:

| Boundary | Required event | Derived 12-byte table for channel `i` |
| --- | --- | --- |
| First baseline sample | Control `0x36`, IRQ `0x0100`, touch bits restricted to the six known channels | `table[2i] = 0x80`; `table[2i+1] = (R[i] >> 1) & 0xFF`; components `0x00` and `0xFF` are rejected |
| Baseline refresh (later samples) | Control `0x36`, IRQ `0x0100`, flags zero | `table[2i] = 0x80`; `table[2i+1] = (R[i] >> 1) & 0xFF`; components `0x00` and `0xFF` are rejected |
| IRQ0080 DOWN refresh | Control `0x32`, IRQ `0x0080`, flags restricted to `0x003F` (zero allowed) | `table[2i] = 0x80`; `table[2i+1] = (R[i] >> 1) & 0xFF`; components `0x00` and `0xFF` are rejected |
| Finger-down up-table | Control `0x32`, IRQ `0x0002`, at least one valid touch bit | `table[2i] = 0x80`; active channel: `table[2i+1] = (R[i] >> 1) + 0x1D`; inactive channel: `0x1B`; overflow is rejected |
| Release down-table | Control `0x34`, IRQ `0x0200`, flags zero | `table[2i] = 0x80`; `table[2i+1] = R[i] >> 1`; overflow is rejected |

The IRQ `0x0100` touch mask is relative, not an absolute contact detector: it
reports the channels whose fresh reading differs from the FDT reference in
effect. The first manual sample of a bootstrap is measured against the
host-supplied seed, so with an absent (zero) or stale reference that sample may
legitimately carry nonzero touch bits, up to all six; those bits alone do not
establish finger presence, and a zero mask there does not by itself establish
absence of contact. Each later sample is
measured against the table derived from the immediately preceding one, so a
touch bit in that position is a real disturbance and fails closed. Absence of
contact during the bootstrap is therefore carried by the bounded sample count,
the two delta gates against the returned threshold and the component filter,
never by the first mask. The same control and IRQ also carries a contact sample
with all six bits set during enrollment, which is why the mask is interpreted
per protocol context rather than as a single value.

The preparation sequence issues `0x36` and accepts IRQ `0x0100` readings to
learn/refresh the current table. Three fresh readings participate in the
current bootstrap; measured deltas are checked against the returned threshold
before the first arm. Command `0x32` arms finger-down detection with body prefix
`08 01`, the validated 12-byte current table (the fresh down-table on re-arm),
and the applicable little-endian timestamp. IRQ `0x0002` is the finger-down
boundary used before image acquisition; its raw words and touch mask also
produce the up-table later used by `0x34` in the release path.

For IRQ `0x0080`, the type-12 OEM host refreshes DOWN from the event's own raw
words and sends another `0x32` with that table and a newly sampled timestamp.
The OEM IRQ0080 branch does not locally require zero flags. Linux restricts
the flags to the six-bit mask `0x003F`, including zero, and rejects reserved
bits; these flags do not turn IRQ0080 into a finger-down event.
The Linux recovery accepts only a checksum-valid `0x32` event with a 16-byte
body and flags within that mask while waiting for the first VERIFY/IDENTIFY
contact or an enrollment IRQ0002. It validates all six components before
updating DOWN, preserves the current contact/stage, and requires OUT completion
followed by ACK32 before accepting IRQ0002. The timestamp keeps the existing Linux
monotonic-millisecond convention. At most two such events are accepted per
IRQ0002 wait; a valid contact resets the count. Invalid material fails closed.
This host sequence does not establish firmware acceptance, and the OEM's ACK
retransmission and invalid-material reset paths are not part of this recovery.

Enrollment also counts IRQ0080 events for which re-arm was successfully
prepared before the first primary B0 image was observed. This separate
`pre_contact_irq80_count` survives the per-wait counter reset at IRQ0002.
These events follow acquisition of the `0x20` / FDT_B0 background. They can
indicate a pre-contact disturbance but cannot establish finger presence or
background contamination. The [enrollment guard](#102-original-twelve-stage-enrollment-policy)
uses this count independently of the first baseline reading's touch mask.

In the ordinary contact path, the IRQ `0x0200` release event must yield a fresh
valid down-table before reuse.
Re-arm uses that table and the re-arm timestamp, never a stale table from
another generation. Submission is allowed only after the complete release tail
has reached the re-arm gate, libfprint is again awaiting a finger, a fresh
down-table is valid, and no re-arm has already been submitted. Failure of any
formula, phase, generation, flag, threshold, or lifecycle gate terminates the
action instead of silently reusing old FDT state.

For the repeated enrollment zero-mask alternative, an exact `0x36 / IRQ 0x0100`
with zero flags derives the DOWN table locally: each channel contributes
`0x80, R[i] >> 1`, with every shifted value constrained to 1–254. All six raw
words and the current stage relationship are checked before the temporary
12-byte table is committed atomically. There is no partial update, wrapping or
truncation. This stricter local rule does not change bootstrap or global FDT
acceptance. The resulting table and normal re-arm timestamp belong to this
contact; a passive late release cannot update a table already used by an
in-flight request.

### 6.5 Target enrollment image-choice semantics

The qualified OEM implementation maps PID5125 to project8 and chip `0x2504` to
sensor type12 (ChicagoHU). Its enrollment image-choice path preserves the
already preprocessed primary when the manual FDT sample has no active channels.
Optional command `0x20` requires more than five active channels, software
finger-down and an available retry slot on that target. Zero skips supplementary
acquisition, clears software finger-down, and leaves a later `0x32` conditional
on another request. These request-specific OEM rules are not a universal Linux
image-quality policy or proof of physical finger removal.

The image-choice option supports configuration overrides; its effective value
cannot be inferred from a USB trace alone. On chip `0x2504`, primary acquisition
bypasses a separate manual-sample path that would refine the UP table, while the
retry IRQ0100 path uses the DOWN-table helper. Skipping optional acquisition
therefore still requires the local DOWN-table derivation above.

The first `0x34` monitor is already armed when manual `0x36` runs. The OEM host
waits for manual-sample completion without draining the independent IRQ0200
notification, whose consumer can also conditionally refresh background data.
The Linux zero branch performs no such background refresh. OEM host control
flow establishes neither a firmware flush nor a guarantee about late release
bytes across contacts. Rockytkg's open-source 5125 research provided a
foundational implementation and description of A0/B0 command flow, FDT and
image capture, along with the earlier SIGFM integration. That upstream work
is not, by itself, differential evidence of this particular OEM late-release,
IRQ ordering or re-arm corner case; these stricter claims rely on the
separately reviewed evidence and local bounds described here.

## 7. Finger detection, capture, release, and cancellation

### 7.1 Capture command graphs

Once armed, a verify/identify acquisition follows this order. A0 remains the
control protocol; protected image data travels as TLS records in B0.

```text
IRQ 0x0002 (finger down)
→ A0 0x22 image request
→ B0/TLS complete image record
→ A0 0x34 release request
→ IRQ 0x0200 release notification
→ A0 0x20 plus B0/TLS post-release protected-data payload
→ A0 0x50/NAV transition
→ protocol STOP phase
→ independent USB backend drain
```

`STOP` is the clean protocol phase; backend drain is a separate required
predicate. Neither means that the fingerprint matched. Image processing starts
as soon as the image is delivered and can finish before or after device release,
so the driver waits for the host biometric result, protocol phase, and backend
drain required by that action before teardown or permitted reuse.

In the ordinary verify/identify path, finger-up is not reported to libfprint
until the complete release tail has been accepted. This prevents the user interface from inviting another contact while
the previous contact is still active at the protocol layer.

Enrollment uses a dedicated multi-contact graph. Every contact begins with
`IRQ 0x0002`, A0 `0x22` plus its acknowledgement, and a primary B0/TLS image.
The first contact then establishes its navigation/re-arm path:

```text
A0 0x34/ACK → IRQ 0x0200
→ A0 0x20/ACK → opaque auxiliary B0/TLS payload
→ A0 0x32/ACK
→ A0 0x50/ACK → NAV
→ A0 0x32/ACK → re-arm
```

Later contacts with nonzero IRQ0100 flags use the repeated/terminal path:

```text
A0 0x34/ACK
→ A0 0x36/ACK → IRQ 0x0100
→ A0 0x20/ACK → opaque auxiliary B0/TLS payload
→ A0 0x34/ACK → IRQ 0x0200
→ intermediate/retry: A0 0x32/ACK → re-arm
→ terminal: finish only after the template-stage decision and release are ready
```

Thus intermediate enrollment contacts do not enter the verify/identify STOP
path, and the terminal enrollment path does not invent a `0x50/NAV` tail. Stage
delivery in this ordinary path is deferred until the corresponding release
boundary is safe. The zero-mask alternative is described in
[Enrollment zero-mask recovery](#74-enrollment-zero-mask-recovery).

### 7.2 One acquisition per explicit verification attempt

Each explicit verify or identify attempt allows one physical acquisition.
Host matching and device release may finish in either order. On the ordinary
completion path the driver requires a successful host result (`MATCH` or
`NO_MATCH`), the complete release tail, protocol STOP and USB drain. It releases
the interface and closes the transport epoch during deactivation.

Either result permits a later explicit action under the same Claim. Transport
recovery never requests another image. The client stack and libfprint control
retry handling. The driver does not loop behind a single `VerifyStart`.

### 7.3 Cancellation

Cancellation fences the generation, invalidates pending results, cancels
host transfers and waits for callbacks and USB work to drain. A clean
cancellation of enrollment, verification or identification may allow
a later explicit action if the context was neither fenced nor poisoned and
there is no terminal error or independent processing or transport failure.

Abandoning the device between the `0xD1` submission and TLS handshake
completion is a known firmware hazard: on real APP12508 hardware the MCU
became unresponsive to `0xA2` and no Linux-side recovery (s2idle, usbreset,
xHCI port cycle, full poweroff, EC/RTC reset) restored it; booting the
Windows OEM driver did. On its ordinary cancellation paths — action cancel
and login close — the driver therefore defers the terminal fence instead
of abandoning that window:

- A cancellation (action cancel or login close) arriving while the
  handshake is in flight defers the terminal fence until the handshake
  reaches STOP, then completes the cancellation without starting post-TLS
  commands. A 2000 ms watchdog bounds the wait; on timeout, or on a
  protocol/TLS/USB error during the wait, the context fails closed
  (poisoned, same-Claim reopen denied).
- The login-prepare deadline extends once by the same 2000 ms while the
  handshake is in flight (total budget at most 12 s), then fails closed.
- Cancellation before `0xD1` or after STOP fences immediately; the quiet-IN
  synchronization and pre-TLS bootstrap tolerate interruption.

The window cannot be suppressed on process shutdown, USB unplug, when the
2000 ms watchdog itself expires, on a protocol/TLS/USB error during the
wait, or on the defensive non-login close path (unreachable with stock
libfprint/fprintd); in those cases the device may still wedge and the known
recovery is a Windows OEM driver boot. The bounded watchdog is a deliberate
trade-off to keep login/PAM latency bounded. Windows pairing material
is unaffected by the deferral: no persistent device writes are involved.

Cancellation does not require the ordinary verify/identify STOP or issue a
universal remote reset. The [new epoch](#6-device-initialization-and-secure-session-lifecycle)
must pass every preparation check. Recovery from arbitrary firmware or
power-loss states, including across suspend/resume, remains unproven.

### 7.4 Enrollment zero-mask recovery

A repeated enrollment contact can produce a valid `control=0x36 / IRQ=0x0100 /
flags=0x0000` after its primary B0 image has arrived. The production driver has
an explicit `ZERO_MASK_RECOVERY` transition for this case. It is enabled only
for ENROLL and requires all of the following:

- the graph expects the repeated-contact IRQ0100, after the first contact;
- exactly one primary is held for the current contact;
- no OUT is pending and no previous zero window remains open;
- frame, control, checksum and 16-byte body are valid; and
- all six shifted raw words are in 1–254, as specified in section 6.4.

The primary is preserved and delivered at most once through the normal
preprocessing, enrollment policy and template-processing path. Optional
image-choice `0x20`, auxiliary B0 and final auxiliary `0x34` are skipped. The
software finger-down state is cleared; a zero mask itself does not count as a
quality pass. An accepted sample advances at most one stage. Extraction/quality
failure keeps the existing terminal policy, while a poor-sample rejection can
produce a visible retry without advancing enrollment progress.

For a nonterminal zero, the graph waits for the ordinary host next-sample
request. A new `0x32` requires completed host evaluation, libfprint awaiting a
finger, the A0 handler unwound, a valid local DOWN table, remaining contact
budget, free OUT ownership and no cancellation/error/terminal fence. Permission
is consumed once per transition. There is no timer-based permission, hidden
retry or separate extra-contact loop.

A terminal zero can finish enrollment without `0x32` or waiting for IRQ0200.
Errors, including OUT32 failure with IN still pending, notify the context and
follow its terminal fence, cancellation and drain path. Old-generation or
post-fence callbacks cannot change state. If strict recovery is unavailable,
an exact valid zero retains a typed unusable-contact diagnosis and terminal
GENERAL error without additional acquisition. Malformed frames and incompatible
states remain protocol errors.

#### Bounded late-release handling

After a nonterminal zero enters primary processing, a host stale-release window
remains open until the first valid IRQ0002 after actual `0x32` completion and
ACK32. Within this window, one exact `control=0x34 / IRQ=0x0200 / flags=0`, with
valid checksum, body and bounded raw words, is consumed as the previous contact's
release. This exception also applies while host processing or OUT32 is pending
and after ACK32. It changes no FDT, sample, stage, retry or contact callback and
sends no command. A second such release fails closed. IRQ0002 before effective
32/ACK and malformed or incompatible events fail closed.

The first valid new IRQ0002 closes this window. Subsequent IRQ0200 is handled
only by the ordinary graph and fails in an incompatible slot. There is no
proved contact/request identifier in the wire event: an old release arriving in
the new contact's ordinary release slot can be indistinguishable from a current
release and can be accepted as current. The boundary is a bounded host rule,
not a firmware barrier. A timeout, silent interval, drained host queue or fresh
software generation does not resolve this ambiguity. Cross-action firmware
release separation is likewise not proved by memory/ownership isolation.

The normal libfprint progress/completion callbacks carry the result to fprintd
and KDE. An accepted zero sample continues the same enrollment without a
synthetic retry or error-status substitution. The diagnostic fallback uses
terminal GENERAL: stock fprintd maps it to `enroll-unknown-error` rather than
forwarding the detailed driver message. A terminal retry would be misleading
for the examined KDE consumer, which treats retry status as a request for
another scan despite the completion flag. Driver-specific causes belong in
metadata diagnostics, not fabricated UI success.

## 8. Image decoding and preprocessing

An accepted image-class TLS application plaintext contains one packed sensor
image. Bounds are fixed and checked before allocation or conversion.

| Representation | Size or shape | Validation |
| --- | --- | --- |
| Packed samples | 7,680 bytes | Exactly 5,120 12-bit samples |
| Image record | 7,684 bytes | Exactly 7,680 packed bytes plus a strict 4-byte record CRC |
| TLS application plaintext | 7,693 bytes | Image class/control, declared length, additive/no-check policy, exact outer structure, and no trailing data |
| Canonical raster | 80 × 64 unsigned 16-bit samples | Values constrained to 12-bit range |
| Biometric input | 80 × 64 unsigned 16-bit raster | The canonical raster and a separate no-finger background |

The decoder unpacks paired 12-bit values and transposes the sensor's wire order
into the canonical 80 × 64 raster. The image-specific `0x88` no-check marker
permits omission of the additive image-payload checksum, but the record
CRC32/MPEG-2 is always verified. That exception must not be interpreted as
accepting an unchecked record.

### 8.1 Native preprocessing and calibration

The canonical U16 raster is already oriented for the native biometric backend. No
second regroup, flip, rotation or empirical normalization is applied. The
12-byte FDT table is protocol state; it is not the 5,120-sample FDT_B0 image.

The adapter generates calibration with the original ChicagoHS `generate` API
from the current no-finger background. It validates dimensions, 12-bit values
and the action generation before accepting images. The background and derived
calibration stay fixed within that generation. For each enrollment sample,
verify capture or identify capture, the adapter initializes a fresh native
preprocessor from both and releases it after probe preparation. A gallery
comparison shares that single extracted probe across candidates.

The USB integration starts with unity gain and no persistent calibration
plane. Retaining temporal gain adaptation across samples can make later
features depend on earlier images. Starting each sample from the same
calibration conditions reduces this source of divergence between enrollment
and matching. The native enhancement, feature extraction, match thresholds
and twelve-stage enrollment policy are unchanged.
An 8-bit raster rendering is for libfprint image presentation only, not matching.

No Windows calibration file is required. Software acceptance of FDT_B0 does not
prove its physical equivalence to the SPI engine's T0/ImageBase acquisition.
Owned background, identity, sample and packed-template buffers are cleansed on
their implemented cleanup paths. The opaque upstream heap is released using its
original API; complete erasure of all internal allocations is not guaranteed.

## 9. Biometric features, templates, and matching

### 9.1 Native backend

The ChicagoHS computational engine is pinned to upstream revision
`010a665f54089a1632b1ab7be588b316ace934e2`. It provides calibration,
preprocessing, feature extraction, enrollment, Type 24 packing and matching.
The native selector threshold remains 207 and the match decision is `score > 0`.
No score tuning or alternate matcher is enabled. These constants
are algorithm behavior, not a calibrated FAR/FRR or liveness guarantee.

**Adaptive template learning (disabled).** The original Goodix Windows `AlgoChicago.dll`
contains `templateStudy`, a native routine for adapting enrolled fingerprint
templates after successful matches. The corresponding ChicagoHS implementation
is included in this project, but deliberately left inactive. Persisting adaptive
updates would require additional integration beyond Fedora's stock `fprintd`,
increasing complexity and maintenance costs without a demonstrated accuracy
benefit on the 27c6:5125. The driver therefore preserves enrolled templates
unchanged during authentication.

### 9.2 Sensor-bound FpPrint

The RAW FpPrint envelope identifies the USB 5125 biometric backend and format
version. It wraps the original Chicago print data with the SHA-256 of the full
64-byte OTP record. The original opaque 16-byte `sensor_id` is exactly A6 OTP bytes 0–15,
following the upstream interface convention. The production source is the
complete CRC-validated A6/CONFIG90 preflight, never a Windows file or
synthesized identifier. These opaque bytes span the CP and FT OTP CRC groups;
their per-field meaning and uniqueness are not decoded by this adapter. Neither the prefix nor the
complete-record binding proves universal physical uniqueness.
The additional full-record digest rejects different records sharing a prefix.

Parsing checks backend/version, variant type, identity and digest lengths,
current hardware binding, payload bounds, native magic/version/CRC and Type 24
structure. Incomplete templates with fewer than twelve retained subtemplates
are rejected. Dynamic calibration is not an immutable device identifier:
upstream compatibility intentionally does not require equality of its stored
digest with the next action's calibration. Learning is disabled and matching
does not modify stored print data. CRCs detect corruption, not authenticated
malicious replacement of a user's protected template database.

Historical `GSF1`/SIGFM and Milan prints have different backend identities and
are rejected. They are not converted, erased or overwritten by this driver.

## 10. Enrollment, verification, and identification

### 10.1 Action comparison

| Action | Candidate print set | Terminal behavior |
| --- | --- | --- |
| Enroll duplicate precheck | Existing compatible prints in the user's gallery | Identify match reports duplicate; clean no-match permits enrollment |
| Enroll | New finger | Twelve accepted policy stages; position/quality retry does not advance progress |
| Verify | One selected print | One acquisition, then match, no-match or error |
| Identify | User's gallery | One extracted probe, tested against compatible templates until a match or clean no-match |

Stock fprintd uses identify for `any` and duplicate checks. Template deletion is
stock host database management, not a command sent to the reader.

### 10.2 Original twelve-stage enrollment policy

When starting enrollment, keep the reader clear for about 2–3 seconds to
allow background acquisition. This precaution is separate from the Plasma
Login startup allowance in section 12.2 and imposes no protocol minimum.

On APP12508, [pre-contact IRQ0080 events](#64-fdt-table-derivation-and-arming)
have been [associated with enrollments that completed but failed to match](https://github.com/sorguido/goodix-27c6-5125/pull/62#issuecomment-7586723873).
In production USB enrollment, ChicagoHS checks for a nonzero pre-contact
count when the first primary image reaches the biometric pipeline. If set,
the driver aborts before preprocessing or admission, with no stage progress
or new template. It reports a general device error through libfprint. A scan
retry within the same action would retain the old background. A new enrollment
requires an explicit request and fresh background acquisition.

The native enrollment algorithm distinguishes accepted stages from retained
subtemplates and physical contacts. The unchanged policy can retain a contact while reporting a position
tip without advancing the stage. Its deferred/drop/restore behavior remains
native; accepted-stage count must reach exactly twelve before packing the final
print. The subtemplate count therefore need not equal the stage count.
Missing or malformed image/binding/template state is an error, not a fabricated
quality retry or a successful stage. No fixed-21 SIGFM or Milan admission tags
participate in this pipeline. All actions retain the transport release, drain,
cancellation and timeout machinery independently of matcher progress.

### 10.3 Match outcomes and retry ownership

The driver reports a biometric `MATCH`, clean `NO_MATCH`, or processing/device
error. It does not reinterpret a parser, TLS, template, or allocation failure as
a wrong finger.

Retry policy belongs to the client stack. In the installed Plasma Login PAM
entry, stock `pam_fprintd` is configured with `max-tries=3 timeout=30`. A clean
no-match may let PAM request another explicit attempt. An untouched-reader
timeout ends that PAM call with authentication information unavailable; it
should not be described as three automatic consecutive 30-second waits.

## 11. Templates, storage, and multi-user behavior

Host pairing state and biometric templates are different data classes:

| Data | Scope | Owner | Location | Removed by project removal? |
| --- | --- | --- | --- | --- |
| Host pairing state | System-wide, target-bound | Project runtime/root | `/var/lib/fprint/goodix-5125-state-v2/` | No |
| Biometric template | Per local username/finger | Fedora `fprintd` | `/var/lib/fprint/` | No |
| Raw image | One in-memory action | Driver process | Not intentionally persisted | Not applicable |

fprintd stores an FP3 print containing metadata and the native RAW envelope. The storage hierarchy is conceptually:

```text
/var/lib/fprint/<username>/<driver>/<device-id>/<finger-hex>
```

For this implementation the driver name is `goodix_27c6_5125_chicago`; the current
device identifier is `0`. fprintd checks driver/device compatibility when loading
a print. The final path component is fprintd's hexadecimal identifier for one of
the standard ten finger positions. The driver does not store templates on the
reader.

fprintd resolves the D-Bus caller's UID through the system account database.
Normal operations target that caller's username; acting on another username is
subject to fprintd/PolicyKit authorization. New local accounts do not require a
driver reinstall: their storage appears lazily when they enroll.

The project does not install an account-deletion hook. Renaming or deleting a
username does not automatically migrate or erase its template directory, and a
later reuse of the same username can encounter retained biometric state. Remove
enrollments through KDE or fprintd before deleting or renaming an account when
cleanup is required.

## 12. fprintd integration

Fedora's stock `fprintd` remains the system authority for fingerprint clients.
It is normally D-Bus activated, serializes ownership through its device claim,
maps clients to users, starts libfprint actions, reports status to PAM/KDE, and
stores the resulting templates.

The service unit remains Fedora-owned and its `ExecStart` remains
`/usr/libexec/fprintd`. The project installs only:

```text
/etc/systemd/system/fprintd.service.d/90-goodix-5125-runtime.conf
```

with the private library directory in `LD_LIBRARY_PATH`. The installer rejects
an unrecognized local service drop-in, an incompatible effective executable,
`LD_PRELOAD`, or a conflicting library environment rather than composing with
unknown authentication code. Fedora-packaged drop-ins under `/usr/lib` remain
eligible when the resulting service still satisfies those checks.

### 12.1 Claim and action lifetime

Stock fprintd manages the client's exclusive D-Bus `Claim`. It can keep the
libfprint device open across several explicit actions. For example, a clean
identify `NO_MATCH` during the duplicate check permits enrollment. A `MATCH`
reports a duplicate and ends that check without authorizing enrollment, but
does not prevent a later independent action.

Successful enrollment requires completion of the enrollment protocol, its
USB binding and the release tail, with no pending terminal completion. The
active state alone is insufficient. Enrollment has its own release sequence
without the verify/identify STOP.

After successful enrollment, clean cancellation or an eligible transient
failure, the driver finishes teardown on the next explicit request under the
same Claim. It requires no pending deactivation, a drained backend and inactive
pre-session synchronization. It then releases any remaining USB claim and
discards the old session before starting a
[fresh epoch](#6-device-initialization-and-secure-session-lifecycle).

### 12.2 Preparation latency

The device is not prepared during libfprint open and stock fprintd does not
prepare it before PAM starts a biometric action. The secure bootstrap, TLS, FDT,
and baseline work therefore occurs after the user selects fingerprint. Allow
roughly one second for preparation before placing the finger in Plasma Login;
this is a startup allowance, not a fixed protocol timing guarantee.

Removing that interval would require a consumer/daemon design that prepares the
reader earlier and safely transfers ownership of the prepared state. The current
release deliberately keeps stock fprintd and accepts the bounded startup cost.

The compiled driver contains a private prepared-login interface that can create
TLS/FDT/baseline state before an authentication action, attach the first verify
or identify action to it, and retain a clean drained session for at most three
explicit no-match attempts. Stock fprintd and the Fedora greeter do not call
that interface, so it is not part of the installed consumer path or current
qualification.

## 13. Authentication consumers

| Consumer | Integration | How fingerprint is selected | Password boundary |
| --- | --- | --- | --- |
| Plasma Login | Project PAM selector plus stock `pam_fprintd` | Submit an empty password field explicitly | A nonempty password immediately enters Fedora's vendor PAM chain |
| KScreenLocker | Stock Fedora PAM/authselect path | Current Fedora policy/UI | Password remains available |
| Ordinary sudo | Stock Fedora PAM/authselect path | May offer fingerprint before password | Untouched reader normally times out to password in about 30 seconds |
| PolicyKit/KDE agent | Stock Fedora PAM/authselect path | Current Fedora policy/UI | Password remains available |

### 13.1 Plasma Login selector

The supported Fedora Plasma Login stack is password-oriented, so the project owns a
small prefix at `/etc/pam.d/plasmalogin` and a module at
`/usr/local/lib64/goodix-plasma-login/pam_goodix_login_gate.so`.

```mermaid
flowchart TD
    Submit["Plasma Login submission"] --> Token{"Password field empty?"}
    Token -- No --> Reset["Reset project prefix state"]
    Token -- Yes --> Shape{"Current vendor PAM shape<br/>passes strict compatibility check?"}
    Shape -- No --> Reset
    Shape -- Yes --> SELinux["pam_selinux_permit.so"]
    SELinux -- PAM_IGNORE --> Finger["Stock pam_fprintd<br/>max-tries=3, timeout=30"]
    SELinux -- Any other result --> Reset
    Finger -- Match --> Account["Current Fedora account/session processing"]
    Finger -- No match, timeout, or error --> Reset
    Reset --> Vendor["Include current Fedora<br/>/usr/lib/pam.d/plasmalogin"]
    Vendor --> Password["Normal Fedora password result"]
```

The gate only selects a path. It never authenticates, opens the reader, spawns a
helper, copies a password, or persists/logs a password. Fingerprint routing is
enabled only if the installed Fedora vendor file and its included authentication
files have the expected compatible shape. On a future incompatible layout, the
gate fails safe to Fedora's password path. A failed fingerprint attempt grants
nothing; PAM continues through the current Fedora authentication include with
the token supplied by the greeter.

The prefix also calls `pam_selinux_permit.so`. Only its `PAM_IGNORE` result
continues to `pam_fprintd`; any other result skips fingerprint, resets the
project prefix state, and delegates to the current Fedora authentication stack.
The reset step never grants authentication.

Account, password, and session processing always include the current Fedora
vendor file. No frozen vendor PAM copy is installed. Removal deletes the
project-owned service file first, exposing Fedora's current configuration.

### 13.2 KScreenLocker, sudo, and PolicyKit

No project-specific configuration is installed for these consumers. They use
fingerprint only when the host's current Fedora authentication policy enables
`pam_fprintd`; the installer does not change authselect or global PAM files.

The supported Fedora configuration uses authselect `with-fingerprint` for
KScreenLocker, ordinary sudo and the KDE PolicyKit agent. Other sudo variants or
PolicyKit action/agent combinations are outside the stated support scope.
Password-encrypted KWallet is independent and may still ask for a password after
fingerprint login.

Because these consumers use Fedora's serial PAM stack, `pam_fprintd` may occupy
the authentication path until its fingerprint timeout expires before password
processing continues. A consumer with a shorter application-level authorization
timeout can therefore abandon the request before the password fallback is
reached. This is a timing interaction between the stock PAM/fprintd path and the
consumer; it is not a Goodix transport, matching, or secure-session failure.

For temporary password-only operation, `fprintd` can be suspended for the
current boot without changing PAM/authselect policy or removing driver state:

```bash
sudo systemctl mask --runtime --now fprintd.service
sudo systemctl unmask --runtime fprintd.service
```

The first command prevents stock fingerprint consumers from activating
`fprintd`; the second restores normal activation immediately and does not
require a reboot. Templates and host pairing state remain untouched. Because the
mask is runtime-only, a reboot also removes it automatically.

## 14. SELinux and host integration

SELinux remains Enforcing. Successful project installations and updates do
not install `goodix_5125_hugepage`; a recognized legacy module is removed.
The current runtime does not link OpenCV/oneTBB, which motivated the old huge-page probe
suppression. The legacy rule is only
`(dontaudit fprintd_t sysctl_vm_t (file (read)))`: it grants no read permission.
The driver adds no replacement `allow` or audit suppression policy.

The host pairing state directory needs no project file-context mapping. It lives
under `/var/lib/fprint/`, so the installer labels it with `restorecon` and then
requires the resulting context to be exactly
`system_u:object_r:fprintd_var_lib_t:s0`, the Fedora type `fprintd_t` may already
read. Existing compatibility material retains its separately managed labeling.

Migration and both removal commands recognize the legacy policy only when
`semodule -lfull` reports a single enabled CIL module named
`goodix_5125_hugepage` at priority 400 and its extracted CIL contains exactly the
legacy rule (apart from surrounding whitespace). Name and priority alone are
insufficient. Different content, priority, format, duplicate entries or an
extraction failure prevent policy removal; ambiguous policy is left untouched.
Recovery reports incomplete removal and retains its commands when verification
fails. Absence of the module is supported.

An update snapshots the verified legacy CIL before removing the previous
installation. If the update fails, rollback restores those bytes along with the
previous project software; a successful update never reinstalls the module.
Host pairing state and fingerprint templates are preserved. Removing the legacy
suppression restores normal Fedora audit visibility; offline checks do not
establish the absence of AVCs during real runtime operation.

The systemd service drop-in does **not** hide the sysctl path or weaken the
service sandbox. Its only current setting is the private runtime
`LD_LIBRARY_PATH`.

## 15. Build and runtime dependencies

### 15.1 Fedora packages

| Purpose | Packages |
| --- | --- |
| Optional source bootstrap | `git`, `python3` |
| Manager | `python3-pyside6`, `qt6-qtdeclarative`, `kf6-kirigami`, `polkit` |
| Build toolchain | `gcc`, `meson`, `ninja-build`, `pkgconf-pkg-config`, `binutils` |
| Development headers | `glib2-devel`, `libgusb-devel`, `libusb1-devel`, `openssl-devel`, `json-glib-devel`, `pam-devel` |
| Runtime/integration | `fprintd`, `fprintd-pam`, `policycoreutils-python-utils`, `binutils` |

The source builder runs as the invoking unprivileged user and accepts Fedora
44 or newer x86_64. The distributed RPM is built on Fedora 44 as the oldest
supported baseline; its `.fc44` suffix and package metadata identify that
baseline, not the running distribution. No fixed Fedora release dependency
is imposed. Later releases require compatible system dependencies and runtime
interfaces. It constructs a source inventory by content, so a source-only copy does
not depend on Git history. It builds the Goodix-enabled libfprint, selector, and
native validation helper; verifies ABI and stock-fprintd symbol resolution;
performs validation checks; and records relevant package versions and source
digests.

The RPM performs this build before distribution and declares runtime dependencies.
Goodix Manager applies the packaged payload without downloading sources or
requiring the build toolchain on the user machine.

### 15.2 Private and system libraries

The private runtime contains the built libfprint with the pinned native C
archive linked into it, source digests, notices and license texts. No separate
matcher shared object, Milan diagnostic, OpenCV or C++ runtime is required.

Fedora's `libgusb`, OpenSSL, GLib, PAM, and remaining system libraries continue
to resolve from system locations. The build verifies that `/usr/libexec/fprintd`
loads the intended private libfprint without unresolved symbols and that
non-production helper symbols are not exported.

The installed source/provenance records are content and package evidence, not a
claim of a byte-reproducible build or an exhaustive software bill of materials.

## 16. Installation, update, and rollback

The signed RPM and Goodix Manager are the user-facing entry point. RPM owns the
Manager, fixed helper and inactive compiled payload. Its transactions do not
activate or remove the runtime, modify PAM, or initialize pairing. The GUI stays
unprivileged; explicit Install/Apply Update actions use PolicyKit to invoke the
fixed root-owned helper, which verifies package integrity and delegates to
`deployment/install.py`. No source download or compilation occurs at activation.

`install.sh` remains the optional source entry point. It resolves its own source
directory, builds as the normal user and requests sudo for prerequisites and
application. Both paths share the privileged apply phase that revalidates host
state and replaces project-owned integration. No secret byte enters the clone
or build output, and neither installation path opens USB.

```mermaid
flowchart TD
    RPM["RPM package and inactive local payload"] --> Manager["Explicit Manager Install/Apply Update<br/>PolicyKit authorization"]
    Manager --> Preflight
    Source["Optional source installation"] --> Material
    Material["Privileged read-only host state check"] --> Packages["Fedora prerequisites"]
    Packages --> Build["Normal-user source build<br/>and validation checks"]
    Build --> Preflight["Privileged host and authentication preflight"]
    Preflight --> Existing["Revalidate host state<br/>and pairing directory"]
    Existing --> Lock["Exclusive lifecycle lock"]
    Lock --> Quiet["Temporarily inhibit and quiesce fprintd"]
    Quiet --> Recheck["Recheck host state and software"]
    Recheck --> Snapshot["Snapshot project-owned integration"]
    Snapshot --> Replace["If present, remove an existing<br/>valid project installation"]
    Replace --> Recovery["Install recovery tools<br/>and remove verified legacy SELinux suppression"]
    Recovery --> Native["Create or preserve the root-only<br/>host pairing state directory"]
    Native --> Deploy["Labels, runtime, selector,<br/>PAM entry last"]
    Deploy --> Verify["Verify receipts and stopped service"]
    Verify --> ReleaseSuccess["Restore verified<br/>activation-mask state"]
    ReleaseSuccess -- Success --> Done["Installation complete<br/>fprintd remains stopped"]
    ReleaseSuccess -- Failure --> Cleanup["Final cleanup incomplete<br/>installed state may remain; recovery retained"]
    Replace -- Body failure --> Rollback["Restore prior project state<br/>or report incomplete rollback"]
    Recovery -- Body failure --> Rollback
    Native -- Body failure --> Rollback
    Deploy -- Body failure --> Rollback
    Verify -- Body failure --> Rollback
    Rollback --> ReleaseFailure["Restore verified<br/>activation-mask state"]
    ReleaseFailure -- Success --> Failed["Installation failed"]
    ReleaseFailure -- Failure --> Cleanup
```

### 16.1 Preflight

Before project-owned integration mutation, the installer requires:

- Fedora 44 or newer on x86_64 with SELinux Enforcing;
- a trusted, package-owned Fedora Plasma Login PAM file;
- the stock fprintd unit and `/usr/libexec/fprintd` executable;
- the expected payload SONAME without private RPATH/RUNPATH, versioned
  libfprint symbols required by the host daemon, and successful `ldd -r`
  resolution to the staged payload without missing libraries or symbols;
- no unrecognized local fprintd drop-in or preload; and
- either no project library setting or exactly the expected project setting.

Host state handling is fixed:

1. The installer creates `/var/lib/fprint/goodix-5125-state-v2/` as root-owned
   mode `0700` when it is absent, labels it with `restorecon`, and verifies both
   the resulting permissions and the exact SELinux context.
2. An existing host pairing state directory is preserved unchanged. Install,
   update and reinstall never open USB, initialize pairing, or rewrite it.
3. The install receipt records the state root, so a later run distinguishes a
   prepared installation from an absent one without touching the reader.

The preliminary privileged check is read-only and repeats at apply time. Host
state metadata is revalidated under the lifecycle lock before replacement, and
failure rolls back the software transaction. No preserved directory is recreated
from a stale snapshot if it disappears during preparation.

The source installer's `--check` remains unprivileged and does not request sudo
or install packages.
The PAM selector
separately checks the exact vendor, `password-auth`, and `postlogin` shapes at
authentication time before it enables the fingerprint path.

### 16.2 Quiescence and activation inhibition

Install, update, and removal take an exclusive lifecycle lock. They temporarily
mask fprintd through a verified `/run/systemd/system/fprintd.service` link, reload
systemd, stop the service, and require all of these before replacing runtime
code:

```text
ActiveState=inactive
MainPID=0
LoadState=masked
```

A mask that predates the operation is preserved. A temporary mask created by the
operation is removed only after its inode and target still prove ownership.
Unknown ownership is retained and reported rather than deleted by assumption.

Installation and removal backends do not enumerate the reader, open USB, send commands, initiate
capture, or start any post-install biometric action, whether or not the reader is
connected. Stopping an already active daemon may allow that daemon to perform its
normal cleanup. The Manager detects reader presence from existing kernel sysfs
metadata without opening the USB device.

### 16.3 Installed paths

| Path | Owner and purpose |
| --- | --- |
| `/usr/bin/goodix-manager` | RPM-owned unprivileged GUI launcher |
| `/usr/lib/goodix-manager/` | RPM-owned GUI, backend and inactive payload |
| `/usr/libexec/goodix-manager-helper` | RPM-owned fixed PolicyKit entry point |
| `/usr/local/lib64/goodix-27c6-5125/` | Private libfprint/biometric runtime, links, notices, and receipts |
| `/etc/systemd/system/fprintd.service.d/90-goodix-5125-runtime.conf` | Private runtime environment for stock fprintd |
| `/var/lib/fprint/goodix-5125-state-v2/` | Preserved root-only crash-safe host pairing state |
| `/usr/local/lib64/goodix-plasma-login/` | PAM selector module and metadata |
| `/etc/pam.d/plasmalogin` | Project-owned opt-in prefix and includes of current Fedora PAM |
| `/usr/local/bin/goodix-uninstall` | Receipt-validating normal removal |
| `/usr/local/bin/goodix-force-remove` | Fixed-inventory emergency removal |
| `/usr/local/share/goodix-recovery/` | Recovery receipt and metadata |

Recovery commands are installed before riskier authentication integration. The
Plasma PAM entry is installed last, after runtime and removal paths are ready.
Successful installation leaves fprintd stopped; the next normal consumer causes
Fedora to activate it.

### 16.4 Update and state retention

An RPM update replaces the Manager and its local payload while leaving the
installed runtime unchanged. The Manager compares the verified runtime version
with the local payload and offers Apply Update only for a newer driver. A
packaging-only revision does not trigger a driver update. A missing historical
version field can be resolved from a verified source identity anchored to a
pinned build, without rewriting its receipt. Unknown versions or different
source identities at the same version without proven equivalence block local
updates, while public release discovery remains independent. The backend reports
`GOODIX_INSTALL_MODE` for the software transaction:

| Project software | Host pairing state | Mode |
| --- | --- | --- |
| Present and passing software preflight | Prepared or initially empty | `UPDATE` |
| Absent, including after normal or emergency removal | Prepared or initially empty | `FIRST_INSTALL` |

The mode label describes the software transaction only. A reinstall after removal
reuses the preserved host pairing state directory, so it does not re-pair the
reader and requires no external file.

A valid existing installation is removed and replaced transactionally while
fprintd is quiescent. Existing templates and the host pairing state directory are
never part of replacement: the reader identity is retained across the software
transaction and there is no implicit reader re-pairing.

The 3.0.0 engine change is an **in-place project-software upgrade**, not
coexistence of two active biometric engines. The installation and recovery
contracts recognize supported earlier SIGFM receipts, including those without
a `matcher` field, and use the same owned-software removal transaction before
installing the current driver runtime. Old OpenCV-dependent runtime components
are removed; stock Fedora fprintd/PAM and user-specific stored data remain.
Templates in the historical `GSF1`/SIGFM format cannot be used by the
current driver identity: users must enroll their desired fingers again.
The migration code is covered by offline simulated tests, but a real populated
2.x → 3.0.0 upgrade and failed-update rollback require separate
live qualification before release. A clean installation is not evidence of
that migration. The Manager exposes a direct upgrade for recognized, intact
legacy software through this same transaction and retains ordinary verified removal.

Neither the Manager nor its payload needs a source clone. For optional source
installation, the clone may be removed afterwards; runtime and standalone
removal commands are independent of it.

### 16.5 Rollback boundary

Before replacement, the installer snapshots project-owned software and records
the SELinux label state and whether the SELinux module was already present. On
a failure inside the replacement body it attempts to restore the previous
project runtime, integration, labels, and prior module presence. Recovery tools
are retained where possible if rollback is incomplete.

Releasing the temporary activation mask is the final lifecycle step. A failure
there occurs outside the replacement body's rollback handler: it reports final
cleanup as incomplete and retains recovery commands, even if project software
was already installed. That outcome is not an installation success.

Rollback is not a host snapshot. It does not remove Fedora packages installed
earlier by the package manager, undo unrelated host changes, or delete preserved
host pairing state. A missing final success marker or an
`incomplete rollback` result is failure and requires recovery.

Transaction rollback after a failed upgrade is distinct from a deliberate
**downgrade** to SIGFM. Once the current driver is installed successfully, returning
to a historical SIGFM implementation requires the project remover, password
recovery check and a separate checkout at a pinned old release such as
[`v2.2.1`](https://github.com/sorguido/goodix-27c6-5125/tree/v2.2.1).
It must not use the canonical `main` branch after the 3.0.0 merge.
The older installer is not promised to recognize the current runtime;
removal must precede an optional downgrade. Protected host state and
historical template files are preserved by project removal, but reuse is
conditional on their compatibility with the selected old matcher.

## 17. Removal and emergency recovery

Goodix Manager's Remove action delegates to the ordinary receipt-validating
removal path and leaves the Manager package installed. Removing only the RPM
leaves an activated runtime and its independently copied recovery CLI in place.
RPM owns none of the active `/usr/local` runtime or recovery files and runs no
uninstall scriptlet to remove them.

Two standalone commands are installed because the safe choice depends on the
integrity of the project installation.

| Property | `goodix-uninstall` | `goodix-force-remove` |
| --- | --- | --- |
| Intended use | Healthy installation from a working desktop | Partial, damaged, or login-blocking project state |
| Receipts and hashes | Required and validated | Not required |
| Inventory | Recorded project ownership, links, and expected files | Fixed narrow list of project paths |
| Missing/partial files | Refuses unexplained drift | Tolerates absence and continues safely |
| Clone/build directory needed | No | No |
| Fedora vendor PAM shape needed | No | No |
| Data preservation | Host pairing state and templates preserved | Host pairing state and templates preserved |

Both use the same safety order:

1. remove the project Plasma Login entry;
2. remove the fprintd runtime drop-in and reload service configuration;
3. inhibit activation and prove fprintd quiescent;
4. remove the project SELinux module;
5. remove the selector and owned SELinux label effect;
6. remove the private runtime only when quiescence is proven; and
7. remove recovery commands last, only after complete success.

If activation inhibition or service quiescence cannot be proven, the private
fprintd runtime that an old daemon might still have loaded is retained and the
operation reports failure. SELinux labels are likewise not changed under an
uncertain live runtime. A pre-existing service mask is never claimed as
project-owned.

Both commands preserve:

- `/var/lib/fprint/goodix-5125-state-v2/` and its host pairing state;
- `/var/lib/fprint/` and enrolled templates;
- the public clone;
- firmware, factory data, the reader's current pairing, and other persistent
  reader state; neither command writes to the reader.

Removal reapplies current Fedora labels to any project-owned file-context mapping
without reading or changing file contents, and leaves unrelated SELinux rules
untouched. Restart after successful
removal so no old login or authentication process retains project code.

Removal exposes the current Fedora configuration. It does not replay a saved PAM
snapshot or repair an independently broken password stack. Emergency use still
requires a working console and administrative password; follow
[Uninstall and emergency recovery](docs/UNINSTALL.md) exactly.

## 18. Factory preservation, security, and privacy

### 18.1 Factory-preserving command boundary

Supported operation uses only allowlisted reads and commands treated by the
implementation as session/runtime operations needed for initialization and
capture. It excludes:

- firmware flashing or in-application programming;
- application clearing or replacement;
- OTP or factory-data writes;
- factory key replacement or provisioning;
- persistent VID:PID or mode changes; and
- unknown command families used as speculative recovery.

The one qualified exception is the host-pairing write defined in
[Host pairing state and secure transport](#5-host-pairing-state-and-secure-transport).
The driver may generate one local PSK and record it with exactly one logical
`E0`, preserving the reader's current `BB010002` byte-for-byte and proving the
result by readback and TLS. There is no automatic `E0` retry, ordinary same-OS
reopens write nothing, and the Linux PSK is never shared with or exported to
another operating system.

Failure at an unknown phase stops the action. The driver does not try arbitrary
reset/write sequences in the hope of recovering.

This is a code and protocol design property, not proof from an exhaustive
factory-state readback. Successful Linux use does not establish Windows
interoperability beyond the qualified bounded ping-pong, or absolute non-mutation
under every device failure.

### 18.2 Secret and biometric handling

The Linux pairing PSK and its authenticated receipt are the only secret the
project persists. They live in the two crash-safe generations under the root-only
`/var/lib/fprint/goodix-5125-state-v2/`, are never printed by the normal tools,
and never enter the repository, the clone or build output. Selected project
buffers—including the PSK transfer buffers and specific normalization wrapper
buffers—are explicitly cleared at their lifetime boundary. This is not a claim
that every project-owned image or feature allocation is overwritten before
release.

Raw images are processed in memory and are not intentionally persisted.
Templates are sensitive derivative biometric data stored by fprintd; they are
not reversible promises of anonymity and must be protected and deleted through
normal biometric management when no longer needed.

The project cannot guarantee erasure of copies made inside third-party library
allocators, kernel buffers, crash dumps, or external diagnostic tooling. Do not
enable indiscriminate debug capture on a production account.

Normal-level journal messages can contain biometric-derived metadata such as
keypoint counts and per-template-sample match scores/outcomes. They do not
intentionally contain raw images or serialized templates, but journal exports
should still be treated as sensitive and redacted to the minimum needed for a
report.

### 18.3 Authentication safety boundary

A fingerprint result is only one input to Fedora authentication policy. The
driver never grants a login itself. PAM account/session checks, D-Bus/PolicyKit
authorization, and password recovery remain Fedora responsibilities.

Password access must be kept working before installation and during updates.
The selector is designed so a nonempty Plasma Login password reaches Fedora's
current vendor path without a forced fingerprint wait. Other consumers can
offer fingerprint first according to stock Fedora policy, so an untouched
reader may have to time out before password entry.

See [Security and privacy](docs/SECURITY.md) for reporting rules and the concise
threat boundary.

## 19. Qualification and known limitations

Contributors reported successful ChicagoHS enrollment and matching on two
distinct APP12508 readers, one on [Fedora GNOME](https://github.com/sorguido/goodix-27c6-5125/pull/61)
and one on [CachyOS with niri](https://github.com/sorguido/goodix-27c6-5125/pull/61#issuecomment-7588254816).
Both used per-sample preprocessing and the updated transport lifecycle.
The [maintainer](https://github.com/sorguido/goodix-27c6-5125/pull/61#issuecomment-7648440741)
observed no regression with the same combination on APP12509 under Fedora KDE.
These observations do not isolate the effect of either change or establish
that all APP12508 recognition failures have the same cause.

| Limitation | Consequence |
| --- | --- |
| Two recognized applications; one Fedora-qualified APP12509 reader | APP12508 has contributor hardware evidence, not the full Fedora qualification. No compatibility claim for other Goodix devices, unlisted firmware, distributions, desktops, architectures, or multiple readers |
| Local-account qualification only | Network/LDAP/AD account behavior is not established |
| No FAR/FRR study | Initial genuine and different-finger results were favorable, but the sample is too small to measure FAR/FRR. Selector 207 and score > 0 are not biometric security calibration |
| Unknown physical DPI/orientation/polarity | Do not label captures 500 DPI or promise a natural-facing or calibrated-polarity raster |
| One host-pairing write | The first qualifying fingerprint action may perform exactly one logical `E0`, and a Windows pairing replacement causes one qualified restore write. Same-OS reopens write nothing. Recovery from an interrupted post-`E0`/pre-ACTIVE transaction is offline-qualified only |
| Secure preparation starts with the action | Allow roughly one second after Plasma fingerprint selection before contact |
| Stock policy controls most consumers | Altered authselect/PAM may not offer fingerprints; the installer does not rewrite global policy |
| Serial fingerprint-first PAM timing | Stock consumers can wait for the fingerprint timeout before password fallback; a consumer with a shorter application timeout may abandon the request first. Runtime masking of `fprintd.service` provides temporary password-only operation without uninstalling the driver or changing PAM |
| PAM layout evolves | Future Fedora changes may cause the Plasma selector to fall back to password until reviewed |
| KWallet is separate | A password-encrypted wallet may prompt after fingerprint login |
| Account cleanup is not automated | Username rename/delete/reuse requires deliberate template management |
| Hotplug and physical removal | Disconnect/reconnect during an action or lifecycle operation is not qualified |
| Concurrency beyond stock serialization | Competing low-level clients or bypass of fprintd's claim model is not qualified |
| Late IRQ0200 after zero-mask recovery | One release before the valid new IRQ2 is consumed passively; same-byte stale/current release in a later compatible slot is not distinguishable (section 7.4) |
| Fault/stale-traffic boundary | Process crashes, injected faults, and exhaustive late-byte or cross-generation behavior are outside the qualified scope |
| No legacy SELinux audit suppression | The driver installs no `goodix_5125_hugepage` `dontaudit` policy; a verified legacy module is removed. The remaining SELinux behavior still requires real-world fault/audit review |
| Factory/Windows boundary | The operator reported a successful bounded Windows/Linux ping-pong with the current driver on one reader, following an earlier SIGFM baseline. The exact E0/readback/TLS trace has not been independently audited for this sequence; there is no exhaustive factory-state readback or guarantee across other devices, firmware revisions, power-loss scenarios, or OS updates |

See [Validation scope and known limitations](docs/VALIDATION.md) for the bounded
operator-supervised VM and physical-reader results and the remaining release
support limits. The protocol limits in this manual apply independently of a
successful installation or authentication attempt.

## 20. Troubleshooting and diagnostic principles

Diagnose by ownership layer. A successful build does not prove USB; a successful
USB action does not prove PAM; and a working password does not prove biometric
matching.

| Symptom | First boundary to inspect | Safe evidence |
| --- | --- | --- |
| Reader absent | USB identity/hardware | `lsusb -d 27c6:5125` (from `usbutils`) and non-secret kernel messages |
| Service fails before opening reader | Runtime linking/systemd | `systemctl status fprintd`, service journal, exact loader error |
| Host pairing state rejected | State integrity or target binding | Exact state/validator error and non-secret metadata, never secret contents |
| TLS/bootstrap failure | Target binding or protocol phase | Exact phase/error name with protected bytes redacted |
| Capture but processing error | Image bounds/preprocessing/template parser | Error class and action, never image/template data |
| Enrollment A0 mismatch after accepted contacts | Expected enrollment event and contextual FDT flags | Exact mismatch, contact/stage counters and cleanup state; see section 20.3 |
| Clean no-match | Biometric result | Authentication-attempt context and enrolled finger label; do not recast as transport failure |
| Plasma password works, fingerprint path does not | Empty-field selection, PAM compatibility, preparation timing | Whether input was empty and the first non-secret PAM/fprintd error |
| Other consumers omit fingerprint | Fedora authselect/PAM policy | Current host policy; no manual project workaround |
| Removal refuses drift | Receipt/ownership protection | Use the exact reported path; choose documented emergency removal only when needed |

### 20.1 Safe operating rules

- Stop at the first meaningful error and preserve its exact non-secret text.
- Treat a missing final success marker or an incomplete rollback as failure.
- Do not disable SELinux, bypass a preflight check, hide/disconnect the reader,
  edit Fedora PAM manually, or delete host pairing state or templates as a diagnostic shortcut.
- Do not run KDE enrollment, `fprintd-enroll`, and verification clients
  concurrently; fprintd intentionally serializes its device claim.
- After a cancellation or transport error, leave recovery to fprintd and the
  driver. Never issue USB resets or replay commands manually.
- Use `goodix-uninstall` for intact state and `goodix-force-remove` for a partial
  or damaged project installation.
- Keep a working password available throughout install and removal; these host
  operations do not access the reader.

### 20.2 What to report

Include the Fedora version, kernel version, USB identity, reader application if
known, project revision, exact command or consumer, action being performed,
first non-secret error, and whether password/desktop access still works.

Do **not** share the host pairing state directory, its receipts, configuration
payload, raw USB captures, fingerprint images, templates, core dumps containing
them, or unredacted secret-bearing logs.

### 20.3 A0 and enrollment recovery diagnostics

Enrollment mismatch diagnostics identify the expected event, observed control,
classified IRQ/flags and contextual flag policy, with contact/stage counts.
`pending_primary` is an accounting indicator: observed primary samples exceed
completed plus retry stages. It is not direct buffer inspection. At the repeated
IRQ0100 slot it identifies a primary not yet delivered; earlier keypoint counts
describe earlier samples and do not establish this sample's quality.

The `unexpected post-TLS A0 frame or state` error instead reports the
preparation/capture phase, expected event, control, body length, classified
IRQ/flags, ACK state, FDT reading count, baseline readiness and rejection.
Only `0x32`, `0x34` and `0x36` with exact IRQ body shape are classified as IRQs;
opaque AE controller-state bytes are not printed as IRQ data. A zero bootstrap
mask can still fail material or delta checks. Without phase and rejected-frame
metadata, a generic A0 error does not establish a common cause across these paths.

`GOODIX_ZERO_MASK_RECOVERY` records primary preservation, omitted optional
commands, re-arm and passive late-release counts. Its closed-record totals are
cumulative within the action and must be correlated with individual sample
records. The general epoch audit's `enroll_rearm32` also includes ordinary
contacts, whereas `rejected` counts rejected actions, not frames or poor images.
`enroll_contacts`, `enroll_stages` and `enroll_retry_scans` count acquired primary
images, completed stages and retry stages respectively. After client Release,
`outstanding=0`, `drained=1`, `context_closed=1` and `persistent=0` report host
cleanup and command-family accounting. These records contain no raw FDT/image/
template/material bytes and are not an independent USB trace or exhaustive
factory-state readback.

## 21. Developer invariants, licensing, and references

### 21.1 Invariants for changes

A change to the driver, builder, or integration should preserve all of these
boundaries unless it explicitly redesigns and requalifies them:

1. exact USB/application targeting and fail-closed target/pairing binding;
2. no firmware, OTP, key, factory-data, or persistent-mode writes;
3. one owner for bulk-IN routing and strict A0/B0 phase validation;
4. TLS 1.2 PSK with reader as client and host as server;
5. bounded 80 × 64 image parsing with record CRC verification;
6. generation-bound no-finger background and calibration with fresh native
   preprocessing per acquisition;
7. strict biometric-envelope parsing, current OTP binding and sensitive template handling;
8. one acquisition per explicit verify/identify action;
9. original twelve-stage enrollment with unchanged retry/defer policy;
10. generation fencing and host drain before a fresh epoch, STOP for ordinary
    verify/identify completion, and fail-closed handling outside the permitted
    recovery paths;
11. stock fprintd/PAM/KDE ownership and working password fallback;
12. service quiescence before runtime replacement or removal;
13. preservation of host pairing state and fprintd templates; and
14. no expansion of qualification claims without matching evidence.

Changes must preserve the invariants above and remain within the qualification
boundary defined in [Validation scope and known limitations](docs/VALIDATION.md).
Expanding that boundary requires corresponding technical evidence.

### 21.2 Licensing and provenance

Licensing is per file. The combined Goodix-enabled libfprint is conveyed under
GPL-3.0-or-later because it combines components with compatible but distinct
licenses, including GPL-2.0-or-later CONFIG90 derivation and Apache-2.0-linked code.
Individual source files retain their own SPDX declarations.

The ChicagoHS compute sources preserve upstream LGPL-2.1-or-later headers,
notices and per-file hashes. The CONFIG90 derivation retains its Rockytkg
provenance. Fedora's libfprint 1.94.100 source and package provenance remain in
the public reference tree. Source digests, package versions and license texts
record the produced runtime's provenance, without claiming a complete SBOM.

Use these public references for further detail:

- [Installation](docs/INSTALLATION.md)
- [Removal and emergency recovery](docs/UNINSTALL.md)
- [Security and privacy](docs/SECURITY.md)
- [Validation and limitations](docs/VALIDATION.md)
- [Licensing and provenance](docs/LICENSING_AND_PROVENANCE.md)
- [External references](docs/REFERENCES.md)
- [Build and validation checks](production/README.md)
- [Driver source overview](libfprint-driver/README.md)
- [Learning guide](docs/learning/README.md)

The source itself remains the final authority for exact parser bounds and state
transitions. When this manual and the current implementation differ, treat that
as a documentation defect to resolve—not permission to weaken a runtime check.
