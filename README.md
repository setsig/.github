<div align="center">

# `setsig.com`
### Proof of Physical Presence and Delivery Infrastructure

[![Verification Latency](https://img.shields.io/badge/Engine%20Target-p99%20%3C%2015ms-10B981?style=flat-square)](https://setsig.com)
[![Hardware Attestation](https://img.shields.io/badge/Attestation-App%20Attest%20%2F%20Play%20Integrity-6366F1?style=flat-square)](https://setsig.com/en/technology)
[![Visual Proof](https://img.shields.io/badge/Visual%20Proof-Cryptographic%20Evidence%20Chain-F59E0B?style=flat-square)](https://setsig.com/en/technology)
[![License](https://img.shields.io/badge/License-Apache%202.0%20SDKs-zinc?style=flat-square)](./LICENSE)

<br />

**Prove real-world presence and delivery, with or without code.**  
Eliminating fake delivery chargebacks, screenshot ticket sharing, location spoofing, and hardware emulation across e-commerce, venues, and enterprise workflows.

[**Explore Platform**](https://setsig.com) • [**Console ($5 Free Credit)**](https://console.setsig.com/register) • [**API Docs**](https://setsig.com/en/docs) • [**No-Code Integrations**](https://setsig.com/en/integrations) • [**AI Agents (`llms-full.txt`)**](https://setsig.com/llms-full.txt)

</div>

---

## What is setsig?

In an era of mock GPS apps, remote screen shares, and synthetic camera feeds, standard applications cannot trust client GPS or static QR codes.

**setsig** answers a single question with non-repudiable cryptographic proof:
> *"Was this specific device physically present at this exact location at this exact second?"*

Connect **Shopify, WooCommerce, ikas, or Shopier** in 5 minutes without writing code, or embed **Dynamic TOTP (RFC 6238)**, **Spherical Geofencing**, **Hardware-Backed Device Attestation**, and **Cryptographic Visual Evidence Chain** into your own apps with **sub-15ms (p99)** latency.

---

## Multi-Layer Security Guarantees

1. **Ephemeral Dynamic TOTP (30 to 60s):** Rotating QR payloads invalidate screenshots, forwarded photos, and remote relays within seconds.
2. **Precision Geofencing:** Real-time Haversine distance verification against configurable physical venue perimeters.
3. **Hardware-Backed Device Integrity:** Cryptographic device attestation supporting Apple App Attest and Google Play Integrity.
4. **Cryptographic Visual Evidence Chain:** Two-stage live capture handshake (10s window) with SHA-256 digest binding and HMAC-SHA256 session sealing.
5. **Distributed Single-Use Replay Protection:** Atomic Redis token locking combined with PostgreSQL uniqueness constraints and an immutable double-entry ledger prevents double-spend and replay attacks.

---

## No-Code E-Commerce & Venue Integrations

Launch physical delivery and check-in verification in minutes with zero custom backend code:

| Platform | Integration | Setup | Repository |
| :--- | :--- | :--- | :--- |
| **Shopify** | Order Status & POS UI Extensions, GraphQL Sync & GDPR | ~2 min | [`setsig-shopify`](https://github.com/setsig/setsig-shopify) |
| **WooCommerce** | WordPress HPOS Plugin, Admin Metabox & Kiosk Shortcodes | ~3 min | [`setsig-woocommerce`](https://github.com/setsig/setsig-woocommerce) |
| **ikas** | OAuth App, Branch-to-Venue Sync & Embedded Kiosk | ~2 min | [`setsig-ikas`](https://github.com/setsig/setsig-ikas) |
| **Shopier** | Multi-Tenant Webhook Bridge & Evidence Pack Generator | ~5 min | [`setsig-shopier`](https://github.com/setsig/setsig-shopier) |

---

## Official SDK Ecosystem (`v1.0.0`)

All official client libraries are strictly typed, versioned, and ready for production:

| Ecosystem | Package / Library | Description | Repository |
| :--- | :--- | :--- | :--- |
| **Node.js** | [`@setsig/node`](https://www.npmjs.com/package/@setsig/node) | Type-safe TypeScript / Node.js ESM client with webhook verification | [`setsig-node`](https://github.com/setsig/setsig-node) |
| **React / Next.js** | [`@setsig/react`](https://www.npmjs.com/package/@setsig/react) | React 18 & 19 hooks and RSC-safe rotating QR kiosk components | [`setsig-react`](https://github.com/setsig/setsig-react) |
| **Browser / Web** | [`@setsig/browser`](https://www.npmjs.com/package/@setsig/browser) | Web & tablet kiosk SDK with geolocation and Web Crypto SHA-256 | [`setsig-browser`](https://github.com/setsig/setsig-browser) |
| **Go** | [`setsig-go`](https://pkg.go.dev/github.com/setsig/setsig-go) | Zero-dependency Go client with retries and constant-time HMAC verification | [`setsig-go`](https://github.com/setsig/setsig-go) |
| **Python** | [`setsig-sdk`](https://pypi.org/project/setsig-sdk/) | Zero-dependency Python 3.10+ client with cryptographic helpers | [`setsig-python`](https://github.com/setsig/setsig-python) |
| **iOS / Swift** | [`SetsigSDK`](https://github.com/setsig/setsig-ios) | Swift Package Manager (iOS 15+) with Apple App Attest & SwiftUI Kiosk | [`setsig-ios`](https://github.com/setsig/setsig-ios) |
| **Android / Kotlin** | [`setsig-android`](https://github.com/setsig/setsig-android) | Kotlin coroutines client, Google Play Integrity helper & Compose Kiosk | [`setsig-android`](https://github.com/setsig/setsig-android) |

---

## Quickstart

### 1. Embed Dynamic Kiosk QR (React / Next.js)

```tsx
"use client";

import { SetsigQRCode } from "@setsig/react";

export function GateTerminal({ venueId }: { venueId: string }) {
  return (
    <SetsigQRCode
      venueId={venueId}
      apiKey="pk_live_..."
      refreshInterval={60}
      size={260}
      onRefresh={(token) => console.log("New dynamic token:", token.tokenId)}
    />
  );
}
```

### 2. Verify Presence on Backend (Go)

```go
package main

import (
    "context"
    "fmt"
    "github.com/setsig/setsig-go"
)

func main() {
    client := setsig.NewClient("sk_live_...")

    session, err := client.Sessions.Verify(context.Background(), &setsig.VerifySessionRequest{
        VenueID:     "ven_gate_04",
        TokenID:     scannedTokenID,
        ClientToken: "usr_pass_8819",
        Latitude:    41.2753,
        Longitude:   28.7519,
        Accuracy:    4.5,
    })
    if err != nil {
        panic(err)
    }

    fmt.Printf("Presence Verified! Distance: %.2fm, Status: %s\n", session.DistanceMeters, session.Status)
}
```

### 3. Native iOS Presence Attestation (Swift)

```swift
import SetsigSDK

let client = SetsigClient(apiKey: "pk_live_...")

let attestationToken = try await AppAttestService.shared.generateAttestation(
    clientToken: "usr_99182",
    challenge: scannedTokenId
)

let result = try await client.verifyPresence(request: VerifySessionRequest(
    venueId: "ven_gate_01",
    tokenId: scannedTokenId,
    clientToken: "usr_99182",
    latitude: 41.0082,
    longitude: 28.9784,
    accuracy: 3.5,
    attestationToken: attestationToken
))

print("Verified: \(result.status), Distance: \(result.distanceMeters)m")
```

---

## Security & Vulnerability Reporting

Security is central to our mission. If you discover a security vulnerability within setsig services, SDKs, or integrations, please review our [Security Policy](./SECURITY.md) and disclose it responsibly to:

**`security@setsig.com`**

Please do not open public issues for sensitive security vulnerabilities.

---

## Governance & Enterprise Licensing

- Core verification services and cryptographic visual evidence pipelines are operated by **setsig.com** under **AVCI Ventures**.
- Available in 5 languages (`en`, `tr`, `de`, `ar`, `es`) with pay-as-you-go verification credits and zero monthly platform fees.
- For enterprise deployments, custom SLAs, or volume licensing, contact [enterprise@setsig.com](mailto:enterprise@setsig.com).

---

<div align="center">
<sub>© 2026 setsig.com - AVCI Ventures. All rights reserved.</sub>
</div>
