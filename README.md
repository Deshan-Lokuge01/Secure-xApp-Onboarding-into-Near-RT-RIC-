<h1 align="center">
  <img src="images/onboarding_architecture.png" width="78%" alt="Secure xApp onboarding architecture" />
  <br/>
  Secure xApp Onboarding into Near-RT RIC
</h1>

<p align="center">
  <img src="https://img.shields.io/badge/O--RAN-Near--RT%20RIC-red" alt="O-RAN Near-RT RIC" />
  <img src="https://img.shields.io/badge/GPG-Descriptor%20Integrity-blue" alt="GPG" />
  <img src="https://img.shields.io/badge/Cosign-Image%20Signing-purple" alt="Cosign" />
  <img src="https://img.shields.io/badge/SPIFFE%2FSPIRE-Workload%20Identity-green" alt="SPIFFE SPIRE" />
  <img src="https://img.shields.io/badge/X.509-SVID-orange" alt="X.509 SVID" />
  <img src="https://img.shields.io/badge/Kubernetes-Workload%20Orchestration-326CE5" alt="Kubernetes" />
</p>

---

## Project Overview

This repository documents the implementation of a **secure xApp onboarding pipeline for the O-RAN Near-Real-Time RAN Intelligent Controller (Near-RT RIC)**.

The implementation establishes a Zero-Trust onboarding process in which an xApp package is cryptographically verified before deployment, and the running workload must prove its identity before receiving a short-lived X.509 SPIFFE Verifiable Identity Document (SVID).

The pipeline combines:

- **GPG** to authenticate and verify the integrity of the xApp descriptor archive.
- **Cosign** to verify the integrity and authenticity of the xApp container image.
- **Kubernetes and Helm** to deploy the verified xApp.
- **SPIFFE/SPIRE** to attest the Kubernetes workload and issue its runtime identity.
- **cert-manager** to sign certificates issued through the SPIRE trust domain.
- **SPIRE CSI Driver** to deliver the SVID and trust bundle to the xApp pod.

The implementation is organized around three trust domains: the **Solution Provider**, the **Service Management and Orchestration (SMO) platform**, and the **Near-RT RIC**.

> **Scope:** This repository focuses on secure onboarding and workload identity attestation. Runtime threat detection, automated xApp containment, and the wider ZT-XGuard framework are outside the scope of this repository.

## Architecture

<div align="center">
  <img src="images/onboarding_architecture.png" alt="Solution Provider, SMO and Near-RT RIC architecture" width="95%" />
  <br/>
  <em>Figure 1. Secure xApp onboarding architecture across the Solution Provider, SMO and Near-RT RIC.</em>
</div>


### 1. Solution Provider

The Solution Provider prepares and signs the xApp artifacts.

- Builds the xApp container image.
- Pushes the image to the Near-RT RIC's private container registry.
- Signs the container image artifact using Cosign.
- Packages the xApp descriptor files into a compressed archive.
- Signs the descriptor archive using GPG, producing a detached `.asc` signature.
- Transfers the descriptor archive and its signature to the SMO through the designated management channel.

The descriptor package contains the xApp deployment metadata, including the xApp name, version and container image reference. The GPG public key and Cosign verification key are exchanged with the SMO through a trusted out-of-band channel before onboarding.

<div align="center">
  <img src="images/solution_provider_workflow.png" alt="Solution Provider artifact preparation and signing workflow" width="95%" />
  <br/>
  <em>Figure 2. Artifact preparation, image signing, descriptor packaging and transfer at the Solution Provider.</em>
</div>

### 2. SMO — Zero-Trust Ingestion Gateway

The SMO acts as the onboarding trust gateway. It hosts:

- `secure-ingestion.sh` — the ingestion and verification pipeline.
- A trusted key store containing the Solution Provider's public verification keys.
- A quarantine/incoming workspace for received packages.
- ChartMuseum — the Helm chart repository.
- Keylime Verifier and Registrar components used by the wider testbed's infrastructure-attestation setup.

The SMO does not accept a package merely because it was received from a known network location. The package must pass the cryptographic verification gates.

#### Four verification and orchestration gates

