# Secure & High-Availability Network Activity – SAMA- Saudi Central Bank (Regulated Environment)

## Context
Completed a two-day planned network activity within the Data Center KDC zone of a regulated
financial environment Saudi Central Bank (SAMA). The activity was split across two maintenance windows
due to downtime and risk constraints, ensuring controlled execution and service stability.

The scope covered both enterprise edge routing and access switching infrastructure,
with a strong focus on high availability, secure connectivity, and verification-driven execution.


## Activity 1: Enterprise Edge Router Validation & Stabilization

### Scope (Sanitized)
- Cisco C8300 edge router validation
- HSRP gateway redundancy checks
- Port-Channel / LACP uplink verification
- DMVPN tunnel validation
- IKEv2 / IPsec security verification
- End-to-end traffic validation

### Pre-checks
- Port-channel operational with bundled members
- HSRP Active/Standby state confirmed
- WAN underlay reachability verified

### Post-checks (Commands)
- show standby brief
- show etherchannel summary
- show interface tunnel100
- show crypto ikev2 sa
- show crypto ipsec sa
- show dmvpn
- show ip nhrp

### Outcome
Secure routing and high-availability gateway mechanisms were verified successfully.
All tunnels and redundancy components operated as expected with no service impact.

---

## Activity 2: INT Zone Nexus Switch Replacement & Validation

### Scope (Sanitized)
- Replacement of legacy access switches with Cisco Nexus N9K-C93180YC-FX3
- vPC-based high availability validation
- Port-Channel and LACP verification
- VLAN trunk consistency checks (INT zone only)
- Router-facing and firewall-facing connectivity validation

### Pre-checks
- Existing traffic stability confirmed
- vPC peer-link and redundancy paths validated
- Rollback plan reviewed prior to execution

### Post-checks (Commands)
- show vpc
- show vpc consistency parameters Global
- show port-channel summary
- show interface brief
- show lacp neighbor
- show vlan brief

### Outcome
The Nexus replacement activity was completed successfully with all redundancy
mechanisms validated and stable traffic flow maintained throughout execution.

## Execution Approach
- Clear scope separation between routing and switching activities
- Risk-aware scheduling across two maintenance windows
- Underlay-first and dependency-based validation
- Continuous verification before and after each activity phase

## Key Takeaways
- High availability enables safe execution in regulated environments
- Underlay stability is critical for overlay success
- Splitting activities across windows reduces operational risk
- Structured verification ensures predictable outcomes
