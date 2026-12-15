<div align="center">
  <h1>ShellHub Agent for Snap</h1>
  <p>
    <a href="https://snapcraft.io/shellhub">
      <img src="https://img.shields.io/badge/Get_it_from_the_Snap_Store-5A5A5A?style=flat&logo=snapcraft" height="32px"/>
    </a>
  </p>
  <img src="https://img.shields.io/badge/Arch_Linux-1793D1?style=flat&logo=arch-linux&logoColor=white" height="22px"/>
  <img src="https://img.shields.io/badge/CentOS-262577?style=flat&logo=centos" height="22px"/>
  <img src="https://img.shields.io/badge/Debian-A81D33?style=flat&logo=debian" height="22px"/>
  <img src="https://img.shields.io/badge/elementary_OS-64BAFF?style=flat&logo=elementary&logoColor=white" height="22px"/>
  <img src="https://img.shields.io/badge/Fedora-294172?style=flat&logo=fedora&logoColor=white" height="22px"/>
  <img src="https://img.shields.io/badge/KDE_Neon-1BAF73?style=flat&logo=kde&logoColor=white" height="22px"/>
  <img src="https://img.shields.io/badge/Kubuntu-0079C1?style=flat&logo=kubuntu" height="22px"/>
  <img src="https://img.shields.io/badge/Manjaro-35BF5C?style=flat&logo=manjaro&logoColor=white" height="22px"/>
  <img src="https://img.shields.io/badge/Pop!_OS-48B9C7?style=flat&logo=pop!_os&logoColor=white" height="22px"/>
  <img src="https://img.shields.io/badge/openSUSE-73BA25?style=flat&logo=opensuse&logoColor=white" height="22px"/>
  <img src="https://img.shields.io/badge/Red_Hat_Enterprise_Linux-EE0000?style=flat&logo=red-hat" height="22px"/>
  <img src="https://img.shields.io/badge/Ubuntu-E95420?style=flat&logo=ubuntu&logoColor=white" height="22px"/>
</div>

## Installation

ShellHub is available in the [Snap Store](https://snapcraft.io/shellhub). To install it, run the following command:

```
$ sudo snap install --classic shellhub
```

## Usage

After installation, interact with the ShellHub agent using the `shellhub-agent` command:

```
$ shellhub-agent info
```

By default the agent connects to [ShellHub Cloud](https://cloud.shellhub.io). For a self-hosted
server, point it at your instance:

```
$ sudo snap set shellhub server-address=https://your.server
```

The agent refuses a plain `http://` server address, other than a loopback one, because anyone on the
network path could impersonate the server and get a root shell on the device. Serve ShellHub over
`https://`, or accept that risk explicitly:

```
$ sudo snap set shellhub server-address=http://your.server allow-insecure-server=true
```

A device that already pointed at an `http://` server when it refreshed to a version with this check
has `allow-insecure-server=true` set for it, so it keeps connecting.

### Registering the device

Set exactly one of `provisioning-key` and `tenant-id`. Setting both is refused.

Create a provisioning key in the console (Settings > Provisioning Keys) and set it. The server
registers the device in the key's namespace and applies the key's acceptance mode and tags:

```
$ sudo snap set shellhub provisioning-key=<key>
```

Registering with `tenant-id` alone still works. It adds the device as pending, to be accepted from
the device list in the console. It is deprecated; prefer a provisioning key.

```
$ sudo snap set shellhub tenant-id=<tenant-id>
```

To move a device from `tenant-id` to a provisioning key, clear one and set the other in the same
command:

```
$ sudo snap set shellhub tenant-id= provisioning-key=<key>
```

A `snap set` that changes any key restarts the agent.

> [!NOTE]
> Provisioning keys need agent v0.27.0 or later.

## Configuration

### Viewing Configuration

To view the current configuration of the ShellHub agent, use the `snap get` command:

```
$ snap get shellhub
```

This will display the current configuration settings for the ShellHub agent:

| Key                  | Value                       |
|----------------------|-----------------------------|
| `private-key`        | `/etc/shellhub.key`         |
| `server-address`     | `https://cloud.shellhub.io` |
| `allow-insecure-server` |                          |
| `tenant-id`          |                             |
| `provisioning-key`   |                             |
| `preferred-hostname` |                             |
| `https-proxy`        |                             |
| `http-proxy`         |                             |
| `no-proxy`           |                             |

### Setting Configuration

To set or update the configuration of the ShellHub agent,
use the `snap set` command followed by the desired configuration options:

```
$ sudo snap set shellhub <key>=<value>
```

Replace `<key>` and `<value>` with the configuration settings you wish to change.

* `private-key`: The path to the private key used by the ShellHub agent.
* `server-address`: The address of the ShellHub server the agent will connect to.
* `allow-insecure-server`: `true` lets the agent connect to a plain `http://` server address.
* `provisioning-key`: The provisioning key that registers the device. Excludes `tenant-id`.
* `tenant-id`: The tenant ID of the namespace that registers the device. Deprecated; excludes
  `provisioning-key`.
* `https-proxy`: The proxy for an `https://` server address, as `http://` or `socks5://`, with
  `user:password@` when the proxy asks for credentials. The agent reads it as `HTTPS_PROXY`.
* `http-proxy`: The proxy for an `http://` server address. The agent reads it as `HTTP_PROXY`.
* `no-proxy`: Comma-separated hosts, domains and CIDRs that the agent reaches directly. The agent
  reads it as `NO_PROXY`.

snapd downloads the snap and does not use these keys. To download through a proxy, set
`sudo snap set system proxy.https=<proxy URL>`.

## Building

```
$ git clone https://github.com/shellhub-io/snap.git
$ cd snap
$ snapcraft
$ sudo snap install --classic --dangerous shellhub_<version>_amd64.snap
```

Replace `<version>` with the appropriate version number of the generated snap file.

Make sure to replace the default values with your own configurations if needed.
