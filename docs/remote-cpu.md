# CPU load of remote machines

The **Remote hosts** section shows CPU load and CPU temperature of other Linux
machines, for example a Raspberry Pi.

## How it works

- The desklet keeps **one SSH connection per machine** open. A small POSIX shell
  loop on the remote side prints one line per interval:
  `<temperature in m°C, or -> cpu <counters from /proc/stat>`
- Load is calculated locally from the difference between two samples, so it is
  the average over the interval across all cores. I/O wait counts as idle.
- Temperature comes from the first thermal zone of type `cpu*`, `soc*` or
  `x86_pkg_temp`. Without one, only the load is shown.
- A lost connection shows `OFFLINE` and is retried every 15 seconds. The remote
  loop ends by itself once the connection is gone.

A permanent connection is cheaper for a small machine than a new SSH login
every few seconds. Reading the values needs no root privileges.

## Setup

1. Key-based login must work without any prompt:

   ```bash
   ssh -o BatchMode=yes user@raspberrypi true
   ```

2. Right-click the desklet → *Configure* → **Rechner** and add a name and the SSH
   target: `user@host`, or a `Host` alias from `~/.ssh/config`.

Nothing has to be installed on the remote machine for this basic setup.

## Recommended: a key that can only report CPU values

A normal login key without a passphrase gives anyone who obtains it full access
to that account, including `sudo` if it is passwordless. A dedicated key limited
to the sampling script avoids using such a key for monitoring.

1. Create the key on the desktop:

   ```bash
   ssh-keygen -t ed25519 -N '' -C syswatch-stat -f ~/.ssh/syswatch-stat
   ```

2. Copy [`contrib/syswatch-stat`](../contrib/syswatch-stat) to the remote machine:

   ```bash
   ssh user@raspberrypi 'mkdir -p ~/.local/bin'
   scp contrib/syswatch-stat user@raspberrypi:.local/bin/
   ssh user@raspberrypi 'chmod 755 ~/.local/bin/syswatch-stat'
   ```

3. Add this **single line** to `~/.ssh/authorized_keys` on the remote machine,
   followed by the content of `~/.ssh/syswatch-stat.pub`:

   ```text
   restrict,command="/home/user/.local/bin/syswatch-stat" ssh-ed25519 AAAA… syswatch-stat
   ```

   `command=` always runs the script, whatever the client asks for. `restrict`
   disables terminal, port, agent and X11 forwarding.

4. Add an alias to `~/.ssh/config` on the desktop and enter `raspi-stat` as the
   SSH target in the desklet:

   ```text
   Host raspi-stat
       HostName raspberrypi
       User user
       IdentityFile ~/.ssh/syswatch-stat
       IdentitiesOnly yes
   ```

5. Check it. This must print CPU samples (stop with Ctrl+C), not the user id:

   ```bash
   ssh raspi-stat id
   ```

To revoke access, delete the line from `authorized_keys`.

## Troubleshooting

| Symptom | Check |
|---|---|
| Always `OFFLINE` | Run the `BatchMode` command above. Password, passphrase and host key prompts cannot be answered by the desklet. |
| No temperature | `cat /sys/class/thermal/thermal_zone*/type` on the remote machine; *CPU temperature* must also be enabled in the settings. |
| Section missing | It is hidden while no machine is configured or *Andere Rechner anzeigen* is off. |
