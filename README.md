# EyesEDR — Linux binary

Read-only web EDR scanner by k1l1337. Rules and `wpcore` manifests live in the
data-only repo: [killukeren/eyesedr-rules](https://github.com/killukeren/eyesedr-rules).

## Files

| File | Description |
|---|---|
| `eyesedr-linux-x86_64` | static musl x86_64 binary (v0.3.0) |
| `SHA256SUMS` | sha256 of the binary |

## Install

```bash
curl -fLO https://github.com/killukeren/eyesedr/raw/main/eyesedr-linux-x86_64
curl -fLO https://github.com/killukeren/eyesedr/raw/main/SHA256SUMS
sha256sum -c SHA256SUMS

install -m 755 eyesedr-linux-x86_64 /usr/local/bin/eyessedr
/usr/local/bin/eyessedr --version

# rules + wpcore (data-only repo)
/usr/local/bin/eyessedr fetch --dest /opt/eyessedr --repo killukeren/eyesedr-rules --ref main
```

## Scan

```bash
/usr/local/bin/eyessedr /var/www/site --min high --no-banner
```

## Rules / manifests updates

```bash
cd /opt/eyessedr
git clone https://github.com/killukeren/eyesedr-rules.git repo
cp -r repo/rules repo/wpcore /opt/eyessedr/
# or re-run:
/usr/local/bin/eyessedr fetch --dest /opt/eyessedr --repo killukeren/eyesedr-rules --ref main
```

Binary is read-only: it never deletes, quarantines, or executes target code.
