# Changelog

## 0.2.1
- Count sensors (`devices_active`, `port_forwarding`, `ipv6_pinholes`, `unavailable_checks`) declare
  `state_class: measurement` (issue #1). Home Assistant draws their history as a line instead of a coloured state
  timeline and keeps long-term statistics. No unit added, no entity_id or unique_id change.

## 0.2.0
- Version installed on 10/11/2026 (see `DEPLOYED.md`).
