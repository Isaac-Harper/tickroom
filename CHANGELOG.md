# Changelog

All notable changes to this project are documented here.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.4.1] - 2026-11-02

A snapshot that overtakes the client's newest stamp no longer leaves the
prediction one tick out of step with its own pose.

### Fixed

- `PredictedEntity.reconcile` moves the stamping mark up to `snapTick` when a
  snapshot reaches or passes the newest stamp, and drops the records it covers.
  A client that fell behind (a hitch, a busy GPU) has no record past `snapTick`
  to replay, so it adopted the server's pose for `snapTick` but left the mark
  below it, and the next `advance` stepped that pose as an earlier tick. A step
  that reads the tick lost its context: on a seat bound to a moving car the
  rider lost the seat and was pushed out through the car's side, measured at
  1.64m just after a stop and 1.67m at speed, in 2 of 5 runs on a loaded
  machine, until the next snapshot put the rider back.

### Added

- `runLockstep` takes `stalls`, the iterations on which the client's frame does
  not run while snapshots keep arriving. No steady run lets a snapshot overtake
  the newest stamp; a stall longer than `lead + delay - 2` does.

## [1.4.0] - 2026-10-27

A planned handoff on Vercel no longer degrades to a cold start every fourth
time, and a spawn the platform refuses is never silent.

### Fixed

- The standby successor is issued by a RELAY on the Vercel adapter. A ticker
  spawning its own successor is a function calling its own deployment one hop
  deeper per handoff, and Vercel refuses that chain with `508
  INFINITE_LOOP_DETECTED` at about the sixth hop: measured on a real deployment
  as one cold ticker, three standby handoffs and then
  `ticker.spawn-failed: standby spawn answered 508`, five cycles in a row, with
  every fourth planned handoff falling back to a relay-poll cold start and a
  135 to 350ms snapshot gap. A relay's invocation descends from a browser's
  request, so the standby it spawns is always the second hop.
- An EXIT spawn (and a relay's lease-poll spawn) answered with a non-2xx inside
  `SPAWN_ACK_MS` now rejects, so `ticker.spawn-failed` / `relay.spawn-failed`
  names the status. It used to resolve as the route's own answer: the 508 that
  refused the exit spawn above, and a 403 from Deployment Protection, logged
  nothing at all. A 2xx (a route that lost the acquire race answers 200
  `busy`) still resolves.

### Added

- `TickerOptions.standbyVia: 'ticker' | 'relay'` (default `'ticker'`;
  `createTickerRoute` defaults it to `'relay'`). On `'relay'` the incumbent
  publishes `STANDBY_FRAME` (`{ t: 'standby', o, ms }`) on the roster channel;
  every relay that hears it races `SET {room}:standby o PX ms NX`, only the
  winner calls `spawnTicker(roomId, { standby: true })`, and the frame is never
  forwarded to a client. A refused spawn deletes the claim, and at a
  `'duration'` exit the incumbent reads the claim back and spawns its exit
  successor unless the claim holds its own owner id.
- `RelayOptions.spawnTicker(roomId, opts?)`: `opts.standby` is set for a
  claimed standby request. A host implementation that ignores the second
  argument still compiles.
- `roomKeys(...).standby`, the tenth key suffix. `STANDBY_FRAME`,
  `STANDBY_CLAIM_MAX_MS` and `StandbyFrame` in `tickroom/core`.

## [1.3.0] - 2026-10-27

A prediction that connects onto something moving can be exact from its first
confirmation. Nothing on the wire moved and nothing changes for a host that
does not pass the new option.

### Added

- `predict.idleInput` (`PredictionOptions`, `PredictedEntityOptions`, and
  `LockstepOptions` in `tickroom/testing`): the input the runtime's `join`
  seats the player with. The first stamped record is a whole lead ahead of the
  snapshot that anchored the counter, and the server steps the ticks in
  between with the input it holds for the player, which no record of the
  client's can cover. Up to 1.2.0 the replay skipped those ticks and the first
  stamp seated the history on the snapshot's pose, which is exact only while a
  step under the held input does nothing: a player connecting while riding a
  platform that moves with the tick reconciled out by one more tick of the
  platform's travel at every snapshot below the first record (glided, never
  snapped, none after). With `idleInput` the first stamp and the replay step
  that gap with it, never deeper than `INPUT_HISTORY`. Copied at construction,
  never sent; a value that is not JSON data is a `TypeError`.

