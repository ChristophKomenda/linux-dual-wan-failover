# Proposal: optional native IPv6 failover

Status: discussion draft.

This document describes a possible future architecture.
It does not represent an accepted implementation plan.

## Background

The current failover implementation manages IPv4 routes.
IPv6 routing remains controlled by Linux and NetworkManager.

Version 0.16.0 introduced read-only dual-stack diagnostics
that reveal address-family-specific routing differences.

Native IPv6 failover would require an explicit design
rather than simply duplicating IPv4 route commands.

## Goals

- Preserve existing IPv4 behaviour by default.
- Make IPv6 management explicitly opt-in.
- Assess IPv4 and IPv6 connectivity independently.
- Preserve local and management network routes.
- Respect existing quota policies.
- Verify effective routes before declaring success.
- Provide safe recovery and rollback.
- Expose address-family-specific monitoring data.

## Non-goals

- Active-active load balancing.
- Transparent preservation of all existing connections.
- Automatic downstream IPv6 prefix migration.
- Universal cellular modem compatibility.
- Changing IPv6 behaviour in existing deployments.

## Proposed architecture

### Address-family-specific health

Maintain separate observations for IPv4 and IPv6:

- Interface availability.
- Address availability.
- Default route availability.
- Effective route selection.
- Connectivity probe results.
- Observation freshness.

Unknown and unavailable states must remain distinct.

A global IPv6 address alone must not be interpreted
as evidence of Internet connectivity.

### Policy evaluation

IPv4 and IPv6 can fail independently.

The maintainer should decide whether the initial
implementation supports:

1. Independent failover decisions for each address family.
2. A shared active WAN policy with per-family validation.

The two models have different implications for state,
metrics, quota handling and operator expectations.

### IPv6 gateway discovery

IPv6 default gateways may be link-local addresses.

Discovery needs to retain interface scope and account
for Router Advertisement-derived routes.

Router Advertisement changes and expiry should be
treated as normal runtime events.

### NetworkManager coordination

Profile settings and currently applied device settings
must remain consistent.

IPv6 route management should not inadvertently disable
SLAAC, DHCPv6 or Router Advertisement processing.

Interaction with existing route metrics and
ipv6.never-default requires explicit validation.

### Source address selection

A selected default route does not guarantee that the
kernel selects a usable source address for that uplink.

Validation must account for source-address selection,
multiple prefixes and address lifetime changes.

### Route transactions

Where feasible:

1. Capture the relevant existing routing state.
2. Validate target interface and gateway availability.
3. Apply the intended route preference.
4. Verify effective routing and connectivity.
5. Publish successful state only after validation.
6. Restore previous state on failure.

The implementation must preserve unrelated routes.

Existing route locks, failover markers and guardian
coordination should be reviewed before extending them
to multiple address families.

### Quota handling

Backup restrictions must apply consistently to both
address families.

A quota-blocked backup must not be treated as an
available IPv6 failover destination.

### Host versus gateway deployments

Host-level IPv6 default-route switching does not solve
downstream IPv6 prefix delegation or client renumbering.

Gateway deployments require additional consideration of:

- DHCPv6 prefix delegation.
- Router Advertisements on downstream networks.
- Prefix validity and preferred lifetimes.
- Source address selection on downstream clients.
- Existing firewall and forwarding policies.

An initial experimental implementation could explicitly
limit its scope to host-level failover.

## Observability proposal

Potential address-family-specific fields:

- Active interface.
- Route availability.
- Connectivity score.
- Observation timestamp.
- Last transition reason.
- Transaction duration.
- Rollback result.

Existing IPv4 metrics and state contracts should remain
compatible unless a deliberate migration is agreed.

New monitoring fields should use bounded label values.

## Proposed validation matrix

| Scenario | Expected validation |
|---|---|
| IPv4-only uplinks | Existing behaviour unchanged |
| Dual-stack primary | IPv6 route and source selection |
| Dual-stack backup | Backup IPv6 availability |
| IPv4-only backup | No unsupported IPv6 transition |
| IPv6-only outage | Address-family-specific detection |
| Router Advertisement expiry | Route state refresh |
| Link-local gateway | Correct interface scope |
| Address lifetime changes | Valid source selection |
| Quota hard block | Backup remains ineligible |
| Failed route operation | Rollback and recovery |
| Service restart | Consistent runtime state |
| Host reboot | Correct initial routing state |

## Proposed rollout

### Phase 1: Design agreement

Agree on supported deployment models, policy semantics
and compatibility guarantees.

### Phase 2: Isolated validation

Use Linux network namespaces and virtual interfaces
to validate IPv6 routing behaviour without affecting
production systems.

### Phase 3: Regression coverage

Add automated tests for routing, verification,
NetworkManager interactions and recovery.

### Phase 4: Experimental implementation

Introduce an opt-in implementation only after the
previous phases establish the required behaviour.

### Phase 5: Hardware validation

Validate on real dual-stack uplinks and document
supported configurations and limitations.

## Acceptance criteria

- Existing IPv4 behaviour remains unchanged by default.
- Missing IPv6 connectivity does not cause unintended
  routing changes.
- Failed IPv6 transitions do not discard viable routes.
- Monitoring distinguishes unknown and unavailable states.
- Quota restrictions remain effective.
- Supported deployment scenarios are documented.
- Relevant automated and hardware tests pass.

No production IPv6 routing changes are proposed
by this document alone.
