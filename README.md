# AGID Australian External Territories Index

AGID Australian External Territories index for Oceania country and territory repository coordination.

## Status

- Owner: `dawnportinfo-design`
- Repository: `agid-oceania-australian-external-territories-index`
- Stage: `wave-0-index`
- Index readiness: `index-ready`
- Country data readiness: `sample-ready`
- Privacy: no raw personal address, recipient, precise private coordinate, witness, proof-secret, or private-key material.

## Scope

The Australian external territories index keeps remote island, polar, and special-territory placement explicit before any physical country or child repository is created.

This repository is an AGID coordination index. It stores repository pointers,
safe source policy, postal status, quality gates, conformance status, and
special-region display policy for Oceania address infrastructure.

It does not store private delivery addresses, recipient records, precise private
coordinates, witness material, proof secrets, private keys, large GIS extracts,
map tiles, search indexes, routing networks, or carrier operational datasets.

## Related Repositories

- `agid-country-cc` - Cocos (Keeling) Islands (CC)
- `agid-country-cx` - Christmas Island (CX)
- `agid-country-nf` - Norfolk Island (NF)
- `agid-country-hm` - Heard Island and McDonald Islands (HM)
- `agid-country-au-at` - Australian Antarctic Territory (AU-AT)
- `agid-country-au-cs` - Coral Sea Islands (AU-CS)
- `agid-country-au-ac` - Ashmore and Cartier Islands (AU-AC)

## Data Boundary

GitHub may contain synthetic fixtures, rules, manifests, source notes, postal
status, repository placement, and quality gate metadata. Large geography,
hydrographic datasets, building polygons, OSM/Overture extracts, routing
networks, map tiles, search indexes, and generated caches must stay in external
content-addressed packs.

## Country And Territory Creation Policy

Physical country repositories are created only when they have enough content to
be useful: README, manifest, postal status, source policy, quality gates,
synthetic tests, no-raw-address guardrails, and a maintainer path. Planned child
repositories stay in this index until data volume, ownership, or pull-request
pressure justifies a split.

## Island, Maritime, And Remote Delivery Policy

Oceania packs can include island, atoll, ferry, aviation, maritime-adjacent,
remote, polar, no-postal-code, and postal-weak delivery modes. These modes must
be represented as technical address infrastructure and never as publication of
personal addresses or precise private coordinates.


## Special Region Policy

AGID repository placement is a technical address-data organization rule. It does
not imply sovereignty, recognition, or territorial ownership. Disputed, de
facto, overseas, island, desert, polar, maritime, or special regions must carry
explicit source, license, canonical region, and display policy before data
publication.

## Validation

The repository includes JSON manifests and a lightweight GitHub Actions workflow
that validates JSON files. Public release content must pass AGID no-raw-address
review before data publication.