## [1.2.0] - 2026-10-27

The own entity's render timeline is public. Nothing on the wire moved and no
existing value changed.

### Added

- `FrameView.ownTick: number | null`, the fractional tick `FrameView.own` was
  drawn at: the prediction's render playhead on `conn.tick`'s timeline, about
  one tick behind `tick.value + tick.fraction`, moving at real time within
  `RENDER_SLEW` and slewing across a re-anchor rather than following it.
  `null` exactly when `own` is. Anything drawn as a function of the tick that
  has to stay registered with the own entity (a platform it rides, other
  players drawn forward onto the same time) is evaluated there; the only way
  to get it before was a private field.
- `PredictedEntity.renderTick: number | null`, the same value for a host
  driving the entity by hand: the tick the last `advance` drew at, `null`
  before the first `advance` on an initialized counter and from a new
  connection epoch until the `advance` after it.

## [1.1.1] - 2026-10-26

A bug-fix pass over the ticker's exit paths, the shared subscriber, the two
adapters and a handful of client correctness traps. Nothing on the wire moved.

### Fixed

**Server and relay**

- A checkpoint body that was read in full but will not decode (including
  gzip-tagged bytes that will not gunzip) is `'unparseable'` and starts the
  room fresh immediately. Only the Redis `getBuffer` is retried; retrying a
  decode failure as a read fault used to abandon every spawn with `'error'`
  until the key's own TTL ran out, locking the room for up to an hour.
- A checkpoint write still waiting on the chain when a tick throws is now
  skipped, so it can no longer persist that tick's half-mutated state. The
  envelope is still serialised when the chain reaches the write, so a write
  queued behind a slow one carries the room as it is then rather than as it
  was when queued.
- A confirmed lease loss (`lostLeaseExplicitly` or a refused checkpoint write)
  is checked before the publish block on every iteration instead of after, so
  nothing is published once ownership is known gone.
- A buffered pid that stops being a member is dropped after
  `presenceTimeoutMs` (`dropStrangers`), and stale `rejectedAt` entries are
  pruned on the stats cadence. Both used to leak for the life of the room.
- On a thrown ticker, the crash count is now recorded before the timeline
  marker write and the lease release, and the startup `playerCount` read moved
  inside the loop's own `try`, so a throw there counts as a crash instead of
  escaping the crash-loop guard entirely.
