<!-- ai-plan-issue: 1 -->
# Plan: instance intercommunication (outside-in check between your own Macs)

Issue: #1. Revised after the owner's answers (see Decisions). Nothing here is implemented yet.

## Goal

Tessu instances that run under the same Apple ID, in different places, find each other with no setup. Each
instance can then look at another location **from the outside**: instance A connects to the public IP of
instance B's site (with B's consent) and reports which of a fixed list of ports answer from the Internet.
Results are shown on a new **Locations** screen, together with each location's score. Tessu alerts when
another location gets worse.

Not goals: scanning another site's LAN (impossible, there is no tunnel into it), sharing device lists, SSIDs or
anything beyond the score and the probe data, and any non-iCloud fallback or relay.

## What new information does the outside-in probe give?

Today every check runs from inside the LAN (`Sources/TessuCore/Ports.swift` `probeGateway` connects to the
gateway's LAN address; `Upnp.status` only *lists* mappings). The probe adds what the LAN view cannot know:

| Question | Today | With outside-in |
|---|---|---|
| Are router admin, Telnet, SSH or TR-069 (7547) reachable **from the Internet**? | "Open on the LAN side"; remote reachability is inferred | Measured from another network: open / closed / filtered |
| Is a UPnP or manual forward really exposed? | Mapping is listed, reachability unknown | Confirmed exposed, or blocked (for example by the ISP) |
| Is inbound traffic blocked as expected? | Unknown | "Nothing answered from outside" becomes evidence |
| Is the site behind CGNAT or an ISP that filters inbound? | Not detectable | Hint only: LAN side shows open ports, outside shows all filtered |

Limits that the UI and docs must state plainly (CONTRIBUTING rule 1, "unknown, not fine"):
- TCP connect only. No UDP, no IPv6, only the fixed port list.
- `filtered` cannot tell "firewall drops it" from "nobody listens"; A's own ISP may also filter outbound ports.
- The probe sees only the public IP that B published. Behind a VPN or CGNAT it may not be the router.
- A result is a snapshot with a time (`probedAt`). It is never shown as current after it expires.
- Answer to the owner's question "will it give new information?": yes, but only the TCP exposure of the
  router's public address, from one vantage point. It does not replace the LAN scan.

## Context (what the code does today)

- `Package.swift`: targets `TessuCore` (engine, no UI), `Tessu` (SwiftUI), `tessu-smoke`, `TessuCoreTests`; macOS 14+.
- `Sources/TessuCore/Ports.swift`: `Ports.gatewayPorts` (fixed list) and `Ports.probe(host:port:)`, a non-blocking TCP
  connect returning open/closed/filtered. It accepts only a literal IPv4 (`inet_pton`), so it is reusable as is.
- `Sources/TessuCore/NetUtil.swift`: `isIPv4`, `isPrivateIPv4` (RFC 1918 + link-local only: **no CGNAT, no other
  reserved ranges**), `isLoopback`.
- `Sources/TessuCore/Overview.swift`: `publicIp()` via `api.ipify.org`. `ScanReport` (`Models.swift`) is `Codable`
  with `score`, `checks`, `upnpMappings`, `openPorts`.
- `PromptSystem.swift` `maskPublicIp` and `PromptBuilder` are the whitelist pattern; `Keystore.swift` is the
  Keychain pattern (with an in-memory mode for tests).
- App: `Sources/Tessu/Screen.swift` + `RootView.swift` (sidebar screens), `Preferences.swift` (UserDefaults),
  `AppState.swift`, `WatchMode.swift` + `WatchDiff.swift` (alerts today are lines in the agent log; there is no
  `UserNotifications` use in `Sources`).
- `Resources/Tessu.entitlements`: only the location entitlement; hardened runtime, no sandbox.
  `scripts/package.sh`: ad-hoc signed by default; build-time injection of values from env or `.release.env`.
- `README.md` Privacy, `SECURITY.md` and `CONTRIBUTING.md` rule 3 promise that nothing leaves the Mac except
  the listed hosts. Syncing through the user's own iCloud is a new data path, so these must change.

## Approach

**Transport: iCloud Key-Value Store** (`NSUbiquitousKeyValueStore`: 1 MB total, no schema, change notification).
Records stay below 2 KB, so CloudKit is not needed (assumption). Bonjour does not work across sites. Revisit
CloudKit only if history is wanted later.

**Data**: one JSON value per install under `peer.<installID>`, written only by its owner (no write conflicts):
- `schema`, `installID`, `publicKey` (Curve25519 signing; private key in the Keychain), `label` (user-chosen, default
  "Location N", never the computer name), `appVersion`, `updatedAt`.
- `score` (from the latest `ScanReport`), `publicIp` (full IPv4, only here, see Risks), `ipObservedAt`.
- `probeConsent`: optional `{ nonce, expiresAt }`, set by B when its user asks "Check from outside".
- `probeResults`: `targetInstallID -> { nonce, targetIp, probedAt, ports: [port: open|closed|filtered] }`, written by A about B.
- The value is signed by the install key. Readers ignore bad signatures, show "update Tessu" for unknown schemas,
  and hide records older than 30 days (the owner prunes its own).

**Flow** (B asks, A answers; expect seconds to minutes of sync delay):
1. B's user presses "Check from outside". B publishes `probeConsent` with a fresh nonce, expiry 15 min (assumption:
   longer than a few minutes because KVS sync is not instant).
