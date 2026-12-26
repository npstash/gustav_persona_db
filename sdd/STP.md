# Software Test Plan (STP) — Persona DB

**SDD template version:** 2

## Terms

None.

## Test environment

None. The tests are not written (STP-OI-01).

## 1. Unit tests

None.

## 2. Component tests

| Test | Description | Verifies |
| --- | --- | --- |
| STP-OI-01 | Calls `POST /identify` with valid input and with each error case of section 6.1.1. Expected: the answer of each case as section 6.1.1 gives it. | `POST /identify` |
| STP-OI-01 | Calls `POST /identities` with valid input and with each error case of section 6.1.1. Expected: the answer of each case as section 6.1.1 gives it. | `POST /identities` |
| STP-OI-01 | Calls `POST /identities/{id}/samples` with valid input and with each error case of section 6.1.1. Expected: the answer of each case as section 6.1.1 gives it. | `POST /identities/{id}/samples` |
| STP-OI-01 | Calls `GET /identities` with valid input and with each error case of section 6.1.1. Expected: the answer of each case as section 6.1.1 gives it. | `GET /identities` |
| STP-OI-01 | Calls `GET /identities/{id}` with valid input and with each error case of section 6.1.1. Expected: the answer of each case as section 6.1.1 gives it. | `GET /identities/{id}` |
| STP-OI-01 | Calls `PUT /identities/{id}/metadata` with valid input and with each error case of section 6.1.1. Expected: the answer of each case as section 6.1.1 gives it. | `PUT /identities/{id}/metadata` |
| STP-OI-01 | Calls `GET /identities/{id}/samples/{sample}` with valid input and with each error case of section 6.1.1. Expected: the answer of each case as section 6.1.1 gives it. | `GET /identities/{id}/samples/{sample}` |
| STP-OI-01 | Calls `POST /identities/{id}/merge` with valid input and with each error case of section 6.1.1. Expected: the answer of each case as section 6.1.1 gives it. | `POST /identities/{id}/merge` |
| STP-OI-01 | Calls `DELETE /identities/{id}` with valid input and with each error case of section 6.1.1. Expected: the answer of each case as section 6.1.1 gives it. | `DELETE /identities/{id}` |
| STP-OI-01 | Calls `GET /` with valid input and with each error case of section 6.1.1. Expected: the answer of each case as section 6.1.1 gives it. | `GET /` |

## 3. Functional tests

None.

## 4. Integration tests

None.

## 5. QAS tests

None.

## 6. Manual tests

None.

## 7. Other tests

None.

## 8. Open issues

- **STP-OI-01** — The component tests of section 2 are not written: one component test of each operation of the HTTP API.