| Gate | Operation | Purpose |
|---|---|---|
| **Gate 1** | GPG signature verification | Confirms that the descriptor archive was signed by the trusted Solution Provider and has not been modified. |
| **Gate 2** | Extraction and descriptor parsing | Extracts the archive and reads the xApp name, version and image reference from the descriptor. |
| **Gate 3** | Cosign image verification | Verifies the xApp container image artifact against the trusted Cosign public key. |
| **Gate 4** | Parallel orchestration | Generates and uploads the Helm chart, and creates the corresponding SPIRE workload registration entry on the Near-RT RIC. |

If GPG verification fails, the pipeline stops before descriptor processing or deployment orchestration. A package that fails verification must not proceed to the RIC.

<div align="center">
  <img src="images/smo_ingestion_results.png" alt="Successful SMO ingestion pipeline output" width="95%" />
  <br/>
  <em>Figure 3. Successful SMO ingestion showing the GPG, descriptor parsing and Cosign verification gates.</em>
</div>

### 3. Near-RT RIC — Deployment and Workload Identity

The Near-RT RIC hosts the Kubernetes-based O-RAN platform and the components required for workload attestation:

- O-RAN Near-RT RIC platform components in the `ricplt` namespace.
- xApp workloads in the `ricxapp` namespace.
- SPIRE Server and SPIRE Agent components in the `spire-system` namespace.
- SPIRE CSI Driver.
- cert-manager and the `spire-ca-issuer` ClusterIssuer.
- A private Docker registry.
- `registration.sh` — the RIC-side xApp deployment script.

The verified Helm chart is stored in ChartMuseum on the SMO. The RIC-side registration procedure retrieves the chart and deploys or upgrades the xApp.

---

## End-to-End Secure Onboarding Procedure

The implemented lifecycle consists of four phases:

1. Cryptographic Packaging
2. Zero-Trust Gateway Verification
3. Infrastructure Bootstrapping
4. Deployment and Workload Attestation

### Phase 1 — Cryptographic Packaging at the Solution Provider

#### 1.1 Build and publish the xApp image

The Solution Provider builds the xApp container image and pushes it to the Near-RT RIC's private Docker registry. The image is signed using Cosign so that the receiving side can verify that it is the expected artifact.

The registry reference and image version are included in the xApp descriptor.

#### 1.2 Sign the container image with Cosign

Cosign is used to provide cryptographic integrity verification for the container image. The SMO uses the pre-trusted Cosign public key to verify the image artifact during ingestion.

The implementation uses offline-capable signing/verification so that verification does not depend on an external transparency-log service in the lab environment.

#### 1.3 Package and sign the xApp descriptors with GPG

The descriptor files (including the xApp schema and configuration/descriptor JSON files) are packaged into a `.tar.gz` archive. The Solution Provider signs the archive with its private GPG key, creating a detached ASCII-armoured signature file:

```text
dos-detector-descriptor.tar.gz
dos-detector-descriptor.tar.gz.asc
```

The corresponding GPG public key must already be trusted by the SMO. Public-key exchange is performed through a trusted out-of-band channel; the private signing keys remain with the Solution Provider.

#### 1.4 Transfer the signed descriptor package

Only the descriptor archive and its detached signature are transferred to the SMO's incoming directory. The container image is maintained in the RIC's private registry and is verified separately through the Cosign process.

Example transfer pattern:

```bash
scp dos-detector-descriptor.tar.gz \
    dos-detector-descriptor.tar.gz.asc \
    <smo-user>@<smo-host>:~/Desktop/vault/incoming/
```

<div align="center">
  <img src="images/solution_provider_workflow.png" alt="Solution Provider packaging and transfer workflow" width="95%" />
  <br/>
  <em>Figure 4. Solution Provider workflow.</em>
</div>

### Phase 2 — Zero-Trust Gateway Verification at the SMO

The SMO executes the secure ingestion script with the provider identifier and descriptor archive.

```bash
./secure-ingestion.sh sp1 dos-detector-descriptor.tar.gz
```

The script processes the package through the following gates.

#### Gate 1 — GPG origin and signature verification

- Loads the trusted Solution Provider public key from the SMO key store.
- Verifies the detached `.asc` signature against the received descriptor archive.
- Rejects the package if the signature is invalid, missing or does not match the archive.

