# Example: Microsoft Intune SCEP certificate deployment

[All examples](README.md) · [After Effects reference](../skills/animated-motion-technical-diagrams/references/tier-4-after-effects.md)

## Input

```text
Create an animated technical diagram explaining the Microsoft Intune
Certificate Deployment flow using SCEP, including the Intune service,
Certificate Connector, NDES server, Certificate Authority, and end-user
device. Show the complete certificate request and delivery process.
```

## Supported scope and assumptions

This example shows the logical enrollment flow for an Intune-managed device using **SCEP with a Microsoft AD CS Enterprise CA**. The Certificate Connector and Intune SCEP policy module are installed on the NDES server; they are separate logical roles in the diagram, not a separate certificate-relay server.

The issuing CA is on a different server. This is not a standalone-CA, third-party-CA, Cloud PKI, or PKCS/PFX deployment recipe. The device has the required trusted root certificate profile; the SCEP profile references that trusted profile. Certificate templates, supported server versions, permissions, reachable NDES endpoint, TLS, and current strong-mapping requirements must be configured according to Microsoft documentation.

The diagram deliberately abstracts reverse proxies, SCEP discovery exchanges, polling, retries, renewal, and platform-specific storage details. It is an end-to-end logical explanation, not a packet capture or a deployment checklist.

## Roles and the important correction

| Component | Responsibility |
| --- | --- |
| Intune service | Deliver trusted certificate/SCEP profiles and the protected challenge; receive connector reporting |
| End-user device | Generate its key pair and CSR, present the challenge, receive/install the certificate |
| NDES | Accept the SCEP request, invoke validation, submit an accepted request to the CA, return the SCEP response |
| Certificate Connector / policy module | Validate the challenge/request and report issuance to Intune |
| AD CS Enterprise CA | Evaluate the submitted request/template and issue the certificate |

**Do not draw `Device -> NDES -> Connector -> CA` as the issuance pipeline.** Challenge validation is a side interaction with the connector/policy module. After validation, **NDES talks to the CA**, and the issued certificate returns **CA -> NDES -> Device**, not through the connector as a delivery hop.

Microsoft describes the protected challenge as including expected CSR details, such as Subject and SAN. The module checks the request against it. The diagram does not assert a mandatory synchronous cloud round trip for every local validation operation.

## Diagram source

```mermaid
sequenceDiagram
    participant I as Intune service
    participant D as End-user device
    box NDES server - logical roles
        participant N as NDES
        participant P as Certificate Connector / policy module
    end
    participant C as AD CS Enterprise CA
    I->>D: 1. Trusted root profile and SCEP profile + protected challenge
    D->>D: 2. Generate key pair and CSR locally
    D->>N: 3. SCEP request - CSR + challenge
    N->>P: 4. Validate request and challenge
    Note over P: Check protected challenge and expected CSR details
    alt Validation accepted and CA issues
        P-->>N: 5. Validation succeeds
        N->>C: 6. Submit certificate request
        C-->>N: 7. Issued certificate
        N-->>D: 8. SCEP certificate response
        D->>D: 9. Install certificate with locally held private key
        P-->>I: 10. Report certificate issuance event
    else Validation rejected
        P-->>N: Reject request
        N-->>D: Enrollment fails - no certificate issued
    end
```

Read top to bottom. Solid arrows indicate initiating operations; dashed arrows indicate results or reporting, as labeled. The `alt` success lane assumes the CA also accepts the request; CA rejection is another failure case, not an implied guarantee of issuance after challenge validation. Reporting is shown last for explanatory clarity, not as proof that it waits for device installation confirmation.

The private key is generated and retained on the device; it is not shown traveling from the CA. A certificate issuance report is not equivalent to verification that a device can authenticate to a downstream resource.

## Twenty-second storyboard

**Editorial timing only.** These intervals are not measured enrollment latency or protocol timeouts.

| Time | Visual action | Caption / narration |
| --- | --- | --- |
| 0-3 s | Reveal Intune, Device, NDES server boundary, Connector/module inside it, and separate CA | Five logical roles, three distinct responsibilities |
| 3-6 s | Highlight step 1; place a key icon inside Device for step 2 | Intune delivers policy; the device creates its key |
| 6-11 s | Trace step 3 to NDES, then step 4 to module; show validation result step 5 | The policy module validates the request |
| 11-16 s | Trace step 6 NDES to CA, step 7 back, then step 8 to Device | NDES requests issuance and returns the certificate |
| 16-20 s | Highlight step 9 installation; show step 10 as a separate reporting edge, then hold | The private key stays on the device |

Use a persistent legend: policy, enrollment/issuance, validation, reporting. Distinguish these with words and line style as well as color.

For a rejection variant, replace the issuance scene with a red **Validation rejected** label and stop before the CA arrow; do not play both the success and rejection branches as one real request.

## Selected production workflow: After Effects

1. Create a 1920 x 1080, 30 fps, 20-second composition. Use five role groups: `Intune`, `Device`, `NDES`, `Connector_Module`, `CA`. Place NDES and Connector/module inside one labeled server boundary.
2. Keep the reviewed static layout as the master. Create separate shape paths named for steps 1, 3, 4, 5, 6, 7, 8, and 10; do not create a connector-to-CA delivery edge.
3. Reserve 0-3 seconds for the introduction. Reveal policy during 3-5 seconds, then the local key/CSR indicator during 5-6 seconds.
4. Animate request path step 3 during 6-8 seconds. Use a small labeled packet or Trim Paths. Animate validation steps 4-5 during 8-11 seconds and leave the CA route muted until the success result appears.
5. Animate step 6 during 11-13 seconds, step 7 during 13-14 seconds, and step 8 during 14-16 seconds. Give the return certificate a distinct label, not a private-key icon.
6. Show installation during 16-17 seconds, reporting during 17-18 seconds, and a final static hold during 18-20 seconds. The animation schedule is an editorial simplification, not a statement of exact reporting synchronization.
7. Use shape-layer Trim Paths for reveals; for traveling segments offset Start behind End. Keep all component labels stationary. Do not obscure small captions with Glow or simulate all connections firing at once.
8. Add caption/narration layers using the storyboard wording. Make a separate rejection composition if needed. Export a static summary alongside any real rendered movie.
9. Preview frame-by-frame around validation and issuance. Render a short sample using a supported output workflow before a full video export. Inspect the exported file for timing, labels, and missing fonts.

## Technical review before using this in training

Check the applicable device platform, AD CS template, certificate purpose, root trust, endpoint publication, strong mapping, and connector support against current documentation. No real tenant was configured or tested by this example, and no animation application was executed.

## Microsoft sources

Reviewed for this example on 2026-12-03:

- [SCEP infrastructure and supported AD CS configuration](https://learn.microsoft.com/en-us/intune/fundamentals/certificates/scep-infrastructure): Enterprise CA, connector/NDES placement, trusted profiles, challenge protection, and validation rules.
- [SCEP communication flow overview](https://learn.microsoft.com/en-us/troubleshoot/mem/intune/certificates/troubleshoot-scep-certificate-profiles): profile delivery, device-to-NDES, validation, NDES-to-CA, delivery, and connector reporting.
- [NDES policy-module troubleshooting](https://learn.microsoft.com/en-us/troubleshoot/mem/intune/certificates/troubleshoot-scep-certificate-ndes-policy-module): validation precedes NDES submitting the request to the CA.
