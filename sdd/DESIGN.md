# Design — Persona DB

This project uses the service variant of the SDD process. Section 6 defines the required behaviour of the service.

Not implemented: this document is the design before the implementation. It defines only the API and the data rules. The inside of the service is not designed yet. The open work is in the [GitHub issues](https://github.com/npstash/gustav_persona_db/issues).

## 1. Overview

Persona DB stores voice fingerprints and the data about the person of each one. A service asks it whose voice a fingerprint is. A person reviews new voices in a web page, plays their samples and gives them a name.

## 2. Architectural drivers

- Functional requirements: none. This project has no SRS.
- Quality attributes: none defined. This project has no QAS.
- Constraints:
  - A few hundred identities at most. File storage is sufficient.
  - Each identity has its own files. A damaged file affects one identity only.
  - The data is not encrypted. Encryption is a future option.
  - Each fingerprint has a voice sample, because the review needs to play it.
  - The service listens on `127.0.0.1` only, with no TLS and no authentication.

## 3. System context (C4 level 1)

System boundary: the Persona DB service and its data folder.

```mermaid
flowchart TD
    A[Audio service<br/><i>client</i>] -->|identify, submit; HTTP| P[Persona DB<br/><i>this system</i>]
    U[Owner<br/><i>person</i>] -->|review in a browser, HTTP| P
```

- **Audio service:** asks for the identity of a fingerprint. It submits fingerprints and voice samples.
- **Owner:** plays the samples of an identity and edits its metadata.

## 4. Containers (C4 level 2)

```mermaid
flowchart TD
    A[Audio service] -->|JSON, HTTP| S
    U[Owner] -->|browser, HTTP| S
    subgraph P[Persona DB]
        S[Persona DB service<br/><i>Docker container</i>] --> D[(Data folder<br/><i>files, one folder for each identity</i>)]
    end
```

- **Persona DB service:** the API, the match of fingerprints, the review web page.
- **Data folder:** the identities. It is a folder of the host, mounted into the container.

## 5. Components (C4 level 3)

**MISSING:** the components are not designed yet ([#1](https://github.com/npstash/gustav_persona_db/issues/1)).

## 6. Interfaces

### 6.1 Container interfaces

#### 6.1.1 HTTP API

HTTP on SERVICE_HOST (`127.0.0.1`), port SERVICE_PORT (38446). No authentication. JSON bodies, except the audio.

| Operation | Description |
| --- | --- |
| `POST /identify` | Body: `model`, `fingerprint`. Answer: `identity` (ID), `metadata` and `score` of the best match, or `identity` `null` when no score reaches MATCH_THRESHOLD. |
| `POST /identities` | Body: `model`, `fingerprint`, and the audio of the voice sample. Makes a new identity with no metadata. Answer `201` with the identity ID. |
| `POST /identities/{id}/samples` | Body: `model`, `fingerprint`, and the audio. Adds a fingerprint with its sample to the identity. With MAX_SAMPLES (5) samples already stored, the service does not store it and answers `200` with `stored` `false`. |
| `GET /identities` | The list of the identities: ID, metadata, number of samples, time of the first and the last sample. |
| `GET /identities/{id}` | One identity, with the list of its samples. |
| `PUT /identities/{id}/metadata` | Body: `name` and free fields. Replaces the metadata. |
| `GET /identities/{id}/samples/{sample}` | The audio of one sample. |
| `POST /identities/{id}/merge` | Body: `other` (identity ID). Moves the samples and fingerprints of `other` into this identity and deletes `other`. The merged identity can have more than MAX_SAMPLES (5) samples. |
| `DELETE /identities/{id}` | Deletes the identity with its files. |
| `GET /` | The review web page (section 6.1.2). |
| Errors | `400` for a bad request, `404` for an unknown identity or sample, `500` when the service cannot write the files of an identity. A write that fails changes no file of the identity. |

Rules:

- A fingerprint is a list of numbers. `model` is the ID of the model that made it.
- The service compares a fingerprint only with fingerprints of the same model.
- The service owns the match rule and its threshold. A client does not match fingerprints itself.
- An identity can have no metadata. Such an identity is a voice that nobody reviewed yet.
- The service does not make fingerprints. It has no speech model.

#### 6.1.2 Review web page

- The page lists the identities. Identities with no metadata come first.
- The owner plays each sample of an identity.
- The owner edits the name and the free fields of an identity.
- The owner merges two identities of one person.
- The owner deletes an identity.

### 6.2 Component interfaces

**MISSING:** the components are not designed yet (section 5, [#1](https://github.com/npstash/gustav_persona_db/issues/1)).

## 7. Key flows

```mermaid
sequenceDiagram
    participant A as Audio service
    participant P as Persona DB
    participant U as Owner
    A->>P: POST /identify (fingerprint)
    P-->>A: no match
    A->>P: POST /identities (fingerprint, sample)
    P-->>A: new identity ID
    U->>P: open the review page
    U->>P: play the sample, set the name
    A->>P: POST /identify (fingerprint of the same voice)
    P-->>A: identity, metadata, score
```

## 8. Data model

- One folder for each identity in the data folder.
- The folder holds the metadata, each fingerprint with the ID of its model, and each voice sample.
- A write changes only the files of one identity.
- **MISSING:** the file formats ([#1](https://github.com/npstash/gustav_persona_db/issues/1)).

## 9. Deployment

- The target environment: ASUS NUC 15 Pro+, Intel Core Ultra 5 225H, 32 GB, Ubuntu Server 26.04 LTS, Docker Engine with the rootful daemon.
- One Docker container on the target host, with the host network.
- `compose.yaml` of this project defines the container, with the restart policy `unless-stopped`.
- The image holds the code. `prepare.sh` of this project makes the host folders and files. `deploy.sh` of the deployment project deploys the image of a release.

## 10. Architecture decisions

The decisions are in [ADL.md](ADL.md). This project has no ADR.

## 11. Open issues

- **MISSING:** the components, the file formats, the technology of the web page ([#1](https://github.com/npstash/gustav_persona_db/issues/1)).
- **MISSING:** the match rule and the default of MATCH_THRESHOLD. They depend on the speaker model, which is not selected yet ([#5](https://github.com/npstash/gustav_persona_db/issues/5)).
- After a change of the speaker model, the stored fingerprints do not match new ones. A new fingerprint for each stored sample needs the audio service. This is not designed ([#6](https://github.com/npstash/gustav_persona_db/issues/6)).

## 12. Default values

| Name | Default | Unit | Configuration key | Meaning |
| --- | --- | --- | --- | --- |
| SERVICE_HOST | `127.0.0.1` | — | **MISSING** ([#7](https://github.com/npstash/gustav_persona_db/issues/7)) | Address that the service listens on |
| SERVICE_PORT | 38446 | — | **MISSING** ([#7](https://github.com/npstash/gustav_persona_db/issues/7)) | Port of the service |
| MATCH_THRESHOLD | **MISSING** ([#5](https://github.com/npstash/gustav_persona_db/issues/5)) | — | **MISSING** ([#7](https://github.com/npstash/gustav_persona_db/issues/7)) | Minimum score of a match |
| MAX_SAMPLES | 5 | samples | **MISSING** ([#7](https://github.com/npstash/gustav_persona_db/issues/7)) | Maximum number of samples of one identity after an add of a sample. A merge keeps all samples |