This gate protects the descriptor package against unauthorized modification and impersonation of the trusted provider.

#### Gate 2 — Payload extraction and descriptor parsing

After successful GPG verification:

- The archive is extracted into the ingestion workspace.
- The xApp descriptor is parsed.
- The xApp name, version, chart metadata and target image reference are obtained.
- The values are checked before the deployment artifacts are generated.

For the demonstrated onboarding example, the xApp is `dos-detector`, version `1.0.1`.

#### Gate 3 — Container image integrity verification

The SMO verifies the container image artifact using Cosign and the pre-trusted public verification key. The image verification ensures that the image referenced by the descriptor is the expected signed artifact.

A failed image verification prevents the package from proceeding to deployment orchestration.

#### Gate 4 — Helm and SPIRE orchestration

After the package passes the verification gates, the SMO performs the orchestration tasks:

**Helm chart generation**

The final implementation generates the Helm chart directly rather than relying on the O-RAN DMS CLI, which proved unreliable in the lab environment. The generated chart includes:

- A Kubernetes ServiceAccount for the xApp.
- A Deployment for the xApp workload.
- The SPIRE CSI volume/socket integration.
- An init container used to obtain the workload SVID.
- A shared volume through which the init container makes the SVID material available to the main container.

The chart is uploaded to the SMO's ChartMuseum repository.

**SPIRE registration entry creation**

The SMO creates a registration entry on the Near-RT RIC's SPIRE Server. The entry binds the expected SPIFFE ID to the Kubernetes workload selectors.

For the demonstrated `dos-detector` workload:

```text
SPIFFE ID:
spiffe://oran.fyp.local/ns/ricxapp/sa/dos-detector
```

The registration entry uses three independent selectors:

```text
k8s:ns:ricxapp
k8s:sa:dos-detector
k8s:pod-label:app:dos-detector
```

All three selectors must match the pod metadata. A workload that does not match the registered namespace, ServiceAccount and pod label must not receive the corresponding SVID.

<div align="center">
  <img src="images/smo_spire_entry_workflow.png" alt="SMO and SPIRE registration workflow" width="90%" />
  <br/>
  <em>Figure 5. SMO-side SPIRE registration and orchestration workflow.</em>
</div>

### Phase 3 — Infrastructure Bootstrapping on the Near-RT RIC

Before workload identity can be issued, the SPIRE trust infrastructure must be available.

#### 3.1 Configure cert-manager as the certificate authority

cert-manager is deployed in the Kubernetes cluster and configured with a self-signed ClusterIssuer named:

```text
spire-ca-issuer
```

This issuer acts as the Operator CA for the SPIRE trust domain. SPIRE is configured to use cert-manager as its upstream certificate authority.

The CA trust bundle is distributed to the workloads and the relevant Near-RT RIC platform component(s), enabling certificate-chain validation for mutual TLS.

#### 3.2 Deploy SPIRE components

The SPIRE deployment consists of:

- **SPIRE Server** — maintains the trust domain and workload registration entries.
- **SPIRE Agent** — runs on the Kubernetes nodes and performs node/workload attestation.
- **SPIRE CSI Driver** — exposes the Workload API socket and supports delivery of workload identity material to pods.

The components are deployed in the `spire-system` namespace.

#### 3.3 Perform SPIRE node attestation

The SPIRE Agent uses the Kubernetes PSAT (`k8s_psat`) node-attestor plugin:

1. The agent obtains a Kubernetes Projected Service Account Token (PSAT).
2. The agent presents the token to the SPIRE Server.
3. The server validates the token through the Kubernetes TokenReview API.
4. Once node attestation succeeds, the agent establishes a secure mTLS channel with the SPIRE Server.

This establishes the authenticated communication channel required for subsequent workload attestation.

### Phase 4 — xApp Deployment and Workload Attestation

#### 4.1 Trigger RIC-side registration and deployment

After the SMO has completed ingestion and orchestration, the RIC-side deployment procedure is executed:

```bash
./registration.sh dos-detector 1.0.1
```

The script:

