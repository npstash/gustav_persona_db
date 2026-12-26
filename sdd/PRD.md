# Product Requirements Document (PRD) — Persona DB

**SDD template version:** 2/Service

## Terms

- **Fingerprint:** A list of numbers that a model made from a voice. It is also named voice fingerprint.
- **Identity:** The record of one voice: its fingerprints, its voice samples and its metadata.
- **Metadata:** The data about the person of an identity: a name and free fields.
- **Model:** The speaker model that makes fingerprints. Persona DB has no model.
- **Review:** A person plays the samples of a new voice and gives it a name.
- **Voice sample:** The audio of a voice that is stored with a fingerprint. It is also named sample.

## 1. Goal and context

- **Vision:** Persona DB stores voice fingerprints and the data about the person of each one.

## 4. Scope

### In scope

- A service asks Persona DB whose voice a fingerprint is.
- A person reviews new voices in a web page, plays their samples and gives them a name.

### Out of scope (non-goals)

- Encryption of the data. The data is not encrypted. Encryption is a future option.

## 6. Drivers

None.

## 7. Constraints

- **C-01** — A few hundred identities at most.
- **C-02** — A damaged file affects one identity only.
- **C-03** — Each fingerprint has a voice sample, because the review needs to play it.
- **C-04** — Persona DB holds the voices and the names of persons.
- **C-05** — The service publishes no port. Only the containers of its Docker networks reach it. These containers are trusted: the service has no TLS and one login that all clients share.

## 8. Open issues

None.
