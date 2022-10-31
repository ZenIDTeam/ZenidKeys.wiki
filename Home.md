# Verifying the SDK Core Library with cosign (v2.8.2 and above)

* Install cosign. You can find instructions at https://docs.sigstore.dev/cosign/installation
* Set the COSIGN_EXPERIMENTAL environment variable to 1. For example in bash, `COSIGN_EXPERIMENTAL=1`. On Windows command line, `export COSIGN_EXPERIMENTAL=1.`
* Verify the signature by running ` cosign verify-blob checksums.txt --signature checksums.sig --certificate checksums.pem --certificate-github-workflow-repository ZenIDTeam/ZenID --certificate-github-workflow-name "Release SDKs" --certificate-github-workflow-ref refs/heads/rc`.
* Since we're signing the checksum, you'll need to compare the contents of the file with the actual checksums of the files.
We're using the SHA-256 hash. You can compute it on linux with `shasum -a 256 <file>` or on Windows in PowerShell with `(Get-FileHash <file> -Algorithm SHA256).Hash`