- Adds or updates the SMO's ChartMuseum Helm repository.
- Cleans up orphaned ServiceAccounts where required.
- Installs or upgrades the xApp using the generated Helm chart.
- Deploys the xApp into the `ricxapp` namespace.

The final implementation retains this RIC-side trigger as a separate operational step between the SMO and the Near-RT RIC.

#### 4.2 Wait for the SPIRE Workload API socket

When the xApp pod starts, its init container waits for the SPIRE CSI Driver to expose the Workload API socket at:

```text
/run/spire/sockets/spire-agent.sock
```

The implementation uses a custom pre-packaged `spire-fetcher` image containing the SPIRE Agent binary. This avoids downloading the binary from GitHub during pod startup.

#### 4.3 Perform workload attestation

The init container invokes the SPIRE Workload API to request an X.509 SVID:

```bash
spire-agent api fetch x509
```

The SPIRE Agent inspects the pod's Kubernetes metadata, including:

- Namespace
- ServiceAccount
- Pod labels
- Workload/cgroup information

The metadata is compared with the pre-created SPIRE registration entry. The `dos-detector` pod receives an identity only when all registered selectors match.

#### 4.4 Issue and deliver the X.509 SVID

After successful workload attestation:

1. The workload identity flow generates a private key and a Certificate Signing Request (CSR).
2. The CSR contains the workload's SPIFFE ID in the Subject Alternative Name (SAN).
3. The CSR is forwarded through the SPIRE Server to cert-manager.
4. cert-manager signs the certificate using the configured `spire-ca-issuer`.
5. SPIRE returns the signed X.509 SVID and trust bundle.
6. The SPIRE Agent delivers the identity material to the init container through the Workload API socket.
7. The init container writes the identity files into the shared volume mounted at `/svid-data`.

The generated files are:

```text
/svid-data/
├── svid.0.pem
├── svid.0.key
└── bundle.0.pem
```

The main xApp container can then use the short-lived X.509 SVID and trust bundle to authenticate to Near-RT RIC platform services, including the RIC AppMgr, using mutual TLS.

<div align="center">
  <img src="images/near_rt_ric_workload_attestation.png" alt="Near-RT RIC workload attestation and SPIRE registration selectors" width="90%" />
  <br/>
  <em>Figure 6. Near-RT RIC workload attestation configuration.</em>
</div>

<div align="center">
  <img src="images/xapp_deployment_attestation_results.png" alt="Successful xApp deployment and workload attestation output" width="95%" />
  <br/>
  <em>Figure 7. Successful xApp deployment and workload attestation.</em>
</div>

---

## Security Validation

### Descriptor tampering / Man-in-the-Middle simulation

A deliberate tampering test was performed to validate the GPG verification gate.

1. A legitimate descriptor archive was prepared and signed by the Solution Provider.
2. The descriptor content was modified after signing.
3. The modified archive was repackaged using the original filename.
4. The original detached GPG signature was retained.
5. The modified archive and signature were placed in the SMO's incoming directory.
6. The SMO ingestion pipeline was executed.

**Observed result:** Gate 1 detected the GPG signature mismatch and rejected the package. The pipeline stopped before descriptor parsing, image verification or deployment orchestration. The unverified artifacts were purged from the incoming/quarantine workspace.

<div align="center">
  <img src="images/gpg_integrity_tampering_test.png" alt="GPG verification rejects a tampered descriptor archive" width="95%" />
  <br/>
  <em>Figure 8. GPG Gate 1 rejects a tampered descriptor archive.</em>
</div>

### Successful onboarding validation

The successful test run demonstrated that:

- The descriptor archive passed GPG verification.
- The descriptor was extracted and parsed.
- The container image passed Cosign verification.
- The Helm chart and SPIRE registration entry were generated.
- The xApp was deployed in the `ricxapp` namespace.
- The workload matched the registered SPIRE selectors.
- SPIRE issued a short-lived X.509 SVID and trust bundle to the workload.

<div align="center">
  <img src="images/smo_ingestion_results.png" alt="Successful cryptographic verification at the SMO" width="95%" />
  <br/>
  <em>Figure 9. Successful cryptographic verification at the SMO.</em>
</div>

