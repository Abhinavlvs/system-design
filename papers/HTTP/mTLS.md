# mTLS (Mutual TLS): Concepts, Handshake, Identity and Operations

Sourcing note: general networking and security knowledge written from memory, not from the Wikipedia pages. Check product and RFC details (OpenSSL, NGINX, Envoy, Istio, RFC 8446, RFC 8705, RFC 5280) before relying on exact flags or behaviour. See `mTLS_at_Layer4.md` for how mTLS interacts with L4 devices and the ztunnel mesh proxy, and `HTTPS.md` for ordinary TLS.

<!-- toc -->

## Table of contents

- [1. The one-sentence answer](#1-the-one-sentence-answer)
- [2. Why use it](#2-why-use-it)
- [3. Building blocks](#3-building-blocks)
  - [3.1 Key pair and certificate](#31-key-pair-and-certificate)
  - [3.2 Certificate Authority and trust store](#32-certificate-authority-and-trust-store)
  - [3.3 Certificate chain](#33-certificate-chain)
  - [3.4 What is inside a certificate (the fields that matter)](#34-what-is-inside-a-certificate-the-fields-that-matter)
- [4. The handshake, step by step](#4-the-handshake-step-by-step)
  - [4.1 TLS 1.3 with client authentication (simplified)](#41-tls-13-with-client-authentication-simplified)
  - [4.2 TLS 1.2 differences](#42-tls-12-differences)
  - [4.3 What the server checks on the client certificate](#43-what-the-server-checks-on-the-client-certificate)
  - [4.4 What the client checks on the server certificate](#44-what-the-client-checks-on-the-server-certificate)
- [5. Identity: what "who" means](#5-identity-what-who-means)
- [6. Certificate lifecycle (where most of the real work is)](#6-certificate-lifecycle-where-most-of-the-real-work-is)
  - [6.1 Issuance](#61-issuance)
  - [6.2 Rotation and short lifetimes](#62-rotation-and-short-lifetimes)
  - [6.3 Revocation](#63-revocation)
  - [6.4 CA hierarchy and trust boundaries](#64-ca-hierarchy-and-trust-boundaries)
- [7. Authentication vs authorization](#7-authentication-vs-authorization)
- [8. Where TLS ends: deployment patterns](#8-where-tls-ends-deployment-patterns)
- [9. Hands-on examples](#9-hands-on-examples)
  - [9.1 Create a private CA and certificates with OpenSSL](#91-create-a-private-ca-and-certificates-with-openssl)
  - [9.2 A server that requires client certificates (Python)](#92-a-server-that-requires-client-certificates-python)
  - [9.3 Clients](#93-clients)
  - [9.4 NGINX requiring client certificates (HTTP level)](#94-nginx-requiring-client-certificates-http-level)
- [10. Failure modes and debugging](#10-failure-modes-and-debugging)
- [11. Costs and trade-offs](#11-costs-and-trade-offs)
- [12. mTLS compared with other ways to authenticate a client](#12-mtls-compared-with-other-ways-to-authenticate-a-client)
- [13. Where mTLS is commonly used](#13-where-mtls-is-commonly-used)
- [14. Common misconceptions](#14-common-misconceptions)
- [15. Checklist for adopting mTLS](#15-checklist-for-adopting-mtls)
- [16. The cryptography underneath (why it is secure)](#16-the-cryptography-underneath-why-it-is-secure)
  - [16.1 Signatures: what a certificate really is](#161-signatures-what-a-certificate-really-is)
  - [16.2 Proving possession](#162-proving-possession)
  - [16.3 Key exchange and forward secrecy](#163-key-exchange-and-forward-secrecy)
  - [16.4 Binding the pieces together](#164-binding-the-pieces-together)
- [17. Threat model: what mTLS stops and what it does not](#17-threat-model-what-mtls-stops-and-what-it-does-not)
- [18. TLS 1.2 handshake in detail](#18-tls-12-handshake-in-detail)
- [19. Sessions, resumption and re-authentication](#19-sessions-resumption-and-re-authentication)
  - [19.1 Resumption](#191-resumption)
  - [19.2 0-RTT early data](#192-0-rtt-early-data)
  - [19.3 Authenticating later in the connection](#193-authenticating-later-in-the-connection)
  - [19.4 Long-lived connections and rotation](#194-long-lived-connections-and-rotation)
- [20. Revocation in more detail](#20-revocation-in-more-detail)
- [21. Reading a certificate](#21-reading-a-certificate)
- [22. mTLS in practice: mesh, proxy and RPC examples](#22-mtls-in-practice-mesh-proxy-and-rpc-examples)
  - [22.1 Istio: require mTLS and authorize by identity](#221-istio-require-mtls-and-authorize-by-identity)
  - [22.2 Envoy: require client certificates (downstream TLS)](#222-envoy-require-client-certificates-downstream-tls)
  - [22.3 gRPC in Python](#223-grpc-in-python)
  - [22.4 Go server requiring client certificates](#224-go-server-requiring-client-certificates)
- [23. Certificate pinning and trust narrowing](#23-certificate-pinning-and-trust-narrowing)
- [24. Questions to test your understanding](#24-questions-to-test-your-understanding)
- [Related notes](#related-notes)

<!-- /toc -->

---

## 1. The one-sentence answer

**mTLS is TLS in which both sides present a certificate and both sides verify the other's, so each end knows who it is talking to.**

```
TLS (what HTTPS normally does):
    client verifies the server's certificate
    server does NOT know who the client is (it uses a password, cookie or token for that)

mTLS:
    client verifies the server's certificate
    server verifies the client's certificate
```

The result is two guarantees on every connection: **encryption** (nobody on the path can read or change the bytes) and **mutual authentication** (each side has proved it holds the private key for a certificate that a trusted authority vouches for).

---

## 2. Why use it

| Problem | How mTLS helps |
|---|---|
| A service must know **which service** is calling it | The caller's certificate carries a verifiable identity |
| Passwords and API keys can be stolen, logged or pasted into tickets | The private key never leaves the client and is never sent over the wire |
| Internal network traffic is not safe just because it is "inside" | Every hop is authenticated and encrypted (zero trust) |
| You want to reject unknown callers before any application code runs | The handshake fails, so no request is ever parsed |
| Many services, many teams, need automatic rotation | Short-lived certificates can be issued and replaced by machines |

What it does **not** do on its own: it proves *who* connected, not *what they are allowed to do*. Authorization is a separate decision (section 7).

---

## 3. Building blocks

### 3.1 Key pair and certificate

- Each party has a **private key** (secret, never shared) and a **public key**.
- A **certificate** is a signed statement: "this public key belongs to identity X, valid from date A to date B". It is signed by a **Certificate Authority (CA)**.
- Proving you own a certificate means **signing something with the private key** during the handshake. Copying the certificate file alone is useless to an attacker.

### 3.2 Certificate Authority and trust store

- A **CA** is the party both sides trust to say "this key belongs to that identity".
- Each side keeps a **trust store**: the list of CA certificates it accepts.
- In ordinary HTTPS the client trusts a large public list of CAs (the operating system or browser list). In mTLS between your own services, you usually run a **private CA** and each side trusts only that CA. This is the main difference in practice: the server's trust store decides *which clients* may connect.

### 3.3 Certificate chain

![Certificate chain and trust stores in mTLS](assets/mtls-trust-chain.svg)

A certificate is rarely signed directly by the root.

```
Root CA (offline, long-lived)
   └── Intermediate CA (issues day to day)
          └── Leaf certificate (the service or client)
```

The sender presents the leaf plus the intermediates. The verifier walks the chain up to a root in its trust store, checking each signature.

### 3.4 What is inside a certificate (the fields that matter)

| Field | Meaning for mTLS |
|---|---|
| **Subject** | A name (for example `CN=billing-service`). Older style identity. |
| **Subject Alternative Name (SAN)** | The modern place for identity: DNS names, IP addresses, email, or a URI such as a SPIFFE ID. Verifiers should check SAN, not just CN. |
| **Validity (Not Before / Not After)** | The time window in which the certificate is acceptable. |
| **Key Usage / Extended Key Usage** | What the key may be used for. A client certificate needs **Client Authentication**; a server certificate needs **Server Authentication**. A cert lacking the right usage is rejected by strict verifiers. |
| **Issuer** | Which CA signed it. |
| **Basic Constraints** | Whether this certificate is itself a CA (can sign others). |
| **Serial number** | Used to revoke a specific certificate. |

---

## 4. The handshake, step by step

### 4.1 TLS 1.3 with client authentication (simplified)

![TLS 1.3 handshake with mutual authentication](assets/mtls-handshake.svg)

The TCP handshake happens first (see `TCP.md`). The diagram shows the TLS messages that follow.

What each message does:

1. **CertificateRequest.** The only message that turns TLS into mTLS. The server sends it and may list the CAs it will accept. If the server never sends it, no client certificate is ever offered.
2. **Server Certificate and CertificateVerify.** The client checks the chain, validity, and that the name matches the host it meant to reach. It checks the signature to confirm the server holds the key.
3. **Client Certificate and CertificateVerify.** The client sends its chain and signs a hash of the handshake transcript with its private key. The server checks the chain against its trust store and checks the signature. A valid signature proves the client holds the private key *for this very connection*, so a replayed certificate does not work.
4. **Finished.** Both sides confirm the handshake was not tampered with.

**Required vs optional.** The server can *require* a client certificate (no certificate means the handshake fails) or *request* it optionally (an anonymous client may continue and the application decides). Optional mode is useful for endpoints that serve both machines and humans.

### 4.2 TLS 1.2 differences

- In TLS 1.2 the certificates are sent in **plaintext**, so an on-path observer can read the client certificate (and therefore the client identity). In TLS 1.3 the handshake after ServerHello is encrypted, so the client certificate is hidden from observers.
- The message order differs (ServerKeyExchange, CertificateRequest, ServerHelloDone, then the client's Certificate, ClientKeyExchange, CertificateVerify). The ideas are the same.
- TLS 1.3 also saves a round trip, which matters because mTLS handshakes are heavier than plain TLS.

### 4.3 What the server checks on the client certificate

1. **Chain** leads to a CA in the server's trust store.
2. **Signatures** on every link in the chain are valid.
3. **Validity period**: current time is inside Not Before / Not After.
4. **Key usage** allows client authentication.
5. **Not revoked** (if revocation checking is enabled, section 6.3).
6. **Possession of the private key**, shown by the CertificateVerify signature.
7. **Application-level identity rules** (optional, after the handshake): does this SAN or subject belong to a caller I accept?

Steps 1 to 6 are done by the TLS library. Step 7 is your policy (section 7).

### 4.4 What the client checks on the server certificate

Same checks, plus **hostname verification**: the host the client intended to reach must match a SAN in the certificate. Skipping this lets any certificate from the trusted CA impersonate the server. It is a common bug in hand-written clients (for example `verify=False` or custom verifiers that ignore the name).

---

## 5. Identity: what "who" means

The certificate says who the peer is. Common identity formats:

| Style | Example | Used by |
|---|---|---|
| DNS name in SAN | `billing.prod.svc.example.com` | General service-to-service |
| Common Name | `CN=billing-service` | Older systems |
| Email in SAN | `alice@example.com` | People or devices |
| **URI SAN with a SPIFFE ID** | `spiffe://example.org/ns/prod/sa/billing` | Service meshes (Istio, Linkerd and others) and SPIRE |
| Organization or OU fields | `O=Payments, OU=Batch` | Grouping and coarse policy |

**SPIFFE** is a naming standard for workload identity: an ID of the form `spiffe://trust-domain/path`, carried as a URI SAN in an X.509 certificate (called an X.509-SVID). It decouples identity from IP addresses and hostnames, which change constantly in containers.

**Identity should not be IP addresses.** IPs are reused and shared. A certificate binds a *key* to a *name*; policy should be written against the name.

---

## 6. Certificate lifecycle (where most of the real work is)

![Certificate lifecycle for mTLS workloads](assets/mtls-cert-lifecycle.svg)

### 6.1 Issuance

1. The workload generates a key pair locally (the private key never leaves it).
2. It sends a **Certificate Signing Request (CSR)** containing the public key and requested identity.
3. The CA checks that the requester is entitled to that identity (for example through a Kubernetes service account token, a cloud instance identity document, or an approved enrollment secret) and returns a signed certificate.

Systems that automate this: a service mesh control plane, SPIRE, HashiCorp Vault PKI, cert-manager in Kubernetes, cloud private CA services, ACME-style enrollment.

### 6.2 Rotation and short lifetimes

Certificates expire. Two strategies:

| Strategy | Lifetime | Trade-off |
|---|---|---|
| Long-lived, manually managed | Months to years | Simple at first; outages when someone forgets to renew; revocation becomes necessary |
| **Short-lived, automatically rotated** | Minutes to days | More moving parts, but a stolen key is useful only briefly and revocation is often unnecessary |

Rotation must happen **without dropping traffic**: the new certificate is loaded and used for *new* connections while existing ones continue. Applications must reload certificates without a restart, or sit behind a proxy that does.

### 6.3 Revocation

What if a private key leaks before expiry? Options:

- **CRL (Certificate Revocation List):** the CA publishes a list of revoked serial numbers; verifiers download it.
- **OCSP:** the verifier asks the CA "is serial N still good?" (OCSP stapling lets the presenter attach a recent answer).
- **Short lifetimes:** make revocation mostly unnecessary (common in meshes).
- **Deny-list on the server:** block a specific identity or serial in your own policy.

Many deployments do not check revocation at all by default, so verify what yours does.

### 6.4 CA hierarchy and trust boundaries

- Keep the **root key offline**. Issue from an **intermediate**.
- Use **separate CAs** for separate trust domains (for example production and staging), so a staging certificate cannot authenticate to production.
- When two organizations or clusters must talk, exchange and trust each other's CA (trust federation) rather than sharing a CA key.

---

## 7. Authentication vs authorization

mTLS proves identity. It does **not** decide permission. After the handshake, someone has to answer: *"Is this identity allowed to call this endpoint?"*

Ways to enforce that:

| Where | How | Notes |
|---|---|---|
| **Trust store narrowing** | Only trust a CA that issues certificates to allowed callers | Coarsest control: anyone with a cert from that CA gets in |
| **Proxy policy** | The proxy matches the SAN or SPIFFE ID against rules (for example "only `billing` may call `/charge`") | Used by Envoy, NGINX, mesh authorization policies |
| **Application code** | The app reads the peer certificate from the connection and checks it | Maximum flexibility, but every app must do it correctly |
| **Forwarded identity** | A terminating proxy passes the verified identity upstream in a header such as `X-Forwarded-Client-Cert` | Safe only if the backend trusts the proxy **and** strips the same header from external requests |

A frequent mistake is turning on mTLS and then allowing every identity from the CA to do everything. Authentication without authorization means "anyone in the company's PKI can call this".

---

## 8. Where TLS ends: deployment patterns

The meaning of "mTLS" depends on **where the TLS session starts and ends**. See `mTLS_at_Layer4.md` for the full comparison; the summary:

| Pattern | Who sees the client certificate | Trade-off |
|---|---|---|
| **End to end** (client to application, proxies only forward TCP) | The application | Least trust in infrastructure; the proxy cannot route or enforce by identity |
| **Terminate at a proxy, plain to backend** | The proxy | Central policy and routing; the backend only trusts the proxy; the hop after the proxy is unencrypted |
| **Terminate and re-establish** (mTLS on both legs) | The proxy, then the backend sees the proxy's identity | Encrypted both sides; two handshakes; client identity must be forwarded explicitly if the backend needs it |
| **Sidecar per pod** | The local sidecar proxy | Strong identity per pod; extra proxy per pod to run |
| **Per-node proxy (ztunnel style)** | The node proxy | Fewer proxies; the node joins the trust boundary |
| **In-process (library)** | The application's own TLS stack | No proxy; every language and service must implement it and rotate certs |

![mTLS with TLS passthrough versus termination at a proxy](assets/mtls-passthrough-vs-termination.svg)

---

## 9. Hands-on examples

### 9.1 Create a private CA and certificates with OpenSSL

```bash
# 1. CA key and self-signed CA certificate
openssl genrsa -out ca.key 4096
openssl req -x509 -new -key ca.key -sha256 -days 365 \
  -subj "/CN=My Private CA" -out ca.crt

# 2. Server key, CSR and certificate (SAN is required by modern clients)
openssl genrsa -out server.key 2048
openssl req -new -key server.key -subj "/CN=localhost" -out server.csr
printf "subjectAltName=DNS:localhost\nextendedKeyUsage=serverAuth\n" > server.ext
openssl x509 -req -in server.csr -CA ca.crt -CAkey ca.key -CAcreateserial \
  -sha256 -days 90 -extfile server.ext -out server.crt

# 3. Client key, CSR and certificate
openssl genrsa -out client.key 2048
openssl req -new -key client.key -subj "/CN=billing-service" -out client.csr
printf "extendedKeyUsage=clientAuth\n" > client.ext
openssl x509 -req -in client.csr -CA ca.crt -CAkey ca.key -CAcreateserial \
  -sha256 -days 90 -extfile client.ext -out client.crt
```

### 9.2 A server that requires client certificates (Python)

```python
import ssl, http.server

ctx = ssl.SSLContext(ssl.PROTOCOL_TLS_SERVER)
ctx.load_cert_chain("server.crt", "server.key")
ctx.load_verify_locations("ca.crt")      # which CAs may sign client certs
ctx.verify_mode = ssl.CERT_REQUIRED      # this line makes it mutual

class H(http.server.BaseHTTPRequestHandler):
    def do_GET(self):
        peer = self.connection.getpeercert()      # verified client certificate
        who = dict(x[0] for x in peer["subject"])
        self.send_response(200); self.end_headers()
        self.wfile.write(f"hello {who['commonName']}\n".encode())

srv = http.server.HTTPServer(("localhost", 8443), H)
srv.socket = ctx.wrap_socket(srv.socket, server_side=True)
srv.serve_forever()
```

### 9.3 Clients

```bash
# curl with a client certificate
curl --cacert ca.crt --cert client.crt --key client.key https://localhost:8443/

# Without a client certificate the handshake is rejected
curl --cacert ca.crt https://localhost:8443/        # fails

# openssl s_client, to watch the handshake
openssl s_client -connect localhost:8443 -CAfile ca.crt \
  -cert client.crt -key client.key
```

```python
# Python client (requests)
import requests
r = requests.get("https://localhost:8443/",
                 cert=("client.crt", "client.key"), verify="ca.crt")
print(r.text)
```

### 9.4 NGINX requiring client certificates (HTTP level)

```nginx
server {
    listen 443 ssl;
    ssl_certificate         server.crt;
    ssl_certificate_key     server.key;
    ssl_client_certificate  ca.crt;      # CAs trusted for client certs
    ssl_verify_client       on;          # "optional" to make it optional

    location / {
        proxy_set_header X-Client-DN $ssl_client_s_dn;   # forward verified identity
        proxy_pass http://backend;
    }
}
```

NGINX's `stream` module offers similar directives for non-HTTP TCP traffic (see `mTLS_at_Layer4.md`). Directive names are from memory; check the documentation for your version.

---

## 10. Failure modes and debugging

| Symptom | Likely cause | How to check |
|---|---|---|
| `certificate required` / `bad certificate` alert from the server | Client sent no certificate, or one the server does not accept | `openssl s_client` with and without `-cert`; check the server's trust store |
| `unknown ca` | Verifier does not have the issuing CA (or the client did not send the intermediate) | Send the full chain; confirm the CA is in the trust store |
| `certificate has expired` | Validity window passed, or the system clock is wrong | `openssl x509 -noout -dates -in cert.pem`; check clock sync |
| `hostname mismatch` | Server certificate SAN does not contain the host used | `openssl x509 -noout -ext subjectAltName -in server.crt` |
| `unsupported certificate purpose` | Missing `clientAuth` or `serverAuth` extended key usage | `openssl x509 -noout -ext extendedKeyUsage` |
| Works direct, fails through a proxy | The proxy terminates TLS, so the backend never sees the client certificate | See section 8 and `mTLS_at_Layer4.md` |
| Intermittent failures after hours or days | Rotated certificate not reloaded, or only some instances renewed | Compare expiry dates across instances |
| Some clients fail after rotating the CA | Clients still trust only the old CA | Overlap old and new CAs in trust stores during rollover |

Useful inspections:

```bash
openssl x509 -in client.crt -noout -subject -issuer -dates -ext subjectAltName,extendedKeyUsage
openssl verify -CAfile ca.crt client.crt
```

---

## 11. Costs and trade-offs

- **Handshake cost.** Extra certificate transfer and signature work. Mitigate with **session resumption** and long-lived (keep-alive or HTTP/2) connections so the handshake is paid once, not per request. Note that resumed sessions skip re-sending certificates, so a revoked certificate can keep working until its session ticket expires.
- **Operational burden.** You now run a PKI: issuance, rotation, trust distribution, monitoring of expiry. This is the real cost and the usual reason projects adopt a mesh or a managed CA.
- **Debugging is harder.** Handshake failures happen before the application logs anything, and the error text is terse.
- **Browsers.** Browsers can present client certificates but the user experience (certificate pickers) is poor, so mTLS is mostly machine to machine.
- **Observability.** Encrypted traffic cannot be inspected by passive tools. Telemetry has to come from the proxies or applications that terminate the TLS.

---

## 12. mTLS compared with other ways to authenticate a client

| Method | Secret that travels | Identity binding | Notes |
|---|---|---|---|
| **API key** | The key, on every request | None beyond possession | Easy; can leak in logs; no rotation help |
| **Password / basic auth** | The password | A user account | Human oriented |
| **Bearer token (for example JWT or OAuth access token)** | The token, on every request | Claims in the token | Whoever holds the token can use it until expiry |
| **IP allow-list** | None | Network location | Weak: IPs are shared, spoofable, and change |
| **mTLS** | Nothing secret (a signature during the handshake) | A certificate-bound key | Strong; needs PKI |
| **mTLS plus certificate-bound tokens** (OAuth 2.0 mutual-TLS client authentication and certificate-bound access tokens, RFC 8705) | Token that is useless without the certificate key | Token tied to the client's certificate | Stolen tokens cannot be replayed from another machine |

They are not exclusive. A common design is mTLS for service identity at the transport level plus a token for the end user's identity at the application level.

---

## 13. Where mTLS is commonly used

- **Service meshes** (Istio, Linkerd and others): automatic per-workload certificates and mTLS between services.
- **Zero-trust networks**: every request authenticated regardless of network location.
- **Kubernetes internals**: the API server, kubelet and etcd authenticate each other with certificates.
- **Databases and brokers**: Postgres with client certificates, Kafka, MQTT brokers, Redis with TLS client auth.
- **B2B and financial APIs**: partners present certificates (some open banking schemes require it).
- **IoT and device fleets**: each device has a unique certificate burned in at manufacture or provisioning.
- **gRPC services**: gRPC supports mTLS in its channel credentials (see `gRPC_vs_HTTPS.md`).

---

## 14. Common misconceptions

| Claim | Reality |
|---|---|
| "mTLS means the client sends a password certificate" | A certificate is public. Security comes from the private key that signs the handshake. |
| "mTLS authorizes the caller" | It only authenticates. Authorization is separate. |
| "Encryption already means mTLS" | Plain TLS encrypts too; mTLS adds client authentication. |
| "A load balancer in front breaks mTLS" | Only if it terminates TLS. Passthrough keeps it end to end; termination moves the check to the proxy. |
| "Disable verification in dev, it is fine" | Code with `verify=False` often reaches production. Use a private CA in development. |
| "Certificates need not expire often" | Long lifetimes turn a leaked key into a long-lived breach. |
| "TLS 1.3 hides the client certificate from the server too" | It hides it from observers on the path. The server still sees it. |

---

## 15. Checklist for adopting mTLS

1. Decide **where TLS ends** (section 8) and who needs to see the identity.
2. Stand up a **private CA** with an offline root and an issuing intermediate; one CA per trust domain.
3. Choose an **identity scheme** (SAN DNS names or SPIFFE IDs), not IP addresses.
4. Automate **issuance and rotation**; prefer short lifetimes.
5. Make clients and servers **reload certificates** without restart.
6. Enforce **authorization** after authentication.
7. Enable **hostname verification** everywhere; never disable verification.
8. Plan **CA rollover** (trust both old and new during the overlap).
9. **Monitor expiry** and handshake failure rates.
10. Test failure paths: expired cert, unknown CA, wrong name, revoked cert.

---

## 16. The cryptography underneath (why it is secure)

mTLS combines three ideas. Knowing which does what removes most of the mystery.

| Tool | Job in the handshake | Example algorithms |
|---|---|---|
| **Digital signature** (asymmetric) | Proves "I own the private key behind this certificate" and lets a CA vouch for a key | RSA, ECDSA (P-256), Ed25519 |
| **Key exchange** (asymmetric, ephemeral) | Lets both sides compute the same secret without sending it | ECDHE (X25519, P-256) |
| **Symmetric encryption with authentication (AEAD)** | Encrypts and integrity-protects all application data, fast | AES-GCM, ChaCha20-Poly1305 |

Plus a **hash function** (SHA-256 or SHA-384) to fingerprint data before signing and to derive keys.

### 16.1 Signatures: what a certificate really is

- A signature is made with a **private key** and checked with the matching **public key**. Anyone can check it; only the key owner can make it.
- A certificate is a block of data (name, public key, validity, usage) that the **issuer signed**. Verifying a certificate means checking the issuer's signature over that block with the issuer's public key, then repeating for the issuer's own certificate, up to a trusted root.

### 16.2 Proving possession

A certificate is public, so presenting it proves nothing. The client must also **sign something that only exists in this connection**: the hash of the handshake transcript (both hellos, key shares, random values). The server verifies that signature with the public key from the certificate.

![How CertificateVerify proves possession of the private key](assets/mtls-signature-proof.svg)

Consequences:
- A recorded handshake cannot be **replayed**: the transcript differs every time.
- Stealing the certificate file is not enough. **Stealing the private key is what breaks mTLS**, so protect keys (file permissions, hardware security modules, TPM, secure enclaves, short lifetimes).

### 16.3 Key exchange and forward secrecy

1. Each side generates a fresh (**ephemeral**) key pair for this connection and sends the public half (the "key share").
2. Each combines its own private half with the peer's public half and arrives at the **same shared secret**. An eavesdropper sees only the public halves and cannot compute it.
3. Session keys are derived from the shared secret and the transcript hash.
4. The certificate key **only signs**; it does not encrypt traffic.

Because the ephemeral keys are thrown away, recording traffic today and stealing the certificate key tomorrow does **not** reveal past sessions. This is **forward secrecy**.

### 16.4 Binding the pieces together

The signature covers the key shares. That ties the authenticated identity to the exact key exchange, so an attacker in the middle cannot substitute their own key share without invalidating a signature.

---

## 17. Threat model: what mTLS stops and what it does not

| Threat | Stopped by mTLS? | Why |
|---|---|---|
| Eavesdropping on the network | Yes | Traffic is encrypted |
| Tampering in transit | Yes | AEAD integrity checks |
| **Man in the middle** impersonating the server | Yes | Server must sign with a key certified by a trusted CA |
| Impersonating a **client** (stolen password or API key) | Yes | There is no secret to send; a signature with the private key is needed |
| Replay of a captured handshake | Yes | Signature covers a per-connection transcript |
| Unknown or rogue services connecting | Yes | Certificate must chain to your CA |
| **Stolen private key** | **No** | The thief is the identity until the cert expires or is revoked |
| **Compromised CA** | **No** | The CA can mint any identity |
| **Compromised host or workload** | **No** | It already holds valid keys |
| **Over-broad authorization** (every identity may call everything) | **No** | mTLS authenticates only (section 7) |
| Application bugs (injection, logic flaws) | **No** | Traffic is authenticated, not safe |
| Traffic analysis (sizes, timing, who talks to whom) | Partly | Contents are hidden; metadata is not |

Design implication: mTLS shrinks the attack surface from "anyone on the network" to "anyone who holds a valid key". Limiting what a valid key can do (section 7), keeping lifetimes short (section 6), and protecting keys are what remain.

---

## 18. TLS 1.2 handshake in detail

Many systems still negotiate TLS 1.2 (older libraries, appliances, some mesh configurations).

![mTLS handshake in TLS 1.2](assets/tls12-handshake-mtls.svg)

Key differences from TLS 1.3:

| | TLS 1.2 | TLS 1.3 |
|---|---|---|
| Round trips before data | 2 | 1 |
| Certificates on the wire | **Plaintext** (client identity visible to observers) | Encrypted |
| Key exchange | ECDHE or static RSA, depending on cipher suite | Ephemeral only (forward secrecy always) |
| Client proves key possession | CertificateVerify signs a hash of the handshake messages | CertificateVerify signs the transcript hash |
| Renegotiation | Allowed (source of past attacks) | Removed |
| Weak ciphers | Many still negotiable | Removed |

Recommendation: prefer TLS 1.3 and set a **minimum version** on both ends. With TLS 1.2, avoid static RSA key exchange (no forward secrecy).

---

## 19. Sessions, resumption and re-authentication

### 19.1 Resumption

After a full handshake, the server can give the client a **session ticket**. On the next connection the client presents it and both sides skip the expensive certificate exchange.

- The resumed session **inherits the identity** established in the original handshake. No client certificate is sent again.
- If the certificate was revoked or the policy changed in the meantime, the ticket may still be accepted until it expires. Keep ticket lifetimes short for sensitive services.
- Mesh and proxy fleets should share (or deliberately not share) ticket keys across instances.

### 19.2 0-RTT early data

TLS 1.3 lets a resuming client send data in its first flight. That data can be **replayed** by an attacker. Do not enable 0-RTT for requests that change state, even though the connection is mutually authenticated.

### 19.3 Authenticating later in the connection

- **Optional mode:** the server requests (but does not require) a certificate, and the application decides per request. Useful when one endpoint serves both machines and humans.
- **TLS 1.2 renegotiation** was once used to ask for a client certificate for a particular path. HTTP/2 forbids renegotiation, and TLS 1.3 removed it.
- **TLS 1.3 post-handshake authentication** exists, but support is uneven. In practice, design so that identity is established **at connection time**, with different hostnames, ports or listeners for different requirements.

### 19.4 Long-lived connections and rotation

A connection authenticated at time T stays valid after the certificate expires or is rotated. HTTP/2 and gRPC connections can live for hours. Decide how long a connection may outlive its certificate and set a **maximum connection age** so clients reconnect and re-authenticate.

---

## 20. Revocation in more detail

| Mechanism | How it works | Weakness |
|---|---|---|
| **CRL** | The CA publishes a signed list of revoked serial numbers; the verifier downloads it periodically | Lists grow; stale between downloads; verifier needs network access to the CA |
| **OCSP** | The verifier asks an OCSP responder for the status of one serial | Adds latency and a dependency; leaks which certificates you check |
| **OCSP stapling** | The certificate holder attaches a recent signed OCSP answer to the handshake | Mostly used by servers; clients in mTLS rarely staple |
| **Short-lived certificates** | Expire in minutes to days, so no revocation is needed | Needs reliable automated issuance |
| **Deny list in your policy** | Reject a specific identity or serial locally | You must distribute the list yourself |

**Fail-open vs fail-closed.** If the verifier cannot reach the CRL or OCSP responder, it can accept (fail open) or reject (fail closed). Many libraries default to **not checking at all** or to failing open. Check your configuration explicitly, and prefer short lifetimes over relying on revocation.

---

## 21. Reading a certificate

Inspect with `openssl x509 -in client.crt -noout -text`. The output below is abbreviated and illustrative.

```
Certificate:
    Data:
        Version: 3 (0x2)
        Serial Number: 7f:3a:...                    <- used for revocation
        Signature Algorithm: ecdsa-with-SHA256      <- how the issuer signed this
        Issuer: CN = My Private CA                  <- who signed it
        Validity
            Not Before: Dec  1 00:00:00 2026 GMT    <- not valid earlier
            Not After : Dec  2 00:00:00 2026 GMT    <- expires: short-lived (1 day)
        Subject: CN = billing-service               <- the name (legacy style)
        Subject Public Key Info:
            Public Key Algorithm: id-ecPublicKey    <- the key the client must prove it holds
        X509v3 extensions:
            X509v3 Subject Alternative Name:
                URI:spiffe://example.org/ns/prod/sa/billing   <- identity to authorize on
            X509v3 Key Usage: critical
                Digital Signature                   <- may be used to sign (CertificateVerify)
            X509v3 Extended Key Usage:
                TLS Web Client Authentication       <- allowed as a client certificate
            X509v3 Basic Constraints: critical
                CA:FALSE                            <- cannot issue other certificates
    Signature Algorithm: ecdsa-with-SHA256
    Signature Value: 30:45:...                      <- the issuer's signature over all of the above
```

Read it in this order: **Issuer** (do I trust it?), **Validity** (is it current?), **SAN** (who is it?), **Extended Key Usage** (is it allowed to be a client?), **Basic Constraints** (is it a leaf?).

---

## 22. mTLS in practice: mesh, proxy and RPC examples

Configuration details are from memory. Check the current documentation for your product version.

### 22.1 Istio: require mTLS and authorize by identity

```yaml
# Reject plaintext traffic to workloads in the mesh
apiVersion: security.istio.io/v1
kind: PeerAuthentication
metadata:
  name: default
  namespace: istio-system
spec:
  mtls:
    mode: STRICT          # PERMISSIVE accepts both, useful while migrating
---
# Only the billing service account may call the payments workload
apiVersion: security.istio.io/v1
kind: AuthorizationPolicy
metadata:
  name: payments-allow-billing
  namespace: prod
spec:
  selector:
    matchLabels:
      app: payments
  action: ALLOW
  rules:
  - from:
    - source:
        principals: ["cluster.local/ns/prod/sa/billing"]   # identity from the certificate
    to:
    - operation:
        ports: ["8080"]
```

Notes:
- The `principals` value is the SPIFFE identity from the client certificate. This is authorization built on top of mTLS (section 7).
- Rules that match HTTP methods or paths need an L7 proxy (sidecar or waypoint). In ambient mode ztunnel enforces only L4 attributes such as identity and port (see `mTLS_at_Layer4.md`).
- `PERMISSIVE` is a migration stage: it lets plaintext clients keep working while you roll out sidecars or ambient. Move to `STRICT` once every client has an identity.

### 22.2 Envoy: require client certificates (downstream TLS)

```yaml
transport_socket:
  name: envoy.transport_sockets.tls
  typed_config:
    "@type": type.googleapis.com/envoy.extensions.transport_sockets.tls.v3.DownstreamTlsContext
    require_client_certificate: true
    common_tls_context:
      tls_certificates:
      - certificate_chain: { filename: /etc/certs/server.crt }
        private_key:       { filename: /etc/certs/server.key }
      validation_context:
        trusted_ca: { filename: /etc/certs/ca.crt }   # CAs trusted for client certificates
```

Envoy can also forward the verified identity upstream (the `X-Forwarded-Client-Cert` header via `forward_client_cert_details`). A backend may trust that header **only** when Envoy sets it and strips any copy sent by outside clients.

### 22.3 gRPC in Python

```python
import grpc

# Server: require and verify client certificates
creds = grpc.ssl_server_credentials(
    [(open("server.key", "rb").read(), open("server.crt", "rb").read())],
    root_certificates=open("ca.crt", "rb").read(),
    require_client_auth=True,
)
server = grpc.server(...)
server.add_secure_port("[::]:8443", creds)

# Client: present a certificate
creds = grpc.ssl_channel_credentials(
    root_certificates=open("ca.crt", "rb").read(),
    private_key=open("client.key", "rb").read(),
    certificate_chain=open("client.crt", "rb").read(),
)
channel = grpc.secure_channel("localhost:8443", creds)
```

### 22.4 Go server requiring client certificates

```go
pool := x509.NewCertPool()
pool.AppendCertsFromPEM(caPEM)

cfg := &tls.Config{
    MinVersion: tls.VersionTLS13,
    ClientAuth: tls.RequireAndVerifyClientCert, // makes it mutual
    ClientCAs:  pool,                           // CAs trusted for client certs
}
srv := &http.Server{Addr: ":8443", TLSConfig: cfg}
log.Fatal(srv.ListenAndServeTLS("server.crt", "server.key"))
// In a handler: r.TLS.PeerCertificates[0].URIs / .DNSNames hold the verified identity.
```

---

## 23. Certificate pinning and trust narrowing

**Pinning** means a client accepts only a specific certificate, public key or CA instead of any CA in the system store. In public HTTPS it protects against a rogue public CA; it is fragile because rotation breaks pinned clients.

In private mTLS the equivalent is built in: the trust store contains **only your CA**, so the system's public CAs are never consulted. Make that explicit. Do not add your private CA to the operating system store of machines that also browse the public web, and do not let clients fall back to the system store.

---

## 24. Questions to test your understanding

1. Why can an attacker who copies `client.crt` not impersonate the client?
2. What exactly does the client sign in `CertificateVerify`, and why does that prevent replay?
3. A load balancer terminates TLS. Which side now needs to trust the load balancer, and how does the backend learn the client identity?
4. Why does TLS 1.3 hide the client certificate from observers but not from the server?
5. A certificate was revoked an hour ago. Which mechanisms might still let that client connect?
6. mTLS is `STRICT` everywhere. Can a compromised service still call everything? What stops it?
7. Why are short-lived certificates often preferred to revocation?

Answers are in sections 16, 4, 8, 18, 19 and 20, 17 and 7, and 6 respectively.

---

## Related notes

- `mTLS_at_Layer4.md`: L4 passthrough vs termination and ztunnel.
- `HTTPS.md`: TLS handshake, certificates and trust.
- `L4_Load_Balancers.md`: what an L4 device can and cannot see.
- `gRPC_vs_HTTPS.md`: gRPC channel security.
- `TCP.md`: the connection under the handshake.
