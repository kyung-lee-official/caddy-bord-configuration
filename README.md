# Prerequisites

* Minimum Ubuntu: 24.04
* [Rust](https://rust-lang.org/tools/install/) 1.92.0 `curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh`
* [Caddy](https://caddyserver.com/docs/install#debian-ubuntu-raspbian) 
* [bore](https://github.com/ekzhang/bore) `https://github.com/ekzhang/bore`


# Configuration

## Caddy

In the Caddyfile, the domain `payment-webhook-dev.mathub.xyz` is configured with a reverse proxy that forwards requests to a local server listening on port 4000, where Bore will be run later.

Run the following commands to reload the Caddy configuration:

```shell
sudo systemctl reload caddy
```

## Bore

Create a systemd service file for the Bore server at `/etc/systemd/system/bore-server.service`.

Run the following commands to start the Bore server:

```shell
systemctl daemon-reload 
systemctl enable bore-server
systemctl start bore-server
```

```shell
systemctl status bore-server
```

**Unintuitively, Bore sets up which port it listens on server side from the client command.**

Client: 
```shell
./bore local 9000 --to payment-webhook-dev.mathub.xyz --secret supersecret --port 4000
```

Here `9000` refers to the local port that should be tunneled to. `4000` refers to the port on the remote server that Bore will listen on.

Bore's default control port is 7835, so make sure this port is open and accessible on the server.

```shell
ufw allow 7835
```

> When working with Turborepo, use `bun run` directly (instead of `turbo run`) to launch Bore for the first time. Please note that Windows Security may attempt to quarantine the Bore executable. In that case, manually add it to the allowlist.

# How it works

Bore sets up a reverse tunnel from the local machine to the remote server, the remote server uses port 7835 for control by default, and port 4000 (set by client) for the tunneled service.

When a bore client connects to the Bore server, it connects to the control port 7835 to establish the tunnel, and then the tunneled service is accessible on port 4000 on the remote server.

When a request is made to `payment-webhook-dev.mathub.xyz`, Caddy forwards the request to the Bore server on port 4000, which then tunnels the request to the local service running on port 9000.
