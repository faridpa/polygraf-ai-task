# Confidential On-Prem Deployment of a Proprietary AI Inference Platform

## 1. High-Level System Overview

The central challenge here is straightforward to state but hard to solve: we need to run our proprietary AI models on hardware we do not control, while guaranteeing that nobody outside our organization including the customer's own system administrators can extract, copy, or reverse-engineer the model weights.

Our approach relies on **confidential computing**. Rather than trusting the customer's operating system or hypervisor, we place our trust in the CPU itself. Modern server processors from AMD and Intel offer Trusted Execution Environments (TEEs) that encrypt everything in memory using hardware keys that even the hypervisor cannot access. We deploy our entire inference stack inside one of these protected environments. The models are shipped encrypted, and the decryption keys are only released after the TEE proves cryptographically, to our servers that it is running our unmodified code on genuine hardware.

The system has two halves:

**On the customer's side**, a confidential virtual machine runs inside the TEE. This VM contains our inference engine, a small agent that handles attestation (proving the environment is legitimate), a key management client that receives and manages decryption keys, and a license enforcement module. Encrypted model files sit on the host disk, but they are only ever decrypted inside the protected VM memory never written to disk in plaintext.

**On our side**, we operate a small set of cloud services: an attestation service that validates hardware proofs from the customer's TEE, a key management service backed by hardware security modules (HSMs) that stores the master encryption keys and only releases them to verified environments, a license server that tracks and enforces usage limits, and an update distribution service that delivers new model versions and software patches.

The two halves communicate over mutually authenticated TLS. The customer's network, storage, and administrators are treated as untrusted - the only thing we trust on their side is the CPU hardware itself.

