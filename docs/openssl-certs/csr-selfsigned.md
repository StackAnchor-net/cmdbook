# CSRs and self-signed certificates

Create certificate signing requests (CSRs) to send to a CA, and self-signed certificates for testing or internal use. Keep private keys out of version control.

!!! warning
    Commands with `-nodes` write the private key **unencrypted** to disk. Anyone who can read the file can impersonate the holder, so restrict its permissions (for example `chmod 600`) and never commit it.

## Certificate signing requests

### Create a key and CSR for a domain

```bash
openssl req -new -newkey rsa:2048 -nodes -keyout <key.pem> -out <csr.pem> -subj "/CN=<domain>"
```

Generates a 2048-bit RSA key (unencrypted, because of `-nodes`) and a signing request to send to your CA.

### Create a CSR with subject alternative names

```bash
openssl req -new -key <key.pem> -out <csr.pem> -subj "/CN=<domain>" -addext "subjectAltName=DNS:<domain>,DNS:www.<domain>"
```

Modern clients match hostnames against the SAN extension, not the common name. Comma-separate more entries as needed.

### Create an ECDSA key and CSR on the P-256 curve

```bash
openssl req -new -newkey ec:-pkeyopt%20ec_paramgen_curve:P-256 -nodes -keyout <key.pem> -out <csr.pem> -subj "/CN=<domain>"
```

ECDSA keys are smaller and faster than RSA of equivalent strength. Use `ecdsa:P-384` or `ecdsa:P-521` for stronger requirements.

### Inspect a CSR and verify its self-signature

```bash
openssl req -in <csr.pem> -noout -text -verify
```

The `-verify` flag checks that the requester proved possession of the private key; a CSR you received from someone else should pass this before you sign it.

### Show only the subject and SANs of a CSR

```bash
openssl req -in <csr.pem> -noout -subject -ext subjectAltName
```

## Self-signed certificates

### Create a self-signed certificate for testing

```bash
openssl req -x509 -newkey rsa:2048 -nodes -keyout <key.pem> -out <cert.pem> -days 365 -subj "/CN=<domain>" -addext "subjectAltName=DNS:<domain>"
```

Suitable for testing only; clients will not trust it unless you add it to their trust store. The key is unencrypted.

### Create a self-signed certificate with a longer validity

```bash
openssl req -x509 -newkey rsa:4096 -nodes -keyout <key.pem> -out <cert.pem> -days 3650 -subj "/CN=<domain>" -addext "subjectAltName=DNS:<domain>" -addext "basicConstraints=critical,CA:TRUE"
```

The `CA:TRUE` basic constraint marks it as a root CA, so other certificates can chain to it in internal testing setups. 3650 days is ten years; long-lived roots are normal for internal CAs but risky if the key leaks.

### Sign a CSR with your own CA

```bash
openssl x509 -req -in <csr.pem> -CA <ca-cert.pem> -CAkey <ca-key.pem> -CAcreateserial -out <cert.pem> -days 365 -sha256
```

`-CAcreateserial` creates the serial file on first use and increments it afterwards; `-CAserial <file>` points at an existing one instead. The result chains to `<ca-cert.pem>` exactly as a commercial CA's would.

### Add SANs when signing with your own CA

```bash
openssl x509 -req -in <csr.pem> -CA <ca-cert.pem> -CAkey <ca-key.pem> -CAcreateserial -out <cert.pem> -days 365 -sha256 -extfile <san.ext>
```

Put `subjectAltName=DNS:<domain>` in `<san.ext>`; without `-extfile` the SANs from the CSR are dropped by default in OpenSSL 3.

See also the [OpenSSL command documentation](https://docs.openssl.org/master/man1/).