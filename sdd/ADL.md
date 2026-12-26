# Architecture Decision Log (ADL)

**SDD template version:** 2

## Log

The commit ID of each entry below is the last commit of voice_code at the time of the decision. This repository did not exist then.

- 20261114-01 Nestor 40d86ef1d4e4 Persona DB stores voice fingerprints, with or without metadata, and one voice sample for each fingerprint
- 20261114-02 Nestor 40d86ef1d4e4 A web page of the service lets the owner play the samples and edit the metadata
- 20261114-03 Nestor 40d86ef1d4e4 A client gets the metadata of an identity with a fingerprint
- 20261114-04 Nestor 40d86ef1d4e4 The storage is files, with separate files for each identity
- 20261114-05 Nestor 40d86ef1d4e4 The data is not encrypted
- 20261115-01 Nestor 40d86ef1d4e4 Persona DB matches the fingerprints and owns the threshold
- 20261115-02 Nestor 40d86ef1d4e4 Each fingerprint carries the ID of its model; a match uses only fingerprints of the same model
- 20261115-03 Nestor 40d86ef1d4e4 The API has identify, create, add sample, list, read, set metadata, read sample, merge and delete
- 20261115-04 Nestor 40d86ef1d4e4 An identity keeps a limited number of samples
- 20261115-05 Nestor 40d86ef1d4e4 Persona DB is its own project and repository, with the service variant of the SDD
- 20261117-01 Opus-5.5 e6245ade6eb2 A write that fails gives 500 and changes no file of the identity
- 20261218-01 Nestor bdab03229534 A merge keeps all samples of both identities, also more than MAX_SAMPLES
- 20261226-01 Nestor 54f8022642b8 Persona DB joins the Docker network `gustav`, publishes no port and listens for the containers of that network
- 20261226-02 Nestor 54f8022642b8 Each request needs HTTP basic authentication with one login that all clients share
- 20261226-03 Nestor 54f8022642b8 The service gets the login from the credential store of maya-creds
