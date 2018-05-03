## [`barriers@.service`](https://github.com/AdrianKoshka/config/blob/master/.config/systemd/user/barriers%40.service)

`barriers@.service` is a systemd user unit that runs the server for `barrier`.

### Unit

```
# Copyright 2017-2018, Adrian Lucrèce Céleste and the config contributors
# SPDX-License-Identifier: GPL-2.0+
[Unit]
Description=Barrier keyboard & mouse sharing software (Server)
After=network.target

[Service]
IPAddressDeny=any
IPAddressAllow=localhost
PassEnvironment=DISPLAY
ExecStart=%h/.local/bin/barriers --address %i --enable-crypto --no-restart --no-daemon --config %h/.config/barrier/desktops.config
Type=simple
ProtectHome=read-only
ProtectSystem=true
PrivateTmp=true
Restart=always
RestartSec=10

[Install]
WantedBy=alc.target
```

### Usage

```shell
# This unit expects a config file, and SSL certificates generated, and
# fingerprints put in ~/.barrier/SSL/Barrier.pem, and
# ~/.barrier/SSL/Fingerprnits/Local.txt
# In it's default state, this unit only has access
# to localhost, so ::1/128 and 127.0.0.1/8
$ systemctl --user start barriers@<ip>.service
# Where <ip> is an IPv4 or IPv6 address
# e.g.
$ systemctl --user start barriers@::1.service
```

## [`localbarrier@.service`](https://github.com/AdrianKoshka/config/blob/master/.config/systemd/user/localbarrier%40.service)

`localbarrier@.service` is a systemd user unit that creates an SSH local port
forward for the barrier port.

### Unit

```
# Copyright 2017-2018, Adrian Lucrèce Céleste and the config contributors
# SPDX-License-Identifier: GPL-2.0+
[Unit]
Description=Forward the port for barrier from %i

[Service]
Type=simple
ProtectSystem=strict
ProtectHome=read-only
PrivateTmp=true
Restart=always
RestartSec=5
ExecStart=/usr/bin/ssh -F %h/.ssh/config -NL 24800:localhost:24800 %i

[Install]
WantedBy=default.target
```

### Usage

```shell
# This unit expects you have host alis(es) setup in ~/.ssh/config
$ systemctl --user start localbarrier@<alias>.service
# where <alias> is a host alias defined in ~/.ssh/config
# e.g.
$ systemctl --user start localbarrier@am1m.service
```

## [`barrierc@.service`](https://github.com/AdrianKoshka/config/blob/master/.config/systemd/user/barrierc%40.service)

`barrierc@.service` is a systemd user unit that runs the client for `barrier`.

### Unit

```
# Copyright 2017-2018, Adrian Lucrèce Céleste and the config contributors
# SPDX-License-Identifier: GPL-2.0+
[Unit]
Description=Open-source KVM software (client)
After=network.target
Requires=localbarrier@am1m.service

[Service]
Type=simple
ExecStart=%h/.local/bin/barrierc --enable-crypto --no-restart --no-daemon %i
ProtectHome=true
ProtectSystem=true
PrivateTmp=true
Restart=always
RestartSec=2

[Install]
WantedBy=default.target
```

### Usage

```shell
# This user unit expects localbarrier@<alias>.service to be running and to have
# trusted fingerprints setup in ~/.barrier/SSL/Fingerprints/TrustedServers.txt
$ systemctl --user start barrierc@<hostname_or_ip>.service
# where <hostname_or_ip> is the address or hostname of the server.
# e.g.
$ systemctl --user start barrierc@localhost.service
```

## Why

TL;DR: While I do use the SSL support `barrier` has, I opt to use an SSH
tunnel also.

While I do use the SSL support `barrier` has, I also run the server compononent
of `barrier` (`barriers`) bound to `::1` (localhost), and have clients local 
port forward the port for `barrier` over ssh, creating an encrypted tunnel.
On the client side, there is a user unit called `barrierc@.service`, which is ran as `barrierc@localhost.service`, which connects the client(s) to the `barrier`
server daemon (`barriers@.service`, `barriers@::1.service` ).

## Security Implications/Considerations

While the traffic does run over an `ssh` tunnel, the traffic on `::1` isn't SSL
encrypted if you don't set up SSL ecnryption, and could be sniffed. Though if
you have something sniffing localhost on your machine, you may have bigger
issues.

### Remtoe vs Local Port forwarding

`localbarrier@.service` could use either `local` or `remote` ssh port
forwarding. The difference being:

- Local port forwarding lets you connect from your local computer to another server.<sup>[1](https://help.ubuntu.com/community/SSH/OpenSSH/PortForwarding#Local_Port_Forwarding)</sup>
- Remote port forwarding lets you connect from the remote SSH server to another server.<sup>[2](https://help.ubuntu.com/community/SSH/OpenSSH/PortForwarding#Remote_Port_Forwarding)</sup>