- A refused final checkpoint write no longer deletes the `timeline` marker
  (the room is not this invocation's to clear it from), and a lease-lost exit
  that ran at least one tick now writes the marker too, best effort, for the
  same reason a thrown ticker already did.
- `acquireLease` errors are now caught: a standby keeps polling through a
  transient Redis failure instead of throwing out of `runTicker`. Once any
  attempt has thrown, a later null `SET NX` reply is followed by a `GET`
  checking whether this run's own owner already holds the key (a reply Redis
  processed but whose response outran the client's timeout); when it does,
  that counts as acquired, with ownership dated from the FIRST thrown attempt
  rather than this one, which can only understate the lease's remaining life.
  A recovery `GET` that itself throws counts as a lost attempt, answering
  `'busy'`. Whenever any attempt threw, the `'busy'` and `'error'` exits now
  run an owner-checked lease release, raced against
  `CRASH_RECORD_TIMEOUT_MS`. Only a last attempt that still threw returns
  `'error'` (`ticker.acquire-failed`). `DEFAULT_STANDBY_LEAD_MS` is exported
  directly from `ticker.ts`.
- `room-reject` suppression is now keyed on pid AND connection id `c`, with a
  budget of `REJECTS_PER_INTERVAL` (2) per connection per
  `REJECT_INTERVAL_MS`: a relay's immediate join and its ack-gated join carry
  the same `c`, and the reject answering the first could be lost on pub/sub
  before the relay's subscription was acknowledged. Bound through relays: at
  most twice `maxSocketsPerSubject` rejects per pid per interval.
- `roomSubscriber.ts`: a subscription that never acknowledges is retired
  rather than left in the registry for every later socket to wait out again; a
  shared subscription resubscribes its channels and re-seeds every member's
  roster after a reconnect, recovering an announcement that pub/sub dropped
  while it was down, with each member getting its own null-prototype roster
  copy; the subscriber's own `'error'` events are counted once per
  subscription rather than once per socket it serves; and every member
  delivery (a snapshot, a meta frame, the resubscribe, `'end'`, a dead
  subscription) is now wrapped so one throwing member cannot stop delivery to
  the rest.
- `attachRelay`'s host `log` callback is now guarded once at the top, so a
  throwing logger cannot escape a Redis delivery, a timer or a transport
  callback and stop delivery to the rest of the room.
- A `joinMeta` that `JSON.stringify` cannot serialise (a BigInt, a cycle) no
  longer throws out of the heartbeat: it is counted as a publish failure, and
  the socket is cleaned up and closed 4004.
- The relay closes a transport with no `terminate()` using
  `CLOSE_CODES.relayUnavailable` (4004) instead of 1006, which `ws` and a
  browser refuse to send and would throw on from inside the liveness timer.
  The open-timeout path closes the same way, and `onSubscriptionDead` now
  goes through the same helper, so `onClose` and the wire agree there too.
- The per-subject admission cap is a soft cap: the count and the registration
  are two round trips, so sockets for one subject admitted concurrently can
  overshoot it by however many were in flight at once.

**Adapters and client**

- `adapters/node.ts` imports the server modules directly instead of through
  the `tickroom/server` barrel, so a host injecting its own Redis clients
  never loads `ioredis`; the default client pair is resolved on demand.
  Passing exactly one of `redis`/`createSubscriber` now throws instead of
  silently defaulting the other onto a different store.
- `adapters/vercel.ts` checks an explicit relay `lifetimeMs` against
  `maxDurationS` at route creation, and checks `standbyMs` against
  `standbyLeadMs` and `maxRunMs` the same way, rather than discovering either
  mismatch live. A standby spawn now rejects on any answer inside the receipt
  window, since that means the standby never reached its lease poll; an exit
  spawn is unchanged.
- `.github/workflows/release.yml` now runs `npm run lint` and pins npm to
  `^11.5.1` instead of `latest`. The node-server example's session route
  refuses a non-canonical `room` with 400 instead of echoing it back.
- Every binary-wire input is shape-checked before stamping, not only the
  first; a wrong-typed input that slipped past the type checker (`buttons:
  256`, a NaN axis) used to throw on every frame after the first rather than
  once.
- `PredictedEntity` no longer stamps or sends while the client's tick counter
  is unanchored for the current epoch, which used to name ticks on the old
  room's timeline during a reconnect or a re-assign.
- Version skew recovery only reloads once the reload marker has actually been
  written to `sessionStorage`; a denied write (private browsing, quota)
  latches `'version-skew'` directly instead of reloading forever. The storage
  lookup itself is now resolved inside a try, so a browser that blocks
  storage access (a `SecurityError` thrown by the `sessionStorage` getter)
  also latches rather than throwing on every snapshot.
- `connectStartedAt`, on both `RoomConnection` and `StallInputs`, is
  `number | null` rather than a 0 sentinel, for the same reason the clock-step
  tracking below is: `performance.now()` can read 0 for a real connection
  start.
- `SnapshotInterpolator.resumeFrom` now bounds the glide at zero for a
  measured speed of exactly 0 (a snap); only a genuinely missing speed is
  unbounded. The two used to collapse to the same value, so a stationary
  entity could glide unbounded across a reconnect.
- The time-based frame prune never drops the frame the playhead is currently
  bracketing against.
- `RoomConnection`'s clock-step tracking uses `null` rather than 0 for "not
  yet stepping", since 0 is a real `performance.now()` reading.
- `ByteReader` accepts any `ArrayBufferView`, not only a `Uint8Array`, reading
  through a byte view over the view's own window instead of refusing with a
  `TypeError`.

## [1.1.0] - 2026-09-12

One subscriber per room per process instead of one per socket. Nothing on the
wire moved and no host code has to change.

### Added

- `RelayOptions.sharedSubscriber` (default `true`). Every socket in a process
  attached to the same room shares ONE Redis subscriber connection, reference
  counted, and the fan-out to sockets happens in process. Redis delivers each
  snapshot once per process rather than once per player, and the connection
  count per process falls from sockets to rooms.

  MEASURED ON A HUNDRED-SEAT ROOM, 60 seconds of real play against a local
  Redis, reading `INFO stats total_net_output_bytes` and `CLIENT LIST` rather
  than the library's own accounting: 293.1MB of Redis egress and a peak of 103
  concurrent client connections before, 60.6MB and 4 after, with 2.0MB of
  snapshots published either way and every other row of the harness unchanged
  (19.55 snapshots a second per client, zero stalls, zero reconnects, cadence
  p50 50.0ms). The old snapshot fan-out was quadratic in the room's population,
  because the frame itself is linear in it. WHAT IS LEFT IS THE INPUT PATH,
  which this does not touch and should not: a hundred clients each publish a
  window per stamped tick onto `keys.in`, and every one of those crosses the
  bus once to reach the ticker's single subscriber whatever the relay does.

  Set it `false` for the pre-1.1 arrangement byte for byte. The reason to want
  it is failure isolation: shared, a black-holed subscriber drops every socket
  of that room in that process at once instead of one of them.

  IT NEEDS A STABLE `createSubscriber` REFERENCE, which both shipped adapters
  already pass. The registry is keyed on the factory as well as the room,
  because the factory is the only thing that says which Redis a subscription
  points at; a host that builds a fresh closure inside its own connection
  handler gets a subscriber per socket, i.e. the old behaviour, rather than the
  wrong bus.

- `src/server/roomSubscriber.ts`, which owns the registry, the reference count
  and the probe. Internal: nothing new is exported from `tickroom/server`.

### Changed

- The relay's self-probe is per SUBSCRIBER rather than per socket, on the same
  `{ns}:{roomId}:relay:{conn}` channel shape, named after the socket that
  created the subscription. An unanswered probe logs `relay.subscriber-dead`
  and drops every socket that subscription serves, which is the same conclusion
  the per-socket version reached about its one socket. No new log kind, no new
  close code.
- `RoomStats.bytesDelivered` (`bytesPublished * players`) is now an UPPER
  BOUND, the cost a subscriber per socket would have carried, rather than a
  measurement. The ticker cannot see how many processes hold sockets for its
  room. Read Redis's own `INFO stats total_net_output_bytes` against it.
- Nothing else about a socket is shared: the snapshot backlog drop, the join
  heartbeat, the playout depth frame, the inbound rate limit, the ticker check,
  the liveness deadline and `lifetimeMs` are all per socket exactly as before, so
  a slow socket still drops its own snapshots and never stalls its neighbours.

## [1.0.1] - 2026-09-09

A cleanup release. Nothing on the wire or in the contract moved.

### Added

- `docs/API.md` states the supported export surface per subpath. The barrels
  export more than it lists; a name not on it is reachable but internal and
  may change in a minor.
- `npm run lint` (typescript-eslint's recommended set, deliberately minimal)
  and a CI step running it. `noUnusedLocals` and `noUnusedParameters` are on
  in `tsconfig.json`.

### Changed

- Removed a dead `distance` helper from `tickroom/testing`'s lockstep harness.
  No exported name changed.
- The tracked `tickroom-0.1.0.tgz`, the `testFakeRedis.ts` alias file and four
  copies of the same test socket double are gone from the repo. None of them
  shipped.
- `docs/LEDGER.md`, the dated audit history, is deleted; it lives in the git
  history. `AGENTS.md` and the remaining docs were cut to what is current, and
  the per-tier test counts are stated in `AGENTS.md` only.

## [1.0.0] - 2026-09-08

The release that makes the client half one object and the server half one call.
Everything a host used to wire by hand between two objects (three call orders on
a predicted entity, four routes restating the same facts, a playout depth routed
through its own snapshot) is the library's now.

### Migrating from 0.3

Each line is a break and its replacement, most likely first.

- `conn.frame(now)` is `conn.frame(now, input)` once `predict` is set. Omitting
  the input is a `TypeError` naming the option, thrown before anything moves.
- A hand-held `PredictedEntity` becomes `predict: { step, maxSpeed, ownPose }`
  on the connection. Delete the `advance`, `reconcile` and `snapTo` call sites;
  draw `frame().own` and read `conn.own` / `conn.ownStats`.
- `DecodedSnapshotLike.inputLead` is gone. Delete the field from your snapshot,
  your `encodeSnapshot` and your `decodeSnapshot`: the depth reaches the client
  on the library's own `depth` and `input-lead` frames instead.
- The input wire is binary by default. An input that is not `DefaultInput`
  (`{ axes: [x, y], buttons }`) needs `predict.wire: 'json'`, which is exactly
  the 0.3.x frame, or `predict.encodeInput`.
- The default `decodeInput` returns `[]` for malformed input instead of
  throwing. A host that counted those on `onBadInput` writes a `decodeInput`
  that throws.
- `LogEvent.kind` is `LogKind` rather than `string`. A sink that switches over
  it exhaustively compiles; one that manufactures a kind of its own does not.
- `interpolate.into` is optional, so `new SnapshotInterpolator()` on the line
  above the connection can go. `conn.interpolator` is the handle either way.
- Four hand-mounted routes become one `createRoom` call. The three factories
  are still exported and still supported as the low-level form.
- `npm test` is three scripts. `test:unit` needs nothing, `test:integration` is
  the release gate, `test:measure` needs a quiet machine.

### Changed

- **`PredictedEntity` is folded into `RoomConnection` as the `predict` option,
  and `frame()` takes the input.** The documented way to predict your own
  entity is `predict: { step, maxSpeed, ownPose, teleported?, initial?, wire?,
  encodeInput? }` on the connection, `conn.frame(now, input)` once per frame
  (the second argument is REQUIRED once `predict` is set; omitting it is a
  `TypeError` naming the option), and `frame().own` as the pose to draw
  (`null` until the first authoritative pose). The connection advances the
  prediction after the counter and the interpolator, reconciles it against
  every snapshot AFTER `onSnapshot` has run (so a step reading context the
  host refreshes from the snapshot replays through this snapshot's context,
  not the previous one's), and snaps it before the reconcile when
  `predict.teleported(snap)` is true, so none of the three call orders a host
  used to keep by hand exist any more. `conn.own` is the raw prediction (what
  `entity.pose` was) and `conn.ownStats` what `entity.stats` was. Replace
  `new PredictedEntity({ conn, step, maxSpeed, initial })` plus
  `entity.advance(input, dt)` after `conn.frame(now)` plus
  `entity.reconcile(pose, snap.tick)` in `onSnapshot` with the option and the
  one call. The class stays exported for a host with several predicted
  entities; its `conn.send` now takes `ArrayBuffer | Uint8Array | string`,
  its `initial` is optional (the origin), and it carries the same `wire` and
  `encodeInput` options.
- **The input wire is binary by default.** `predict.wire` defaults to
  `'binary'`: `tickroom/codec`'s `encodeInputWindow`, 69 bytes for the six
  re-sent records against about 300 as JSON, with each record's `targetTick`
  written into the `seq` field the library never reads. That requires the
  input to be `DefaultInput` (`{ axes: [number, number]; buttons: number }`,
  new in `tickroom/codec`); the first input is checked at runtime, before
  anything is stamped, and a `TypeError` names the two ways out. A host whose
  input is any other JSON shape passes `wire: 'json'`, which is exactly the
  0.3.x text frame (one array of `{ targetTick, data }` per stamp), or
  `encodeInput` for a wire of its own. `examples/pong` is on `wire: 'json'`
  because `{ dir }` is not a stick.
- **The default `decodeInput` never throws.** `createRoom`'s default (and
  `runLockstep`'s) is `decodeInputAuto` from `tickroom/codec`: a `string`, or
  bytes beginning with `[` or `{`, is JSON; other bytes go through
  `decodeInputWindow`; anything malformed on either path is `[]`. The 0.3.x
  default let `JSON.parse` throw on malformed text so `onBadInput` could count
  it. A host that wants that count writes a `decodeInput` that throws.
  `defaultDecodeInput` in `tickroom/adapters/vercel` is kept as an alias of
  `decodeInputAuto`.
- **`interpolate.into` is optional.** The connection constructs a
  `SnapshotInterpolator` with the default options when it is omitted; the key
  type comes off `interpolate.entities`. Pass it to pin the delay bounds, or
  read `conn.interpolator` for the one the connection is driving either way.
- **The one-entity-per-connection rule is gone.** A second `PredictedEntity`
  on the same `conn` used to throw a `RangeError` from a module-level
  `WeakMap`. The connection now builds exactly one for `predict`, which is what
  the rule protected, and a host building several by hand owns the merge into
  one window; the ticker still keeps one playout buffer per pid.
- **`runLockstep` mirrors `predict`.** Its options are `step`, `maxSpeed`,
  `ownPose`, `wire`, `encodeInput` and `initial` with the same meanings, and
  `decodeInput` takes `unknown` and defaults to `decodeInputAuto`. A pong-shaped
  scenario adds `wire: 'json'`.
- **`FrameView` gained `own`.** `conn.frame()` returns `{ entities, own,
  stalled, dt }`; `own` is `null` without `predict` and before the first
  confirmation.
- **`RoomConnection` and `RoomConnectionOptions` take a third type argument,
  `TInput`,** defaulting to `DefaultInput` and inferred from `predict.step`. A
  host that states the first two and passes a `predict` whose input is a
  different shape states the third as well.
- **The playout depth travels on the library's own frames, and
  `DecodedSnapshotLike.inputLead` is gone.** The ticker publishes one `depth`
  frame per room per second on the roster channel carrying the mean playout
  depth of every buffered pid, each relay forwards its own client's value as an
  `input-lead` control frame, and `RoomConnection` consumes it beside `pong`
  (it never reaches `onText`). The 0.3.x route was four host-owned steps
  (`onBufferHealth` into state, onto the wire, out of `decodeSnapshot`, into
  `inputLead`) and the one most often missed left the stamping lead open-loop
  with nothing saying so. `DecodedSnapshotLike` is `version?`, `tick` and
  `serverTime` and nothing else; `RoomRuntime.onBufferHealth` still fires with
  the same reading for a host that wants it in its own state. Measured at 29
  bytes a second beside 1,610 of snapshots for one 20Hz player.
- **`LogEvent.kind` is `LogKind`, not `string`.** `LOG_KINDS` in
  `tickroom/core` is one `const` array of every kind the library emits
  (`ticker.*`, `relay.*`, `node-relay.*`, `balancer.*`, `ticker.fresh` among
  them), grouped by emitter with a one-line doc each, and `LogKind` is its
  union. A sink can switch over it exhaustively, and a kind the library stopped
  emitting is a compile error in that switch rather than a filter matching
  nothing. `tsc` proves every `log({ kind })` is in the union and `log.test.ts`
  reads the source to prove the converse.
- **`createRelayRoute` takes `maxAgeS`.** It is passed into the route's own
  `verifyToken`, which previously always took the 12 hour default, so an expiry
  a session states is one the socket path enforces. `adapters/node` honours it
  the same way through the option type it derives.
- **The suite is three scripts rather than one.** `npm run test:unit` needs no
  service anywhere, `npm run test:integration` (unit plus integration, a real
  Redis) is the release gate, and `npm run test:measure` is the wall-clock tier
  that runs nightly and by hand on a quiet machine, one file at a time.
  `TICKROOM_TIER` in `vitest.config.ts` selects them, `tests/tiers.test.ts`
  fails the unit tier if a file under `tests/` is in no tier, and the release
  workflow stands up the same Redis service CI does and requires it.

### Added

- `createRoom` in `tickroom/adapters/vercel`, the primary entry point: one bag
  (`runtime`, `secret`, `rooms`, `maxDurationS`, `namespace?`,
  `upgradeWebSocket`, and `ticker`/`relay`/`balancer` partials as escape
  hatches) returning `{ ticker, ws, session, balancer, config }`, each a
  `(req: Request) => Promise<Response>`. Every shared fact is stated once, so a
  relay admitting 20 against a balancer assigning for 8, or a ticker on
  `maxDurationS: 300` beside a relay on 800, is unreachable rather than silent.
  It validates at creation, which is module evaluation.
  `createTickerRoute`, `createRelayRoute` and `createBalancerRoute` are still
  exported and documented as the low-level form.
- `room.session`, the session route made real: it answers the `SessionInfo`
  shape `RoomConnection.mint` expects, refuses a room its own pool does not
  recognise with 400 rather than reassigning it, and takes `sub` from the body
  only when it is short and key-safe.
- `namespace` at the top level of `createRoom`, applied to all three factories
  before the escape hatches. It prefixes keys AND channels, which is the seam
  that actually separates two deployments: a Redis DB index does not, because
  pub/sub is instance-wide.
- `RoomConnection.interpolator`: the `SnapshotInterpolator` this connection is
  driving, whether it was passed as `interpolate.into` or built by the
  constructor, so a host that omits `into` can still read `delayMs` and
  `underrunRate`. `null` without `interpolate`.
- `predict` on `RoomConnectionOptions` (`PredictionOptions`), `frame(now,
  input)`, `FrameView.own`, `conn.own` and `conn.ownStats`.
- `interpolate.teleported(snap)`: the keys this snapshot PUT somewhere. The
  connection calls `SnapshotInterpolator.teleport(key)` for each after its own
  push, which is the one order that call needs; the method stays public for a
  host driving an interpolator by hand.
- `predict.teleported(snap)`: the own entity was put somewhere this snapshot.
  The connection snaps the prediction onto `ownPose(snap)` before reconciling.
- `DefaultInput` and `decodeInputAuto` in `tickroom/codec`; `StampedRecord` and
  `PredictionOptions` in `tickroom/client`.
- `wire` and `encodeInput` on `PredictedEntityOptions`, `LockstepOptions` and
  `PredictionOptions`.
- `LOG_KINDS` and `LogKind` in `tickroom/core`, and `DEPTH_FRAME`,
  `encodeDepth`, `encodeInputLead`, `isInputLeadFrame` and `depthFor` in
  `src/core/wire.ts` for the control plane both ends import.
- `relay.room-full` (info), the one line that says a socket which passed the
  cap check was still turned away.
- `.github/workflows/nightly.yml`, which runs the measurement tier on a
  schedule, uploads its log and blocks nothing.

## [0.3.1] - 2026-09-07

No library change. The release pipeline: the suite the workflow gates on now
scales its split-brain scheduling slack by the host's measured timer lateness,
tolerates probes a starved timer coalesced into one tick in the cursors
end-to-end case, and retries a case once on CI only. This is the first release
the workflow publishes itself, through npm trusted publishing, so it carries
provenance; 0.3.0 and 0.2.0 were published by hand and do not.

## [0.3.0] - 2026-09-07

### Added

- `ticker.fresh`: a ticker that starts a room without restoring now logs one
  info event saying so, with `meta.checkpoint` naming what the read found
  (`absent`, a refusal reason, or `not-restored` after a geometry mismatch or a
  `deserialize` throw that already logged its own line). A cold start used to
  be silent, so a log reader could not tell "no checkpoint" from "the restore
  path was never reached".

- `SnapshotInterpolator.teleport(key)`: forget one entity's history and place it
  on the frame you have just pushed. Call it from `onSnapshot` AFTER the
  destination frame is pushed, once. `forget(key)` alone leaves the entity
  streaking across the map to its new position, because the next frame pair it
  interpolates spans the teleport.
- `PredictedEntity`'s `step` is handed the tick it is stepping as a fourth
  argument: `step(pose, input, dt, tick)`. Backwards compatible, because a
  three argument step is still assignable. Take it wherever the step reads
  anything that changes with the tick, so a replay reads that context at the
  tick it is replaying rather than at the tick the frame drew.
- `tickroom/testing`, a lockstep client-versus-server harness. `runLockstep` and
  `sweepLockstep` drive your real `RoomRuntime` the way the ticker drives it,
  through your real codec, against the real `PredictedEntity` at a modelled lead
  and delay, and report `maxError`, the reconciles above a threshold, the ticks
  where the prediction was pinned, and the whole per-tick trace. It exists for
  the one class of divergence no library check can see: a step reading context
  the server does not read at the same tick. Imports no Node builtin and no
  `ioredis`, so it loads in a browser test runner.

### Changed

- The relay joins a fragmented `ws` message (an array of buffers) into one
  buffer before calling `decodeInput`, and hands a text frame through as a
  `string`. `decodeInput(data: unknown)` keeps its signature, so a host's
  existing `Array.isArray(data) ? Buffer.concat(data) : data` arm still compiles
  and is now dead code.
- README guidance for a predicted step and the draw loop: keep the step pure of
  anything that only exists on the client's own frame, render every frame rather
  than only on a new snapshot, and note that the interpolator carries only the
  pose fields it knows about, so anything else on an entity has to be read off
  the snapshot directly.

## [0.2.0] - 2026-09-05

The first release with a real API surface, and a source-compatibility break
against 0.1.x in several places. This entry is the migration guide, since 0.1.x
never shipped one.

### Changed

- **One per-frame call.** `RoomConnection.pollStall()` is private and
  `ClientTickView` lost `advance()` and `reportBufferHealth()`. Call
  `conn.frame(now)` once per rendered frame instead: it advances the tick, polls
  the stall and returns the poses to draw.
- **Buffer health is not a call anymore.** The server's playout depth reaches
  the connection only as `inputLead` on the decoded snapshot, which your
  `decodeSnapshot` picks out of your own wire and returns. There is nothing to
  report by hand.
- **`TerminalReason` renamed one member and gained two.** `'rate-limited'` is
  now `'conn-limit'`; `'connect-error'` and `'mint-failed'` are new. A switch
  over the old union needs the rename plus the two new arms.
- **The `in` envelope lost `ts`.** A record's timing is its `targetTick` and
  nothing else. Anything reading `env.ts` off the bus reads the tick instead.
- **`decodeInput` takes `unknown`.** It is handed whatever the transport
  delivered: a `Buffer`, an array of them for a fragmented message, or a
  `string`. Narrow inside your decoder rather than typing the parameter as
  `ArrayBuffer`. (0.3.0 joins the array for you.)
- **The ticker times presence out after five seconds.** A pid whose join
  heartbeat stops for `presenceTimeoutMs` is treated as departed and gets a
  synthesised leave. A test harness or a bot that speaks the relay protocol
  itself has to keep republishing its join, exactly as `attachRelay` does.
- **`ConnectionStats` replaced the old `stats()` shape.** It is now
  `{ rttMs, jitterMs, snapshotsReceived, rejectedSnapshots, underrunRate,
  reconnects, relaySwaps, swapsAttempted, swapsFailed, serverTickHz,
  hostErrors }`. `hostErrors` is the one to watch: it counts throws out of your
  own callbacks, which nothing else reports.
- **`RoomRuntime.tickHz` is required.** The rate was never safe to default,
  because the client derives its timestep from it. State it on the runtime.
- **Every optional hook and option-bag callback is a property signature**
  (`onStarve?: ((...) => void) | undefined`) rather than a method. That drops
  method bivariance, so a consumer who annotated a hook's parameters NARROWER
  than the contract compiled before and errors now. Widen the annotation, or
  drop it and let it be inferred.
