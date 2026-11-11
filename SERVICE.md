# Service Mode

lazy-ssm runs as a Homebrew service. `brew services` starts it when you log in and restarts it if it stops unexpectedly.

- On macOS, `brew services` uses launchd. The agent file is `~/Library/LaunchAgents/sh.brew.lazy-ssm.plist`.
- On Linux, `brew services` uses systemd. The commands are the same.

You do not write a launchd plist or a systemd unit yourself. The Homebrew formula supplies the service definition.

## Install and Start

```bash
brew install antero-software/lazy-ssm/lazy-ssm
mkdir -p ~/.lazy-ssm
nano ~/.lazy-ssm/config.yaml        # see README.md for the config format
brew services start lazy-ssm
```

The service runs in `$(brew --prefix)/var`, so it does not find a `./config.yaml` in your project folder. It always reads `~/.lazy-ssm/config.yaml`.

## Commands

| Command | What it does |
|---|---|
| `brew services start lazy-ssm` | Start the service now and each time you log in |
| `brew services stop lazy-ssm` | Stop the service. It does not start at login until you start it again |
| `brew services restart lazy-ssm` | Stop and start the service. Use this after you change the config or upgrade |
| `brew services list` | Show the state of all Homebrew services |
| `lazy-ssm status` | Show the state of the lazy-ssm service only |
| `lazy-ssm tail` | Show the last 25 log lines (`-n 50` for more) |
| `lazy-ssm diagnose [tunnel]` | Run read-only AWS checks on every tunnel, or on one tunnel |
| `lazy-ssm version` | Show the installed version |

## Changing the Configuration

lazy-ssm reads the config only when it starts. There is no hot reload. After you edit `~/.lazy-ssm/config.yaml`:

```bash
brew services restart lazy-ssm
```

If the new config is not valid, the service stops with an error. Run `lazy-ssm tail` to see the validation error.

## Update

```bash
brew update
brew upgrade lazy-ssm
brew services restart lazy-ssm
```

## Uninstall

```bash
brew services stop lazy-ssm
brew uninstall lazy-ssm
brew untap antero-software/lazy-ssm
```

This does not delete `~/.lazy-ssm/config.yaml`.

## Files

| File | Purpose |
|---|---|
| `~/.lazy-ssm/config.yaml` | Configuration |
| `$(brew --prefix)/var/log/lazy-ssm.log` | Service log (stdout and stderr) |

The log path is `/opt/homebrew/var/log/lazy-ssm.log` on Apple Silicon Macs, `/usr/local/var/log/lazy-ssm.log` on Intel Macs and `/home/linuxbrew/.linuxbrew/var/log/lazy-ssm.log` on Linux.

Other users on the same computer can read the service log. When a connection fails, diagnosis writes private IP addresses, security group IDs, VPC IDs and CIDR ranges to it. Treat the log as internal.

## Running in the Foreground

To debug, stop the service and run lazy-ssm in your terminal. Logs go to the terminal. `Ctrl+C` shuts it down cleanly.

```bash
brew services stop lazy-ssm
lazy-ssm                            # or: lazy-ssm --config /path/to/config.yaml
brew services start lazy-ssm        # when you are done
```

Stop the service first. If you do not, the service holds the local ports and the foreground copy keeps retrying them.

## Moving from the Old Daemon Mode

Older versions ran as a daemon with `lazy-ssm start`. The `start`, `stop`, `restart` and `reload` commands, the `--daemon` flag, the PID file and the control socket are removed. If you used them:

1. Stop the old daemon. Run `lazy-ssm stop` before you upgrade. If you already upgraded, find the old process with `pgrep -fl lazy-ssm` and stop it with `kill <PID>`.
2. Remove the old files:
   ```bash
   rm -f /tmp/lazy-ssm.pid /tmp/lazy-ssm.sock /tmp/lazy-ssm.log
   ```
3. If you made your own launchd plist (for example `~/Library/LaunchAgents/com.antero.lazy-ssm.plist`) or systemd unit, unload and delete it.
4. Start the Homebrew service: `brew services start lazy-ssm`

## Troubleshooting

### Service does not start, or stops after a short time

```bash
brew services list                  # check the state
lazy-ssm tail                       # read the last log lines
brew services stop lazy-ssm         # then run in the foreground to see errors directly
lazy-ssm
```

### Port already in use

If another program uses a tunnel's `local_port`, lazy-ssm logs it, shows one pop-up on macOS and tries the port again every 30 seconds. Check for an old daemon or a second copy of lazy-ssm with `pgrep -fl lazy-ssm`.