2. A (feature on, B approved) sees a valid consent from a pinned peer, validates the target, probes the fixed port
   list and writes the signed result into its own record.
3. B shows the result for its nonce on the Locations screen; the consent is cleared.

**Probe safety rules** (in `TessuCore`, each with a test):
- Target IP comes only from B's signed record and must equal its `publicIp`. It must be a **public** IPv4: reject
  0/8, 10/8, 100.64/10 (CGNAT), 127/8, 169.254/16, 172.16/12, 192.0.0/24, 192.0.2/24, 192.168/16, 198.18/15,
  198.51.100/24, 203.0.113/24, 224/4, 240/4. If A's own public IP equals the target: skip with "same location".
- Ports come from the fixed list in code (`Ports.gatewayPorts`), never from a record. TCP connect then close; no
  payload, no logins. Nonce is single use; at most one probe per target per 10 minutes; expiry checked locally.
- Peer approval (assumption, recommended): the first time a new `installID` appears, each Mac asks "Allow
  'Location 2' (fingerprint ab12-cd34)?" and pins its key. Without it a signature adds nothing, because any
  process with the Apple ID can register a new key.

**Alerts** (owner: yes): extend `WatchSnapshot`/`WatchDiff` with peers: another location's score dropped (same
sensitivity rules), a peer went stale, or an outside probe found a port open that was not open before. Show a
badge on the Locations sidebar item. Watch changes are sent to the AI agent, so peer lines there must be generic
("another location", numbers only; no label, no IP) and need tests in the style of `PromptPrivacyTests`.

**UI**: new `Screen.locations` ("Locations") with `LocationsView`: this Mac and each peer (label, score, last
updated, latest outside result with plain-language evidence per open port), "Check from outside", approve and
forget peer, a toggle (default **off**), a label field, and a preview of exactly what is published (like the AI
prompt preview). Without the iCloud entitlement the screen says "Needs a signed build with iCloud" and the toggle
is disabled.

## Steps

1. Docs first: README Privacy, SECURITY.md (scope and design rules), CONTRIBUTING rule 3. Wording for "no
   accounts" (owner: yes, with caveat): "Tessu has no accounts of its own. If you switch on Locations, a small
   record (a label, the score, your public IP and probe results) is stored in your own iCloud and synced between
   your Macs by Apple. It is off by default and can be removed with 'Forget this location'."
2. `ProbeTarget` + `NetUtil` public-routable helper with the full range table and tests.
3. `PeerRecord` with the single whitelisting builder, tolerant decode, schema versioning, privacy tests.
4. `PeerIdentity` + signing + peer approval/pinning; Keychain storage mirroring `Keystore` (in-memory mode for
   tests); detect clone/restore (key missing or not matching `installID` -> regenerate).
5. `PeerStore` protocol, `InMemoryPeerStore`, `UnavailablePeerStore`, stale/prune/merge logic; then
   `ICloudPeerStore` with availability states (no entitlement, signed out, iCloud Drive off, account changed) and at
   most one write per scan or user action (KVS is rate limited).
6. `OutsideProbe` (validate request, nonce/expiry/rate limit, probe, sign result). Tests use a loopback listener
   through an injectable "is allowed" hook so CI never touches the Internet.
7. App wiring: `Preferences` (`locationsEnabled` default off, `peerLabel`), `AppState`, `LocationsView`,
   `Screen.locations`, Watch alerts and badge, `tessu-smoke peers`.
8. Packaging: optional `PROVISIONING_PROFILE` input in `scripts/package.sh`, embedded as
   `Contents/embedded.provisionprofile`; team and application identifier read from the profile (`security cms -D -i`)
   and filled into an entitlements template, so no team or container ID is committed and forks never share the
   author's container. Without a profile the build is exactly as today. Verify with
   `codesign -d --entitlements :-` and by launching the packaged app.
9. Manual two-Mac test (below), then screenshots.

## Affected files/modules

- New, `Sources/TessuCore/Peers/`: `PeerRecord.swift`, `PeerIdentity.swift`, `PeerSigning.swift`, `PeerStore.swift`,
  `ICloudPeerStore.swift`, `ProbeTarget.swift`, `OutsideProbe.swift`.
