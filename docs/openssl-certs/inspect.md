# Inspect certificates

Read the contents of certificate files and keys with OpenSSL: subjects, issuers, validity, extensions, fingerprints and key parameters. These pages use OpenSSL 3 syntax; on macOS the built-in `openssl` is LibreSSL, which lacks some options (such as `-ext`), so check with `openssl version` and install OpenSSL 3 if a flag is rejected. For fetching certificates from live servers, see [Check remote endpoints](../tls/remote.md).

## Certificate contents

### Show the full decoded text of a certificate

```bash
openssl x509 -in <cert.pem> -noout -text
```

`-noout` suppresses the PEM re-encoding so only the decoded fields are printed.

### Show subject, issuer and validity dates

```bash
openssl x509 -in <cert.pem> -noout -subject -issuer -dates
```

### List the hostnames a certificate covers

```bash
openssl x509 -in <cert.pem> -noout -ext subjectAltName
```

Modern clients match the hostname against the Subject Alternative Names, not the common name.

### Show the key usage and extended key usage extensions

```bash
openssl x509 -in <cert.pem> -noout -ext keyUsage,extendedKeyUsage
```

Tells you whether the certificate is allowed to be a TLS server certificate, a code-signing certificate, and so on.

### Show the SHA-256 fingerprint of a certificate

```bash
openssl x509 -in <cert.pem> -noout -fingerprint -sha256
```

Compare with the value your CA publishes to confirm you hold the same certificate. On older macOS use `shasum -a 256` in place of `sha256sum` where a digest is piped.

### Show the serial number and signature algorithm

```bash
openssl x509 -in <cert.pem> -noout -serial -text | grep -E "serialNumber|Signature Algorithm" | head -4
```

The serial must be unique per CA; the signature algorithm shows whether the certificate uses a deprecated algorithm such as SHA-1.

## Keys

### Show the parameters of a private key

```bash
openssl pkey -in <key.pem> -text -noout
```

For RSA keys this prints the modulus size and exponents; for EC keys, the curve name.

### Show only the public key of a certificate or key

```bash
openssl pkey -pubout -in <key.pem>
```

Run it against both a certificate (`openssl x509 -pubkey -in <cert.pem>`) and its private key: identical output means they belong together.

### Check whether a certificate file expires within a period

```bash
openssl x509 -in <cert.pem> -noout -checkend <seconds>
```

Exits 0 if the certificate is still valid after `<seconds>` seconds (86400 is one day), and 1 if it will have expired. Handy in cron jobs and monitoring scripts.

See also the [OpenSSL command documentation](https://docs.openssl.org/master/man1/).