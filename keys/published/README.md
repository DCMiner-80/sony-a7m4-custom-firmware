# Intentionally public research signing keys

These two files are a pair of RSA-2048 keys previously used by the maintainer and explicitly authorized for publication; they are not newly generated replacements. See [fingerprints.json](fingerprints.json) for the fingerprints.

**The private key is public: anyone can produce a signature that is valid under this public key. A valid signature no longer proves that a package comes from the maintainer, nor that its content is safe. Do not use this key for production, accounts, certificates, SSH, secrecy or trusted distribution.** After installing an updater that uses this public key, only flash packages that you reviewed, built and verified yourself.

If you need your own signing identity, generate a new key and keep the private key offline:

```powershell
python -m a7m4.offline keygen local/my-keys
```

Publish only your own public key. The explicit publication exception for this directory does not apply to anyone else's private key.

These are the maintainer's existing, owner-authorized RSA-2048 experimental keys, not a replacement pair. Anyone can sign with this private key. A valid signature under this public key provides no publisher authentication or safety assurance. Never reuse the pair for credentials, production trust, encryption, SSH or certificates. Generate a new local identity using the command above when you need private signing authority. Publication of this exact pair does not authorize publication of any other private keys.