<div align="center">
  <img src="images/trusted_onboarding_results.png" alt="Successful SPIRE registration and onboarding result" width="95%" />
  <br/>
  <em>Figure 10. Successful SPIRE registration and trusted onboarding result.</em>
</div>

---

## Implementation Challenges and Resolutions

| Challenge | Resolution |
|---|---|
| SPIRE init container attempted to download the SPIRE Agent binary from GitHub at pod startup. This failed when the RIC VM restarted without Internet connectivity. | Built a custom, pre-packaged `spire-fetcher` image containing the SPIRE Agent binary and stored it in the local registry. |
| The initial SPIRE registration entry used a combined selector expression that did not match the pod metadata as expected. | Replaced it with three separate, exact selectors for namespace, ServiceAccount and pod label. |
| The O-RAN DMS CLI was unreliable in the lab environment. | Generated the Helm chart directly from the validated xApp descriptor and uploaded it to ChartMuseum. |

The selector correction is particularly important: the registration entry must use the selector syntax supported by the Kubernetes workload attestor, and the pod metadata must match every selector.

---

## Security Properties

| Security property | How the onboarding pipeline contributes |
|---|---|
| **Integrity** | GPG verifies the descriptor archive; Cosign verifies the container image artifact. |
| **Authenticity** | Verification is performed against public keys trusted in advance through an out-of-band exchange. |
| **Workload identity** | SPIRE attests the Kubernetes workload and binds its identity to the registered SPIFFE ID and selectors. |
| **Confidentiality in transit** | The issued X.509 SVID and trust bundle enable mutual TLS with supported RIC platform services. |
| **Availability** | The onboarding checks help prevent untrusted or tampered artifacts from being deployed. They do not, by themselves, guarantee service availability or provide runtime DoS containment. |

## Technology Stack

| Component | Role |
|---|---|
| GPG / GnuPG | Descriptor archive signing and verification |
| Cosign | Container image artifact signing and verification |
| Kubernetes / kubeadm | Near-RT RIC workload orchestration |
| Helm | xApp deployment packaging |
| ChartMuseum | Helm chart repository on the SMO |
| SPIFFE / SPIRE | Node and workload identity attestation |
| cert-manager | X.509 certificate signing and trust-chain management |
| SPIRE CSI Driver | Workload API socket and SVID delivery |
| Docker Engine | Container image build and registry workflow |
| O-RAN SC Near-RT RIC | Target xApp platform |

## Repository Contents

```text
Secure-xApp-Onboarding-into-Near-RT-RIC/
├── README.md
└── images/
    ├── onboarding_architecture.png
    ├── solution_provider_workflow.png
    ├── smo_spire_entry_workflow.png
    ├── smo_ingestion_results.png
    ├── trusted_onboarding_results.png
    ├── gpg_integrity_tampering_test.png
    ├── near_rt_ric_workload_attestation.png
    ├── xapp_deployment_attestation_results.png
    └── spire_workload_identity_results.png
```

## Notes

- The example xApp used in the demonstrated workflow is `dos-detector`, version `1.0.1`.
- The SPIFFE ID and Kubernetes selectors shown above are from the implemented testbed.
- Hostnames, IP addresses, credentials and private signing keys are intentionally not included.
- The deployment scripts and configuration files are environment-specific; the commands above document the demonstrated invocation, not a universal installation procedure.
- The implementation report describes the final pipeline as using manual Helm chart generation, three independent SPIRE selectors and an offline-capable `spire-fetcher` image. These are the final resolutions adopted after earlier iterations.

---

## References

1. O-RAN Working Group 11, *Study on Security for Near Real Time RIC and xApps*, O-RAN ALLIANCE, Technical Report TR.0-R004-v06.00, October 2025.
2. Cloud Native Computing Foundation, *The SPIFFE Project: Secure Production Identity Framework for Everyone*, https://spiffe.io/.
3. Secure xApp onboarding implementation and validation, *Threat Containment Strategies for Compromised xApps in Open RAN*, Section 4.4, pp. 34–42.

---

<p align="center">
  <b>Secure xApp Onboarding | O-RAN Near-RT RIC | Zero-Trust Workload Identity</b>
</p>
