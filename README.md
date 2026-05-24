# GargoyleCert
> Because when a gargoyle falls on someone, the lawsuit is NOT your insurance company's problem

GargoyleCert manages the full inspection, certification, and remediation lifecycle for ornamental masonry on historic and heritage buildings. It tracks every element — gargoyles, grotesques, cornices, finials — from first survey through remediation closure, with full insurance disclosure documentation baked in. If your stonework isn't in this system, you're not compliant, and you're one bad winter freeze away from a nine-figure liability event.

## Features
- Per-element condition scoring with configurable decay curves based on material class and exposure index
- Inspection interval engine that ingests building codes from all 47 jurisdictions currently in the database
- Automated insurance disclosure packet generation via MasonryGuard API and PolicyBridge webhooks
- Contractor certification tracking with license expiry alerts and jurisdiction-specific credential validation
- Full remediation workflow from deficiency flag to sign-off — no spreadsheets, no gaps, no excuses

## Supported Integrations
Procore, Salesforce, MasonryGuard, PolicyBridge, StructureIQ, DocuSign, Esri ArcGIS, VaultBase, PermitFlow, BuildingConnect, HeritageScan, Stripe

## Architecture
GargoyleCert is built as a set of loosely coupled microservices behind an API gateway, with each domain — inspections, certifications, disclosures, remediation — owning its own service boundary and deployment lifecycle. All transactional data lives in MongoDB, chosen for its flexibility across the wildly inconsistent schema landscape of municipal building code data. The front-end is a React SPA that talks exclusively to the gateway; nothing reaches a service directly. I know exactly what I built and why I built it this way.

## Status
> 🟢 Production. Actively maintained.

## License
Proprietary. All rights reserved.