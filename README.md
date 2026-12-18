# IMS-Scope K8s Proxy

[![GitHub](https://img.shields.io/github/v/release/Nibamot/ims-scope-k8s-proxy?display_name=tag&sort=semver)](https://github.com/Nibamot/ims-scope-k8s-proxy)
[![Test](https://github.com/Nibamot/ims-scope-k8s-proxy/actions/workflows/test.yaml/badge.svg)](https://github.com/Nibamot/ims-scope-k8s-proxy/actions/workflows/test.yaml)

More secure alternative to `kubectl proxy`, and a helper for the
kubeconfigs that IMS-Scope generates.

A fork of [freelens-k8s-proxy](https://github.com/freelensapp/freelens-k8s-proxy),
renamed so that it does not clash with the Freelens binary: the binary is
`ims-scope-k8s-proxy` and its variables start with `IMS_SCOPE_PROXY_`.

## Usage

| Command                         | Purpose                          |
| ------------------------------- | -------------------------------- |
| `ims-scope-k8s-proxy`            | Prints the help                  |
| `ims-scope-k8s-proxy proxy`      | Starts the proxy                 |
| `ims-scope-k8s-proxy credential` | Prints an `ExecCredential`       |
| `ims-scope-k8s-proxy version`    | Prints the version as JSON       |
| `ims-scope-k8s-proxy --version`  | Prints the version as plain text |

`version` prints the same JSON as v1, with `gitVersion` and `gitCommit`.

### Variables and flags

`IMS_SCOPE_PROXY_TOKEN` is for `credential`, the others are for `proxy`. A
flag takes precedence over its variable.

| Variable                          | Flag                | Purpose                     |
| --------------------------------- | ------------------- | --------------------------- |
| `KUBECONFIG`                      | `--kubeconfig`      | Path to the kubeconfig file |
| `IMS_SCOPE_PROXY_CONTEXT`         | `--context`         | Kubeconfig context name     |
| `IMS_SCOPE_PROXY_API_PREFIX`      | `--api-prefix`      | URL prefix for API requests |
| `IMS_SCOPE_PROXY_EXIT_WITH_STDIN` | `--exit-with-stdin` | Stop when stdin closes      |
| `IMS_SCOPE_PROXY_CERT`            | none                | TLS certificate (PEM)       |
| `IMS_SCOPE_PROXY_KEY`             | none                | TLS private key (PEM)       |
| `IMS_SCOPE_PROXY_TOKEN`           | none                | Token for `credential`      |

`KUBECONFIG` works as for kubectl: it may list several files, and without it
the proxy reads `~/.kube/config`. `--kubeconfig` names a single file.

Secrets have no flags: a value on the command line is visible in `ps` and,
for `credential`, would end up in the `args` of the kubeconfig.

The proxy listens on a random port of `127.0.0.1` and prints
`starting to serve on <address>`. With `IMS_SCOPE_PROXY_CERT` and
`IMS_SCOPE_PROXY_KEY` it listens with TLS, otherwise with plain HTTP.

With `IMS_SCOPE_PROXY_EXIT_WITH_STDIN=true` the proxy stops when its stdin
closes. IMS-Scope starts it with a pipe as stdin and never writes to it, so
when the app ends, even by a crash or a kill, the pipe closes and the proxy
stops with it instead of running on as an orphan. It is off by default, as a
stdin of `/dev/null` would stop the proxy at once.

### Credential

`credential` is a Kubernetes
[exec credential plugin](https://kubernetes.io/docs/reference/access-authn-authz/authentication/#client-go-credential-plugins).
It prints the token from `IMS_SCOPE_PROXY_TOKEN` on stdout:

```json
{
  "apiVersion": "client.authentication.k8s.io/v1",
  "kind": "ExecCredential",
  "status": { "token": "<value of IMS_SCOPE_PROXY_TOKEN>" }
}
```

A kubeconfig names the binary under `users[].exec`, with its absolute path:

```yaml
users:
  - name: ims-scope
    user:
      exec:
        apiVersion: client.authentication.k8s.io/v1
        command: /path/to/ims-scope-k8s-proxy
        args:
          - credential
        interactiveMode: Never
```

kubectl, helm and other clients that use client-go then send the token as
`Authorization: Bearer <token>`.

- The `apiVersion` is the one that `KUBERNETES_EXEC_INFO` asks for,
  `client.authentication.k8s.io/v1` or `client.authentication.k8s.io/v1beta1`,
  and `client.authentication.k8s.io/v1` without the variable. Any other
  version is an error.
- There is no `expirationTimestamp`, so the client keeps the token for the
  life of its process.
- When `IMS_SCOPE_PROXY_TOKEN` is missing or empty, it prints an error on
  stderr, nothing on stdout, and exits with a non-zero code.
- It reads no kubeconfig, opens no listener and makes no network call.

The token is not stored in the kubeconfig on disk, but it still reaches every
process started with `IMS_SCOPE_PROXY_TOKEN` in its environment, as every
process of an IMS-Scope terminal is.

## How to build

On Mac and Linux install tools using [mise](https://mise.jdx.dev/):

```sh
mise install
make download
make build
```

On Windows:

```powershell
winget install GoLang.Go
winget install goreleaser.goreleaser
./Makefile.ps1 download
./Makefile.ps1 build
```

## How to verify a release

Every released binary is published with an SPDX SBOM
(`<binary>.sbom.json`) and a build provenance attestation. Both the binaries
and the SBOMs can be verified with the GitHub CLI:

```sh
gh attestation verify ims-scope-k8s-proxy-linux-amd64 --repo Nibamot/ims-scope-k8s-proxy
```

Note that `gh attestation verify` prints its result only on a terminal: in CI
or when its output is piped it reports through the exit status alone. Use
`--format json` when a script needs the details.

## License

This repository is a fork of [freelens-k8s-proxy](https://github.com/freelensapp/freelens-k8s-proxy),
which is itself a fork of [lens-k8s-proxy](https://github.com/lensapp/lens-k8s-proxy/tree/main).

Copyright (c) 2024-2025 Freelens Authors.

Copyright (c) 2022 Mirantis, Inc.

[MIT License](https://opensource.org/licenses/MIT)
