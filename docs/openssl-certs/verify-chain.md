# Verify certificate chains

Check that a certificate links up to a trusted CA through its intermediates, both for local PEM files and for certificates served by live hosts. A chain verifies when every certificate is signed by the next one up and the top certificate is in your trust store.

## Verifying local files

### Verify a certificate against a root CA

```bash
openssl verify -CAfile <ca.pem> <cert.pem>
```

Prints `<cert.pem>: OK` when the chain builds to the trusted root. Without intermediates this is the whole check; with them, see the next command.

### Verify a certificate through an intermediate CA

```bash
openssl verify -CAfile <root.pem> -untrusted <intermediate.pem> <cert.pem>
```

The intermediate is passed with `-untrusted` because it only links the chain and is not trusted on its own. The root goes in `-CAfile` because that is the trust anchor.

### Verify a certificate against the system trust store

```bash
openssl verify <cert.pem>
```

Uses the default CA path configured for your OpenSSL build (usually `/etc/ssl/certs` on Debian-family systems). Prints `OK` or an error such as `unable to get local issuer certificate`, which means the server did not send the intermediates.

### Verify a whole chain file at once

```bash
openssl verify -CAfile <root.pem> -partial_chain <chain.pem>
```

`-partial_chain` stops verification at whatever certificate in `<chain.pem>` chains to a trusted root, useful when the bundle contains several independent chains.

## Verifying live servers

### Verify the chain a server presents against a hostname

```bash
openssl s_client -connect <host>:443 -servername <host> -verify_hostname <host> -verify_return_error </dev/null
```

Fails the handshake if the chain does not verify against the system trust store or the name does not match. Look for `Verification: OK` in the output.

### Verify a server chain against a specific CA bundle

```bash
openssl s_client -connect <host>:443 -servername <host> -CAfile <ca.pem> -verify_return_error </dev/null
```

Use this when the server's root is not in the system store — for example a private internal CA — so you can confirm the chain against the CA file you trust.

### Show the chain a server sends, deepest certificate first

```bash
openssl s_client -connect <host>:443 -servername <host> -showcerts </dev/null 2>/dev/null | awk '/-BEGIN CERTIFICATE/,/-END CERTIFICATE/'
```

Save each block to its own PEM file and feed them to `openssl verify` to find which link is broken. A server missing an intermediate typically shows `unable to get local issuer certificate` during verification even though browsers (which cache intermediates) accept it.

### Check the expiry of every certificate in a chain file

```bash
openssl crl2pkcs7 -nocrl -certfile <chain.pem> | openssl pkcs7 -print_certs -noout -text | grep -E "Subject:|Not After"
```

Lists subject and expiry date for each certificate in the bundle, so you can spot an intermediate that expires before the leaf.

See also the [OpenSSL command documentation](https://docs.openssl.org/master/man1/).