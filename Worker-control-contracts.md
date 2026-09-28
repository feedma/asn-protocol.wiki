# Worker control contracts

Consumers pin an exact published `asn-protocol` release. The current worker
control slice defines enrollment challenges and proofs, provider delegations,
revocation-authority delegations, signed leases, session setup, capabilities,
durable cursors and versioned worker envelopes.

Post-authentication envelopes use version `"1"` and include a globally unique
message ID, monotonic sequence, send time, body and optional original proof.
Typed bodies include `ack`, `worker.heartbeat`, `worker.capabilities`,
`worker.drain`, `worker.resume`, `revocation.lease` and `session.superseded`.

The protocol crate validates syntax and cross-object bindings. Transport
adapters own durable ordering, replay outcomes and authoritative-session state.
Schemas and positive/negative fixtures are executable through the conformance
runner.
