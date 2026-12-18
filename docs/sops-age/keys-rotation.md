# Keys and rotation

Create age key pairs, work out which recipient a public key corresponds to, and re-encrypt files when a key is lost or an identity leaves the team. Rotation means adding the new recipients and then removing the old ones; do both steps or you lock yourself out.

## Creating keys

### Generate a new age key pair

```bash
age-keygen -o <key-file>
```

Writes the private key to `<key-file>` and prints the public key on stderr in the form `age1...`. Set the file permissions to `600`; the private key grants decryption of everything its recipient can read.

### Generate a key pair from a random seed

```bash
age-keygen -r <random-file> -o <key-file>
```

Derives the key from `<random-file>` instead of the system source, which is useful for reproducible test keys. Never reuse a committed random file for a real key.

### Show the public key of a private key

```bash
age-keygen -y <key-file>
```

Recovers the `age1...` recipient from the identity file, so you can add it to `.sops.yaml` without keeping a separate `.pub` file around.

## Finding recipients

### List the recipients a file is encrypted to

```bash
grep -A2 "age:" <file.enc.yaml> | grep age1
```

Each `age:` entry under the `sops:` metadata block is one recipient. Compare them with the public keys you still control using `age-keygen -y`.

### Check whether your key can decrypt a file

```bash
sops --decrypt <file.enc.yaml> > /dev/null && echo "decrypted" || echo "cannot decrypt"
```

Exits non-zero when none of the recipients match an identity you hold. Run this before assuming a key is broken; the usual cause is a missing `SOPS_AGE_KEY_FILE`.

### Show which identity file SOPS is using

```bash
echo "${SOPS_AGE_KEY_FILE:-$HOME/.config/sops/age/keys.txt}"
```

SOPS reads the age identity from `SOPS_AGE_KEY_FILE` when set, and from that path otherwise. Confirm the file exists and holds a key before debugging the ciphertext.

## Rotating keys

### Add a new recipient to an encrypted file

```bash
sops --rotate --in-place <file.enc.yaml>
```

Re-encrypts every value to the recipients currently listed in `.sops.yaml`, without needing the old private key for the values already covered by the new set. Run this after adding the new public key to the config.

### Rotate a single recipient out of a file

```bash
sops --rotate --in-place --encrypted-regex '.*' <file.enc.yaml>
```

Applies rotation across all encrypted values. Combine with an updated `.sops.yaml` that no longer lists the departing identity, so the old key can no longer decrypt the result.

### Re-encrypt a file for a new set of recipients from scratch

```bash
sops --encrypt --in-place --age <new-recipient> <file.enc.yaml>
```

Decrypts with an identity you still hold and re-encrypts to `<new-recipient>`. This is the path to take when the old key is gone but you have a decrypted copy.

### Update the recipients in the SOPS config

```bash
$EDITOR .sops.yaml
```

Edit the `age:` list under each creation rule, then run `sops --rotate --in-place` on every affected file. The config alone changes nothing about files that are already encrypted.

!!! warning
    Removing a recipient from `.sops.yaml` does not by itself stop that key from decrypting existing files — the ciphertext still names it. You must re-encrypt with `--rotate` so the old recipient is dropped from the data, otherwise a departed identity keeps read access to everything you thought you had rotated away.

See also the [age manual](https://manpages.debian.org/testing/age/age.1.html) and the [SOPS configuration reference](https://getsops.io/docs/sops/config/).