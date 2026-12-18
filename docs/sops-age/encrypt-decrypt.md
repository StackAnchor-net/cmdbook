# Encrypt and decrypt

Encrypt a file or a single value with [SOPS](https://getsops.io/) using an age key, and read it back. SOPS encrypts only the values in a structured file, so keys and formatting stay readable and diffs stay useful. The commands below assume `SOPS_AGE_KEY_FILE` points at your age identity, or that the key is in `~/.config/sops/age/keys.txt`.

## Encrypting files

### Encrypt a YAML file in place

```bash
sops --encrypt --in-place <file.yaml>
```

Replaces `<file.yaml>` with the encrypted version. SOPS picks the encryption engine from the `.sops` config or the file extension; for age, set `sops:` with an `age: <recipient>` entry, or pass `--age <recipient>` explicitly.

### Encrypt a file to a new output path

```bash
sops --encrypt --age <recipient> --output <file.enc.yaml> <file.yaml>
```

Leaves the plaintext `<file.yaml>` untouched and writes the encrypted copy elsewhere. Delete the plaintext when you are done with it.

### Encrypt with a specific engine

```bash
sops --encrypt --in-place --encryption age <file.yaml>
```

Names the engine outright, which matters when several backends are configured for the same file type and SOPS would otherwise have to guess.

## Decrypting files

### Print a decrypted file to stdout

```bash
sops --decrypt <file.enc.yaml>
```

Writes plaintext to standard output and leaves the encrypted file on disk. Pipe it into another command rather than redirecting it back over the input file.

### Decrypt a file in place

```bash
sops --decrypt --in-place <file.enc.yaml>
```

!!! warning
    Replaces `<file.enc.yaml>` with plaintext and removes the encryption. The encrypted copy is gone once this returns, so keep a backup or use `--output` instead if you still need it.

### Decrypt into a separate file

```bash
sops --decrypt --output <file.yaml> <file.enc.yaml>
```

Keeps the encrypted file and writes plaintext to `<file.yaml>`. Protect the result with `chmod 600`, since it is no longer encrypted.

## Single values

### Encrypt one string on the command line

```bash
sops --encrypt --age <recipient> /dev/stdin <<< "<secret>"
```

Produces an `ENC[AES256_GCM,data:...]` string you can paste into a config file or environment variable. The surrounding structure is not preserved, so this suits single values rather than whole files.

### Decrypt a single value

```bash
sops --decrypt /dev/stdin <<< "<encrypted-string>"
```

Prints the plaintext. Use `--input-type dotenv` for values that came from a `.env` file.

### Edit an encrypted file in your editor

```bash
sops <file.enc.yaml>
```

Decrypts into a temporary file, opens `$EDITOR`, and re-encrypts on save. This is the usual way to add or rotate one value without rewriting the whole file by hand.

## Inspecting

### Show which recipients and engines a file uses

```bash
sops --decrypt <file.enc.yaml> | head -20
```

The `sops:` metadata block at the bottom of an encrypted file lists the MAC, the encryption regex and each recipient's `enc` key. Compare that list with the keys you expect before trusting the file.

See also the [SOPS manual](https://getsops.io/docs/sops/).