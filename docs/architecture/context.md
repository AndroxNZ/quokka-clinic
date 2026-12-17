# Context and requirements

<!-- Goal: someone who isn't you understands what's being built and why in 15 minutes. -->

## What it is

<!-- One paragraph. -->

## Users and roles

| Role | Who | What they can do |
|---|---|---|
| Clinic admin | | |
| Practitioner | | |
| Receptionist | | |
| Platform operator | | |

## Functional scope

| Method and path | Who | Notes |
|---|---|---|
| `GET /me` | any staff | returns user, role, tenant |
| `GET/POST /patients` | admin, practitioner, receptionist | list is tenant-scoped, paginated |
| `GET/PATCH /patients/{id}` | admin, practitioner, receptionist | allow-listed fields only |
| `GET/POST /appointments` | all staff | filter by date |
| `GET/POST /patients/{id}/notes` | practitioner only | field-level encrypted |
| `POST /patients/{id}/documents` | admin, practitioner | returns presigned upload |
| `GET /documents/{id}` | admin, practitioner | presigned download after authorisation check |
| `POST /staff` | clinic admin | invite staff to their clinic only |
| `GET /audit` | clinic admin | their clinic's audit events |

## Non-functional requirements

| Requirement | Target | Why |
|---|---|---|
| Availability | 99.5% | |
| RPO | 1 hour | |
| RTO | 4 hours | |
| Data residency | Australia (`ap-southeast-2`) | |
| Scale | | |

## Compliance drivers

<!-- Privacy Act and APP 11; ISO 27001-aligned controls; ISM alignment at OFFICIAL: Sensitive for the government-funded clinic network. Say what each one actually demands of the design. -->

## Out of scope

<!-- Payments, patient self-service, mobile apps. Say why for each. -->