![Br_ Management Flow-2026-02-26-071517.png](https://raw.githubusercontent.com/bucketio/img7/main/2026/02/26/1772090148487-28e64589-734f-42da-ac3e-fd0cbd9da6c2.png)


---

## 2. Core Components — Tech Stack and Security Rationale

### 2.1 The Hardware Foundation: Confidential Computing

Everything in this architecture rests on one capability: hardware-enforced memory isolation. We use either **AMD SEV-SNP** (Secure Encrypted Virtualization - Secure Nested Paging) or **Intel TDX** (Trust Domain Extensions), depending on what the customer's servers support.

What these technologies do, in practical terms, is have the CPU encrypt all memory belonging to our VM with a key that lives inside the processor. The hypervisor, the host OS, other VMs, and even someone with physical access to the RAM modules cannot read what is in our VM's memory. This is the foundation that makes everything else possible without it, any software-only protection could eventually be subverted by someone with root access on the host.

We also use a **virtual TPM** (Trusted Platform Module) inside the confidential VM. During boot, every component - firmware, bootloader, kernel, and our application is measured (hashed) and recorded in the vTPM's registers. These measurements become the fingerprint that proves our code has not been tampered with.

### 2.2 Remote Attestation

Encryption alone is not enough. We need to know, before releasing any keys, that the environment on the customer's machine is genuinely running our unmodified software inside a real TEE, not an emulated one.

This is where remote attestation comes in. The CPU generates a cryptographically signed **attestation report** (called an SNP Report on AMD, or a TDX Quote on Intel). This report is signed by a key embedded in the processor during manufacturing, which chains back to AMD's or Intel's root certificate authority. The report includes the measurements of everything that booted inside the VM, the security settings (whether debug mode is off, whether live migration is disabled), and the platform's firmware version.

Our attestation service receives this report, verifies the signature chain back to the CPU manufacturer, and checks that the measurements match what we expect for our approved software image. Only if everything checks out do we proceed to release keys.

The critical point is that this check is not something the customer can fake without physically replacing the CPU or finding a vulnerability in the silicon itself.

### 2.3 Key Management and Envelope Encryption

We use a two-layer encryption scheme, often called **envelope encryption**:

- Each model file is encrypted with its own randomly generated **Data Encryption Key** (DEK) using AES-256-GCM, which provides both confidentiality and integrity (tamper detection).
- Each DEK is then encrypted ("wrapped") using a **Key Encryption Key** (KEK) that lives in our cloud-based HSMs (hardware security modules - dedicated devices rated to FIPS 140-2 Level 3, meaning the key material physically cannot be exported).

The wrapped DEK is stored alongside the encrypted model file on the customer's disk. This is safe because without the KEK, the wrapped DEK is useless, and the KEK never leaves the HSM. The only way to unwrap the DEK is to go through our KMS, which will only do so for a caller that has passed attestation.

This design gives us operational flexibility: we can rotate keys per model, per customer, or per release without re-encrypting every model artifact from scratch.

### 2.4 Protecting Data at Rest

Model files on the customer's disk are protected at two levels:

1. **Volume-level encryption** - The confidential VM's root filesystem uses LUKS/dm-crypt, with the encryption key sealed to the vTPM's measurements. If someone clones the disk and tries to mount it elsewhere, the vTPM seal breaks and the volume is unreadable.

2. **File-level encryption** - On top of that, each model artifact is individually encrypted with its own DEK as described above. Even if someone defeats the volume encryption (for example, by taking a snapshot while the VM is running), they still only get ciphertext for each model file.

This defense-in-depth means that a disk image, backup tape, or storage snapshot is worthless without the corresponding keys, which are only available inside an attested TEE.

### 2.5 Protecting Data in Transit

All network communication between the enclave and our cloud services uses **TLS 1.3 with mutual authentication** (mTLS). Both sides present certificates, and the enclave's certificate is tied to its attestation identity so we can verify we are talking to a legitimate enclave, not a man-in-the-middle.

Model updates and software patches are delivered as signed container images. The signature is verified inside the enclave before any content is unpacked. Even if someone intercepts the download, they get only encrypted blobs.

For the inference API itself (where the customer sends requests to get predictions), we terminate TLS inside the enclave. This prevents the host network stack from seeing the request or response payloads, which is relevant if the customer's data is also sensitive.

### 2.6 Protecting Data in Use

This is the hardest problem, and the one that confidential computing is specifically designed for.

When the model is loaded into memory for inference, its weights exist in plaintext in RAM, but that RAM is encrypted by the CPU's memory controller. The encryption key is generated and managed entirely within the processor; it is not accessible to software, not even to the hypervisor.

We also configure the VM with **debug and migration disabled** at the hardware policy level. This prevents anyone from attaching a debugger to inspect memory or live-migrating the VM to a different host (which could expose its state during the transfer).

The decrypted model is loaded into a **tmpfs** (in-memory filesystem) inside the TEE, so plaintext never touches persistent storage. If the VM shuts down or loses power, the plaintext is gone, only the encrypted copy on disk remains.

### 2.7 OS and Container Hardening

The operating system inside the confidential VM is built to be as small and immutable as possible. We use a minimal Linux distribution (such as Flatcar Container Linux or Bottlerocket) with a read-only root filesystem, no SSH daemon, no package manager, and no shell access in production builds. The less software running inside the enclave, the smaller the attack surface.

Our inference stack runs as OCI containers inside this minimal OS, orchestrated by containerd. Every boot component, from firmware through the kernel to the container images, is measured and included in the attestation report. If anyone modifies anything in the software stack, the measurements change, attestation fails, and no keys are released.

### 2.8 Inference Serving

For the actual serving of AI models, we use production-grade inference frameworks like **NVIDIA Triton Inference Server** or **vLLM** (for large language models), running entirely inside the TEE.

A key consideration is GPU usage. If the customer's workload requires GPU acceleration, we need GPUs that support confidential computing - currently, NVIDIA's H100 with its Confidential Computing mode is the primary option. This mode extends the TEE's memory encryption to GPU VRAM, keeping model weights protected even on the accelerator. If CC-capable GPUs are not available, we either fall back to CPU-only inference (with a performance penalty) or accept GPU memory as a gap in the trust boundary, which must be explicitly acknowledged in the contract with the customer.

---

## 3. Trust Boundaries

### 3.1 The Chain of Trust

Trust starts in the silicon and extends outward through measured boot:

1. **CPU hardware root key** - Burned into the processor at the AMD or Intel factory. This is the ultimate trust anchor.
2. **Firmware** - Measured at boot time; its hash is recorded in the vTPM.
3. **Bootloader** - Verified by Secure Boot; also measured.
4. **Kernel and initrd** - Measured and recorded.
5. **Root filesystem** - Integrity-checked via dm-verity (a kernel feature that detects any block-level modification).
6. **Application code** (attestation agent, inference runtime, etc.) - Measured as part of the container image hashes.

All of these measurements are bundled into the attestation quote. If any link in this chain is altered, the measurements change, and our attestation service refuses to release keys.

### 3.2 What We Trust and What We Do Not

The architecture draws a sharp line between what is inside the trust boundary and what is outside:

**Inside the trust boundary (trusted):**

- The CPU and its hardware encryption engine
- The software running inside the confidential VM, which we built and whose measurements we verify

**Outside the trust boundary (untrusted):**

- The customer's hypervisor, host OS, and administrative staff
- The customer's network infrastructure
- The physical storage where encrypted model files reside
- Any GPU without confidential computing support

**Trusted with limited scope:**

- Our own cloud services (attestation, KMS, license server) — these hold the authority to release keys, but they never process model data or see plaintext weights. They must be secured and highly available, but they are not in the data path.

![Br_ Customer Flow-2026-02-26-071907.png](https://raw.githubusercontent.com/bucketio/img19/main/2026/02/26/1772090368216-002c4954-9d9f-4e30-b552-d98d1d880729.png)



The practical implication is that a customer administrator with full root access on the host can see encrypted blobs on disk and encrypted traffic on the network, but can never see the model weights in plaintext. The only way to break this guarantee is to compromise the CPU hardware itself.

---

## 4. Initial Deployment

Deploying the system for a new customer involves preparation on our side followed by on-site installation. Here is how each phase works.

### 4.1 What We Prepare Before Shipping Anything

Before anything is installed at the customer site, we do the following in our own build environment:

1. **Build an immutable OS image.** We produce a hardened Linux image that includes only what is needed: the container runtime, our attestation agent, and startup scripts. The image is signed with our Secure Boot keys. We compute and record the exact hash (launch measurement) of this image - this becomes the fingerprint we check during attestation.

2. **Encrypt the model artifacts.** For each model, we generate a fresh AES-256-GCM key (the DEK), encrypt the model weights with it, then wrap the DEK with our master KEK inside the HSM. The encrypted model file and the wrapped DEK are bundled together.

3. **Sign all deliverables.** We sign our OS image and container images using cosign (from the Sigstore project) so the enclave can verify authenticity before using them. We generate a Software Bill of Materials (SBOM) for auditing purposes.

4. **Configure attestation and key-release policies.** We register the expected launch measurement, minimum acceptable firmware versions, and required security settings (debug disabled, migration disabled) in both our attestation service and our KMS. The KMS will refuse to release keys unless all these conditions are met.

5. **Package for delivery.** Everything is bundled into a deployment package: the OS image, encrypted model blobs with wrapped DEKs, container images, and IaC scripts (Terraform modules and Ansible playbooks) to automate the installation.

### 4.2 What Happens at the Customer Site

Installation proceeds step by step:

1. **Validate the hardware.** We confirm the customer's servers have TEE-capable CPUs (AMD EPYC with SEV-SNP, or Intel Xeon Scalable with TDX) and that the firmware is at or above our required version. If the hardware does not meet the requirements, deployment cannot proceed - there is no software workaround for missing hardware features.

2. **Set up network access.** The confidential VM needs outbound HTTPS access to four of our endpoints: attestation, KMS, license, and update services. We work with the customer's network team to allowlist these specific endpoints. No inbound ports need to be opened.

3. **Deploy the confidential VM.** Using the provided Terraform modules, we create the VM on the customer's virtualization platform (KVM/QEMU with SEV-SNP flags, or the customer's VMM if it supports confidential VMs). Secure Boot and vTPM are enabled during provisioning.

4. **Place the encrypted model files.** The encrypted model bundles are copied to a designated storage volume on the host and mounted read-only into the confidential VM. We verify checksums against the signed manifest to confirm nothing was corrupted or tampered with during transfer.

5. **Boot and attest.** On first boot, our attestation agent generates a hardware attestation report and sends it to our cloud attestation service. The service validates the report's signature, checks the measurements against our expected values, and verifies the security flags.

6. **Receive decryption keys.** Once attestation succeeds, our KMS releases the wrapped DEKs to the key management client inside the enclave, encrypted under a session key established during the attestation handshake. The client unwraps the DEKs in enclave memory.

7. **Load models and start serving.** The decryption module reads the encrypted model files from the mounted volume, decrypts them into an in-memory filesystem (tmpfs), and passes them to the inference runtime. The API gateway starts accepting requests.

8. **Activate the license.** The license engine contacts our license server to check out a license for this deployment, beginning the contracted usage period.

9. **Health check.** The customer's monitoring can hit the API gateway's health endpoint to confirm the service is operational. We recommend the customer run a set of test inference requests as part of acceptance testing.

The entire process - from starting the Terraform apply to having a running, licensed inference endpoint - is designed to take under an hour for a straightforward environment.

---

## 5. Distribution - Getting Updates to the Customer

### 5.1 Updating Models

When a new version of a model is ready, the process mirrors the initial encryption and signing workflow:

1. We encrypt the new model with a fresh DEK, wrap the DEK with the KEK, sign the resulting OCI image layer, and push it to our update registry.
2. The update agent inside the enclave periodically checks the registry for new versions (or receives a push notification, depending on the customer's preference). It downloads the signed, encrypted image over TLS.
3. The agent verifies the signature to confirm the update came from us and has not been altered. The encrypted bundle is staged on the host's update cache - still encrypted & useless without the new DEK.
4. During a maintenance window (or via a rolling update if there are multiple enclave instances), the enclave restarts with the updated image, re-attests (the attestation policy must be updated on our side beforehand to accept the new measurements), receives the new DEK, and loads the new model.
5. If the new model fails health checks after loading, the enclave falls back to the previous version, whose encrypted files and wrapped DEK are still on disk.

### 5.2 Updating Software

Software updates - whether to the OS, the inference runtime, or any supporting services - follow a similar pattern:

- **OS updates** use an A/B partition scheme. The new OS image is written to the inactive partition. On reboot, the system boots from the new partition. Because the image has a new measurement, we must first update our attestation policy to accept it. If the boot fails or attestation does not pass, the system reverts to the previous partition.
- **Container image updates** are pulled as signed OCI images, verified, and swapped in. Again, the new image digests must be registered in our attestation policy first.

### 5.3 Handling Air-Gapped Environments

Some customers have strict rules against outbound internet access. For these environments:

- Updates are delivered on encrypted, signed media (USB, secure file transfer appliance, etc.) and loaded manually.
- Attestation can work through a vendor-provided on-prem relay that connects to our cloud during scheduled maintenance windows, or through pre-provisioned time-limited attestation tokens that are renewed periodically.
- This is workable but adds operational friction. Update freshness and real-time license enforcement are weaker in these setups, which is a trade-off we discuss openly with the customer during contract negotiations.

---

## 6. Licensing - Enforcing Usage Constraints

Because the license enforcement engine runs inside the TEE, the customer cannot modify it without breaking attestation and losing access to the decryption keys. This gives us strong enforcement guarantees without needing a separate physical licensing dongle.

### 6.1 What We Can Enforce

- **Time limits.** The license has an expiration date. The enclave must renew its license lease by checking in with our license server before the lease expires. If it cannot renew (because the contract ended or the network is down past a grace period), the inference runtime shuts down gracefully.
- **Instance limits.** Each enclave registers with a unique cryptographic identity during attestation. Our license server counts the number of active identities per customer and refuses to issue new leases beyond the agreed limit.
- **Throughput caps.** The API gateway inside the enclave enforces request-rate limits defined in a vendor-signed policy document. Because the policy is verified inside the TEE, the customer cannot modify the rate limits.
- **Model entitlements.** The KMS key-release policy controls which model DEKs a customer is authorized to receive. A customer on a basic tier simply does not get the keys for premium models - there is nothing to hack on their end.
- **Geographic restrictions.** Where needed, attestation can incorporate platform identifiers or IP-based geolocation checks.

### 6.2 How It Works in Practice

The enclave sends a heartbeat to our license server at a regular interval (typically hourly). The server responds with a signed lease token (a JWT with an expiry timestamp). If the enclave loses connectivity, a configurable grace period (commonly 72 hours, but adjustable per contract) allows continued operation. After the grace period, the inference runtime stops accepting new requests, drains any in-flight work, securely erases the decryption keys from memory, and shuts down.

For air-gapped deployments, we issue pre-signed, time-limited license tokens that the enclave validates locally using our public key. These tokens need to be renewed periodically - quarterly, for example - which requires either brief network access or physical delivery of new token files.

### 6.3 When a License Violation Occurs

The response is deliberate and non-destructive. The system does not delete the customer's data or corrupted anything. It simply stops serving inference:

1. If the license check fails but the grace period has not expired, the system logs a warning and continues operating while retrying.
2. Once the grace period expires, it stops accepting new requests, finishes processing any in-progress requests, securely wipes the keys from memory, and reports the status back to our license server (if reachable).

The encrypted model files remain on disk - they are the customer's data in the sense that they were legitimately delivered. But without valid keys, they cannot be used.

---

## 7. Assumptions and Open Questions

### 7.1 Assumptions We Are Making

1. **The customer's hardware supports confidential computing.** This is a hard requirement. Without AMD SEV-SNP or Intel TDX, the architecture does not work. We need to verify hardware compatibility before committing to a deployment.

2. **Model weights fit in available TEE memory.** Decrypted models live entirely in enclave RAM. Very large models (hundreds of gigabytes) require proportionally large VMs. If a model exceeds available memory, we would need to explore sharding across multiple enclaves or model-parallel strategies, which adds significant complexity.

3. **If GPU inference is needed, confidential computing GPUs are available.** Currently, NVIDIA's H100 with CC mode is the main option. Without it, GPU memory sits outside the trust boundary, and model weights in VRAM could theoretically be accessed by the host. This is the biggest practical gap in the architecture for GPU-heavy workloads on older hardware.

4. **Our own cloud services are secure and highly available.** If our attestation or KMS service goes down for an extended period, new deployments stall and existing ones will eventually lose their license lease. We must design and operate these services with at least 99.9% uptime.

### 7.2 Open Questions and Risks to Resolve

1. **What availability SLA does the customer expect for the inference service?** This drives decisions about redundancy (should we run multiple enclaves behind a load balancer?), the length of the license grace period, and whether updates can happen during a maintenance window or need to be zero-downtime.

2. **How do we handle future side-channel attacks against TEEs?** These technologies are still relatively young, and researchers continue to find vulnerabilities. We need a clear patch-management agreement with the customer: critical firmware updates must be applied within a defined window, and the customer must accept that refusal to patch could result in suspended key release.

3. **What happens at contract termination?** We need a clean decommissioning process. On our side, we revoke the KEKs and revoke the license. The encrypted model blobs on the customer's disk become permanently inaccessible garbage. Optionally, the enclave can be instructed to zeroize its memory and halt.

4. **What compliance frameworks apply?** SOC 2, ISO 27001, FedRAMP, HIPAA, and others may impose additional requirements around logging, access control, audit trails, or data residency that would affect the design.

5. **How often will models be updated?** Daily updates require a robust, automated pipeline and sufficient bandwidth. Quarterly updates can be handled more manually. The cadence affects both the engineering investment in the update pipeline and the customer's operational burden.

6. **Does the customer's data also need protection?** This document focuses on protecting our model IP. But if the customer's inference inputs and outputs are also sensitive (medical records, financial data, etc.), we may need to extend the confidentiality guarantees to cover the data flowing through the API, which the TEE already provides to a degree but may need specific contractual and technical handling.
