# SDK Core Library GPG Public key
```
-----BEGIN PGP PUBLIC KEY BLOCK-----

mDMEYuD4tRYJKwYBBAHaRw8BAQdASaY7H7qkmGGuBcq54fP5sr1aCVX102M/0hRU
l8TPQzG0NUVucmljbyBEb25uaWNpIChaZW5JRCBSZWxlYXNlIEtleSkgPGRvbm5p
Y2lAemVuaWQuY3o+iJkEExYKAEEWIQQb28AwKh1zQEOnqhlu2FsmsUhG7QUCYuD4
tQIbAwUJAeEzgAULCQgHAgIiAgYVCgkICwIEFgIDAQIeBwIXgAAKCRBu2FsmsUhG
7XWtAQDk78tMyQiRizLwlTUZ5UWK5ITNARoRVUI47a3nWbeHTgEAwzKt4GJYdjhK
i0pzU54f2CBKjbvr7n4+l60nf/d26gS4OARi4Pi1EgorBgEEAZdVAQUBAQdA1O1K
p4QmqU8a2MQVo3LJoaTQelWfVgDKmhvidtts/WYDAQgHiH4EGBYKACYWIQQb28Aw
Kh1zQEOnqhlu2FsmsUhG7QUCYuD4tQIbDAUJAeEzgAAKCRBu2FsmsUhG7R+nAQCU
UuAcZDq/LfqGSKHK73e/v73vwvRzekjQ/HVtUXy8ygD+LM3FtRpuJG3bX/Bjn5ZQ
8tNt9qZr8Kw09A1LvK26lgE=
=VcpZ
-----END PGP PUBLIC KEY BLOCK-----
```

You can import the public key by saving the text above to a file, then running `gpg --import <file>`.

After that, you can check that checksum.sig is was signed by us by running `gpg --verify checksum.sig checksum`

Since we're signing the checksum, you'll need to compare the contents of the file with the actual checksums of the files.
We're using the SHA-256 hash. You can compute it on linux with `shasum -a <file>` or on Windows in PowerShell with `(Get-FileHash <file> -Algorithm SHA256).Hash`