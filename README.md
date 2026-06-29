# AGID Australian External Territories Index

AGID Australian External Territories index for Oceania country and territory repository coordination.

## Status

- Owner: `dawnportinfo-design`
- Repository: `agid-oceania-australian-external-territories-index`
- Stage: `wave-0-index`
- Data readiness: `index-ready`
- Privacy: no raw personal address, recipient, precise private coordinate, witness, or private-key material.

## Scope

This repository is an AGID coordination index. It stores repository pointers,
safe source policy, postal status, quality gates, and conformance status for
Oceania address infrastructure.

It does not store private delivery addresses, recipient records, precise private
coordinates, witness material, private keys, large GIS extracts, map tiles, or
search indexes.

## Related Repositories

- `agid-country-cc` - Cocos (Keeling) Islands (CC)
- `agid-country-cx` - Christmas Island (CX)
- `agid-country-nf` - Norfolk Island (NF)
- `agid-country-hm` - Heard Island and McDonald Islands (HM)
- `agid-country-au-at` - Australian Antarctic Territory (AU-AT)
- `agid-country-au-cs` - Coral Sea Islands (AU-CS)
- `agid-country-au-ac` - Ashmore and Cartier Islands (AU-AC)

## Data Boundary

GitHub may contain synthetic fixtures, rules, manifests, source notes, and
quality gate metadata. Large geography, hydrographic datasets, building
polygons, OSM/Overture extracts, and generated caches must stay in external
content-addressed packs.

## Validation

The repository includes JSON manifests and a lightweight GitHub Actions workflow
that validates JSON files. Public release content must pass AGID no-raw-address
review before data publication.
