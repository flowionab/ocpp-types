# 1.6J schemas

Two different kinds of file live here.

## Vendored (authoritative)

The 56 files covering the Core, Firmware Management, Local Auth List
Management, Reservation, Smart Charging and Remote Trigger profiles come from
the OCA's official release, kept alongside as
`OCPP-1.6-JSON-Schemas.zip`. Those are authoritative; if one disagrees with
the zip, the zip wins.

## Authored, then checked against the OCA's own (Security Whitepaper)

The 22 files for the 11 Security Whitepaper message pairs were **authored
here** when this crate was written, on the belief that the OCA publishes no JSON
schemas for the whitepaper. It does: the "OCPP 1.6 Security Whitepaper Edition
4" download (2026-02-05) ships `JSON_schemas.zip` with one file per message. The
shapes below were compared with those originals field by field, `$ref`s
resolved, and agree except for the three corrections listed at the end of this
section. The files keep their authored layout (one shared `CertificateHashData`
definition, 1.6 house style) so the generated type names do not change; where
they and the OCA's disagree on a constraint, the OCA's wins.

| Message pair | Basis |
| --- | --- |
| `CertificateSigned` | adapted from `schemas/ocpp2.0.1/CertificateSigned*` |
| `DeleteCertificate` | adapted from 2.0.1 |
| `GetInstalledCertificateIds` | adapted from 2.0.1 |
| `GetLog` | adapted from 2.0.1 |
| `InstallCertificate` | adapted from 2.0.1 |
| `LogStatusNotification` | adapted from 2.0.1 |
| `SecurityEventNotification` | adapted from 2.0.1 |
| `SignCertificate` | adapted from 2.0.1 |
| `ExtendedTriggerMessage` | whitepaper only — no 2.0.1 counterpart |
| `SignedUpdateFirmware` | whitepaper only — 2.0.1 folded this into `UpdateFirmware` |
| `SignedFirmwareStatusNotification` | whitepaper only — 2.0.1 folded this into `FirmwareStatusNotification` |

"Adapted" means the message shape, enum members and required-field sets were
taken from the 2.0.1 schema and then converted to 1.6 conventions: draft-04,
`id: urn:OCPP:1.6:2019:12:<Title>Request`, no `customData`, and 1.6's own
field names.

### Corrections made when checked against the OCA's schemas

* `SecurityEventNotification.type`: `maxLength` **50**, was 255 (the earlier
  note guessed "1.6 was more generous"; it was not). `heapless::String<50>`.
* `GetInstalledCertificateIdsResponse.certificateHashData`: `minItems: 1` and
  `additionalItems: false`, both absent before. `minItems` is checked by the
  `validate` feature.

Every other bound in the table below matches the OCA's, which is also why
`GetInstalledCertificateIdsResponse.certificateHashData` still has no
`maxItems` (neither does the whitepaper).

### Deviations from 1.6 house style

The vendored 1.6 schemas inline every nested object and use no `definitions`.
These files follow that, with one exception: `DeleteCertificate.json` and
`GetInstalledCertificateIdsResponse.json` both declare a
`CertificateHashDataType` definition and `$ref` it, so the generator emits a
single shared `CertificateHashData` type. Inlining it in both would produce
two structurally identical types (`CertificateHashData` and
`CertificateHashDataItem`) that callers would have to convert between to move
a hash from one message to the other.
