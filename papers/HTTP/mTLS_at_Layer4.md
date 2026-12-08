# mTLS at Layer 4: Passthrough, Termination and ztunnel

Sourcing note: general networking knowledge plus a description of ztunnel supplied by you ("written in Rust, scoped to L3 and L4 functions such as mTLS, authentication, L4 authorization and telemetry"). This is not from the Wikipedia pages. Product details (NGINX, HAProxy, Istio ztunnel) are from memory, so check each product's documentation before relying on them.

<!-- toc -->

## Table of contents

- [1. What mTLS is](#1-what-mtls-is)
- [2. Can a layer 4 device support mTLS?](#2-can-a-layer-4-device-support-mtls)
  - [2.1 TLS passthrough: mTLS works end to end](#21-tls-passthrough-mtls-works-end-to-end)
  - [2.2 TLS termination at L4: possible, check your product](#22-tls-termination-at-l4-possible-check-your-product)
  - [2.3 Comparison](#23-comparison)
- [3. ztunnel: mTLS at L4 inside a service mesh](#3-ztunnel-mtls-at-l4-inside-a-service-mesh)
  - [3.1 How it works](#31-how-it-works)
  - [3.2 What "terminates at the node" means](#32-what-terminates-at-the-node-means)
  - [3.3 How it compares with a generic L4 proxy that terminates TLS](#33-how-it-compares-with-a-generic-l4-proxy-that-terminates-tls)
  - [3.4 Differences from a normal load balancer](#34-differences-from-a-normal-load-balancer)
- [4. Choosing an approach](#4-choosing-an-approach)
- [Related notes](#related-notes)

<!-- /toc -->

---

## 1. What mTLS is

In ordinary TLS (as in HTTPS), only the **server** proves its identity with a certificate. In **mutual TLS (mTLS)**, the **client** also presents a certificate, and the server verifies it.

```
TLS:    client verifies server certificate
mTLS:   client verifies server certificate
        AND server verifies client certificate
```

Result: both sides know who they are talking to. mTLS is common for service-to-service traffic, where a service's identity matters more than a user's password. See `HTTPS.md` for the TLS handshake and certificates.

---

## 2. Can a layer 4 device support mTLS?

Yes, in two different ways, depending on whether the L4 device decrypts the traffic.

### 2.1 TLS passthrough: mTLS works end to end

The L4 load balancer (LB) forwards the encrypted TCP stream and never takes part in the TLS handshake.

```
Client  <---- mTLS handshake and traffic ---->  Backend
           (L4 LB only forwards TCP bytes)
```

- The client and the backend authenticate each other directly. The backend verifies the client certificate.
- **Limits:** the LB cannot see the certificate or the client identity, so it cannot route, allow or deny by client cert. It also cannot read anything inside the connection (HTTP paths, headers).
- **Source IP:** the backend sees the LB's address as the source, not the client's, unless the LB uses PROXY protocol or passes packets through without rewriting them.
- **Where it fits:** when you want zero trust placed in the LB, or when the protocol is not HTTP (Postgres with client certificates, for example).

### 2.2 TLS termination at L4: possible, check your product

Some "L4" proxies can terminate TLS but still balance by connection, not by request. Whether they can also verify client certificates depends on the product. As examples, NGINX's `stream` module has `ssl_verify_client`, and HAProxy in `mode tcp` can require client certificates with `verify required` and a CA file.

- The proxy checks the client certificate, then opens a separate connection to the backend (plain or re-encrypted).
- **The backend no longer sees the client certificate.** To pass the identity along, the proxy has to forward it, for example in PROXY protocol v2 TLS fields. Not every proxy or backend supports that.
- **mTLS to the backend** then needs a second mTLS connection between the proxy and the backend, with the proxy holding its own client certificate.

### 2.3 Comparison

![mTLS with TLS passthrough versus termination at a proxy](assets/mtls-passthrough-vs-termination.svg)


| | Passthrough | Terminate at L4 | Terminate at L7 |
|---|---|---|---|
| Who checks the client cert | Backend | Proxy | Proxy |
| Proxy sees client identity | No | Yes | Yes |
| Backend sees client identity | Yes, directly | Only if the proxy forwards it | Usually via a header (for example `X-Forwarded-Client-Cert`) |
| Route by cert or HTTP content | No | Cert only | Yes |
| Works for non-HTTP protocols | Yes | Yes | No |

**Rule of thumb:** use passthrough for true end-to-end mTLS with the least trust placed in the LB. Terminate at the proxy (L4 or L7) if you need to enforce or route on client identity centrally.

---

## 3. ztunnel: mTLS at L4 inside a service mesh

ztunnel is the per-node proxy in **Istio's ambient mesh**. It is written in Rust and deliberately limited to L3 and L4 functions: mTLS, authentication, L4 authorization and telemetry. It is a good example of an L4 component that does mTLS and keeps identity.

### 3.1 How it works

```
Pod A  --plain TCP-->  ztunnel (node A)  ==== mTLS tunnel ====  ztunnel (node B)  --plain TCP-->  Pod B
                       (original TCP bytes carried inside)
```

- **Identity:** each workload gets a certificate carrying a SPIFFE identity (based on its Kubernetes service account). ztunnel uses that certificate for the mTLS handshake on the workload's behalf.
- **Tunnel:** traffic between ztunnels travels over **HBONE**, an HTTP/2 CONNECT tunnel inside mTLS (port 15008). The tunnel carries the original TCP stream and never reads its contents.
- **L4 authorization:** policies can allow or deny by who the caller is (service account or namespace) and by port, without looking at HTTP.
- **L4 telemetry:** connection-level metrics such as bytes and connection counts.
- **L7 is separate:** for HTTP routing, retries or header-based policy, you add a **waypoint** proxy (Envoy-based). ztunnel stays at L3/L4.

### 3.2 What "terminates at the node" means

![ztunnel on each node carries mTLS between nodes while pods speak plain TCP locally](assets/ztunnel-node-flow.svg)


ztunnel runs as one proxy per Kubernetes node, shared by every pod on that node. It is not a sidecar inside each pod.

```
Node A                                          Node B
┌──────────────────────────┐                    ┌──────────────────────────┐
│ Pod A  ──plain TCP──┐    │                    │    ┌──plain TCP──> Pod B │
│                     ▼    │                    │    │                     │
│              ztunnel (A) │ ==== mTLS ======== │ ztunnel (B)              │
└──────────────────────────┘   over the network └──────────────────────────┘
```

- **Pod to ztunnel (same node):** the application sends ordinary unencrypted TCP. The pod's traffic is redirected to its node's ztunnel, so the app does not change. This hop never leaves the machine.
- **ztunnel to ztunnel (across the network):** this is the mTLS tunnel. The sending ztunnel starts it using the sending pod's identity, and the receiving ztunnel ends it.
- **ztunnel to destination pod (same node):** the receiving ztunnel hands plain TCP to the destination pod, again over the local machine.

So the TLS session starts and ends at the node-level proxies. The application pods never run TLS themselves.

**Why this is a trust change.** With a sidecar or in-app TLS, the pod's own certificate and TLS code protect the traffic up to the application. With ztunnel, the unencrypted part of the path is the short local hop between the pod and its node's ztunnel. Anyone who can compromise the node or the ztunnel process could see that plain traffic, so the node becomes part of your trust boundary. Passthrough (section 2.1) is different: the node and the proxy never see decrypted data, and TLS ends only in the application.

**Identity is per workload, not per node.** ztunnel does not use one certificate for the whole node. It gets a separate certificate for each workload (pod) on the node and uses the right one for each connection. So the identity a peer sees is "service account X in namespace Y", not "node 7".

This is from memory of how Istio ambient mode works, including how traffic is redirected to ztunnel, so check the Istio documentation to confirm.

### 3.3 How it compares with a generic L4 proxy that terminates TLS

| | Generic L4 proxy that terminates TLS | ztunnel |
|---|---|---|
| Client identity | Checked by the proxy, but the backend may not see it | Checked and enforced by ztunnel using the SPIFFE identity |
| Backend sees identity | Only if the proxy forwards it | Not needed: ztunnel enforces policy before delivery |
| Certificates | You manage them on the proxy | Issued and rotated automatically by the mesh |
| Application changes | None | None (the app speaks plain TCP) |

### 3.4 Differences from a normal load balancer

- **Not a classic LB:** ztunnel is a mesh data-plane component on each node. It does not sit at the edge in front of a service pool like a cloud network LB or HAProxy.
- **Protocol-agnostic:** because it works on TCP, it covers non-HTTP traffic too (databases, gRPC without L7 features, and so on).
- **Trust moves to the node:** application pods no longer terminate TLS themselves, so the node's ztunnel and the mesh certificate authority become part of your trust boundary. Passthrough keeps that trust only in the application.

---

## 4. Choosing an approach

| Goal | Approach |
|---|---|
| End-to-end mTLS, minimal trust in infrastructure | Passthrough L4 LB; backends verify client certificates |
| Central enforcement of "who may connect" without HTTP awareness | L4 termination with client-cert verification (NGINX stream, HAProxy tcp) |
| Automatic identity, rotation and policy for service-to-service traffic, no app changes | Service mesh with an L4 proxy such as ztunnel |
| Routing, retries or policy based on HTTP paths and headers, with mTLS | L7 proxy or a mesh waypoint proxy |

---

## Related notes

- `L4_Load_Balancers.md`: what L4 vs L7 means.
- `HTTPS.md`: TLS handshake, certificates, and passthrough vs termination.
- `TCP.md`: the connection that L4 devices forward.
- `gRPC_vs_HTTPS.md`: gRPC load balancing and why HTTP/2 connections need care.