- Changed: `NetUtil.swift`, `Sources/Tessu/Screen.swift`, `RootView.swift`, `Preferences.swift`, `AppState.swift`,
  `WatchDiff.swift`, `Sources/TessuSmoke/main.swift`, `scripts/package.sh`, `.github/workflows/build.yml` (comment only;
  CI stays unsigned), `README.md`, `SECURITY.md`, `CONTRIBUTING.md`.
- New: `Sources/Tessu/LocationsView.swift`, `Resources/Tessu.icloud.entitlements.template`;
  `Resources/Tessu.entitlements` stays unchanged so unsigned builds are unaffected.
- Tests in `Tests/TessuCoreTests/`: `PeerRecordTests`, `PeerPrivacyTests`, `PeerSigningTests`, `ProbeTargetTests`,
  `OutsideProbeTests`, `PeerStoreTests`.
- Delete `docs/plans/1-instance-intercommunication/` in the implementing PR.

## Edge cases

- Not signed in to iCloud, iCloud Drive off, entitlement missing, account switched: clear message, no crash, no write.
- Several Macs on one site: same public IP -> one location, no self-probe.
- B or A offline or asleep: consent expires unanswered -> "no answer"; old results never shown as current.
- Dynamic IP, VPN, CGNAT, IPv6-only: label the IP source; refuse CGNAT/private targets; IPv6 shown as "not checked".
- A's own network blocks outbound ports: results show `filtered`; the UI says the answer depends on A's network.
- Replay of an old consent or result: nonce single use, bound to target IP and expiry.
- Cloned Mac or restored backup (duplicate `installID`); two installs with the same label; newer schema.
- Different Apple IDs and Family Sharing are out of scope (KVS is per Apple ID).

## Test strategy

- Unit tests as listed, all with `InMemoryPeerStore` and an in-memory identity, so `swift build && swift test`
  stays green on unsigned CI. Probe tests use a loopback listener only.
- Privacy: build a record from a `PrivacyFixture`-style scan (SSID, hostname, MACs, LAN IPs) and assert none of it
  appears in the serialized record or in the Watch text that goes to the AI.
- Safety: forged signature, expired or reused nonce, target different from the record's IP, private/CGNAT/loopback
  targets and ports outside the fixed list are all refused.
- Manual: two Macs, different networks, one Apple ID: toggle on, approve peer, "Check from outside", result within
  minutes; open a test port on the router and see it flagged; toggle off removes the record; unsigned build shows
  the right message; the packaged signed `.app` launches and has the entitlements.

## Risks

- **Signing**: iCloud KVS is a restricted entitlement (Developer Program team, App ID with iCloud, embedded
  provisioning profile). A wrong entitlement can stop the app launching, so test the packaged `.app`. The feature
  only works in signed releases; `swift build` and fork builds degrade gracefully.
- **Privacy**: the full public IP sits in the user's own iCloud while the feature is on (off by default, documented).
  Alternative: publish it only inside the consent record and remove it afterwards.
- **Abuse**: the probe is a port scanner driven by a remote record. Mitigated by one target = signed peer IP, public
  IPv4 only, fixed ports, approval, nonce, expiry, rate limit.
- KVS limits and eventual consistency: results can arrive late or not at all.
- Misreading: a clean outside result must not be presented as "secure"; say what was and was not tested.
- Scope creep: no remote LAN scanning, no relay, no UDP/IPv6 here.

## Open questions (for humans)

1. Keep outside results **separate from the score** in v1 (recommended: one vantage point is weak evidence), or
   should an open admin port seen from outside lower the score?
2. Should the probe also test the external ports of B's UPnP mappings? Ports would then come from a record instead
   of the fixed list. Recommendation: fixed list only in v1.
3. Alerts: a Watch log line plus a sidebar badge, or also macOS notifications (needs the `UserNotifications` permission)?
4. Is first-contact peer approval with a fingerprint an acceptable extra step (recommended), or must pairing be
   fully automatic?
5. Is it OK that the full public IP is in your iCloud record while the feature is on?
6. Who triggers a probe: only a manual "Check from outside" on B (recommended), or also periodically from Watch mode?
7. Maintainer action: create the App ID with iCloud key-value storage and provide the provisioning profile (CI secret).

## Decisions

- Scope is **outside-in only** (owner, answer 1). Sharing the score is the minimum needed to find peers and show state.
- Shared data: the score (answer 3), plus what the probe needs (label, install ID, public IP, consent, results).
- Apple Developer membership will be obtained (answer 2); the feature works only in signed builds and degrades gracefully.
- Separate screen: new **Locations** sidebar entry (answer 4).
- Alert when another location gets worse (answer 5).
- "No accounts" stays true, with an explicit caveat in the docs (answer 6).
- No non-iCloud fallback and no relay (answer 7).
- Transport: iCloud Key-Value Store (assumption: enough for records below 2 KB).
