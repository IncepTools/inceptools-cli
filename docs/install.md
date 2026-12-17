# Install

## Install script

```bash
curl -fsSL https://raw.githubusercontent.com/IncepTools/inceptools-cli/main/install.sh | bash
```

Detects your platform, fetches the matching release archive and installs the
binary onto your `PATH`. The same script updates and uninstalls — run it with
`--help` to see the options.

If you would rather read before you pipe to a shell — a reasonable habit —
fetch it first:

```bash
curl -fsSLO https://raw.githubusercontent.com/IncepTools/inceptools-cli/main/install.sh
less install.sh
bash install.sh
```

## Go

```bash
go install github.com/IncepTools/inceptools-cli@latest
```

!!! note "The binary is named `inceptools-cli` here"
    `go install` names the binary after the last element of the module path.
    Every other install method gives you `inceptools`. Rename it, alias it, or
    mentally substitute as you read these docs.

## Debian and Ubuntu

Download the `.deb` from the
[latest release](https://github.com/IncepTools/inceptools-cli/releases/latest):

```bash
sudo dpkg -i inceptools_*.deb
```

## Pre-built binaries

Every [release](https://github.com/IncepTools/inceptools-cli/releases/latest)
attaches archives for macOS, Linux and Windows on both amd64 and arm64.
Extract, make executable, and put it on your `PATH`.

## Homebrew

Not yet available.
[`Formula/inceptools.rb`](https://github.com/IncepTools/inceptools-cli/blob/main/Formula/inceptools.rb)
exists in the repository but has not been published to
[IncepTools/homebrew-tap](https://github.com/IncepTools/homebrew-tap), which
currently carries only the `icpt` formula and cask for
[IncepTools/go](https://github.com/IncepTools/go).

Until it is published, `brew install inceptools/tap/inceptools` will fail with
"No available formula". Use the install script or `go install`.

## Verify

```bash
inceptools version
```

## Staying current

```bash
inceptools update
```

This replaces the running binary with the newest release. If you installed
through Homebrew or apt, prefer that package manager instead so its metadata
stays accurate.
