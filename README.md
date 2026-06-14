# Security Hardening Platform Releases

Public release artifacts for Arvanta Security Hardening Platform.

Current release: `V1.18`

## Linux Server Download

Download the management center bundle:

```bash
BASE=https://raw.githubusercontent.com/SEc-123/SecurityHardeningRelease/main
VER=V1.18

curl -fL -O "$BASE/releases/$VER/center/security-hardening-platform-center-linux-amd64.tar.gz"
curl -fL -O "$BASE/releases/$VER/center/security-hardening-platform-center-linux-amd64.tar.gz.sig"
curl -fL -O "$BASE/releases/$VER/center/security-hardening-platform-center-linux-amd64.tar.gz.sigstore.json"
curl -fL -O "$BASE/arvanta-cyber-inc-security-hardening-cosign.pub"
```

Download the Linux agents:

```bash
BASE=https://raw.githubusercontent.com/SEc-123/SecurityHardeningRelease/main
VER=V1.18

curl -fL -O "$BASE/releases/$VER/agent/security-agent-linux-amd64"
curl -fL -O "$BASE/releases/$VER/agent/security-agent-linux-amd64.sig"
curl -fL -O "$BASE/releases/$VER/agent/security-agent-linux-amd64.sigstore.json"

curl -fL -O "$BASE/releases/$VER/agent/security-agent-linux-arm64"
curl -fL -O "$BASE/releases/$VER/agent/security-agent-linux-arm64.sig"
curl -fL -O "$BASE/releases/$VER/agent/security-agent-linux-arm64.sigstore.json"
```

## Verify Checksums

```bash
BASE=https://raw.githubusercontent.com/SEc-123/SecurityHardeningRelease/main
VER=V1.18

mkdir -p security-hardening-platform-$VER
cd security-hardening-platform-$VER

curl -fL -O "$BASE/releases/$VER/checksums.txt"
curl -fL -O "$BASE/releases/$VER/checksums.txt.sig"
curl -fL -O "$BASE/releases/$VER/checksums.txt.sigstore.json"
curl -fL -O "$BASE/arvanta-cyber-inc-security-hardening-cosign.pub"

mkdir -p center agent
curl -fL -o center/security-center-go-linux-amd64 "$BASE/releases/$VER/center/security-center-go-linux-amd64"
curl -fL -o agent/security-agent-linux-amd64 "$BASE/releases/$VER/agent/security-agent-linux-amd64"
curl -fL -o agent/security-agent-linux-arm64 "$BASE/releases/$VER/agent/security-agent-linux-arm64"
curl -fL -o agent/security-agent-windows-amd64.exe "$BASE/releases/$VER/agent/security-agent-windows-amd64.exe"

sha256sum -c checksums.txt
```

## Verify Sigstore/Cosign Signatures

Install cosign first if needed:

```bash
go install github.com/sigstore/cosign/v2/cmd/cosign@v2.6.3
```

Verify the signed checksum index:

```bash
cosign verify-blob \
  --key arvanta-cyber-inc-security-hardening-cosign.pub \
  --signature checksums.txt.sig \
  --bundle checksums.txt.sigstore.json \
  checksums.txt
```

Verify a downloaded artifact:

```bash
cosign verify-blob \
  --key arvanta-cyber-inc-security-hardening-cosign.pub \
  --signature center/security-center-go-linux-amd64.sig \
  --bundle center/security-center-go-linux-amd64.sigstore.json \
  center/security-center-go-linux-amd64
```

## Artifact Layout

- `releases/V1.18/center/security-hardening-platform-center-linux-amd64.tar.gz`
- `releases/V1.18/center/security-center-go-linux-amd64`
- `releases/V1.18/agent/security-agent-linux-amd64`
- `releases/V1.18/agent/security-agent-linux-arm64`
- `releases/V1.18/agent/security-agent-windows-amd64.exe`
- `releases/V1.18/checksums.txt`
- `releases/V1.18/production-manifest.json`
- `arvanta-cyber-inc-security-hardening-cosign.pub`

Every public artifact has a detached `.sig` and `.sigstore.json` bundle.
