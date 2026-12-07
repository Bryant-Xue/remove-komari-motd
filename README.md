# remove-komari-motd

POSIX `sh` script that strips the Komari Agent "Remote control is enabled on this device" warning from `/etc/motd`.

The agent re-appends the warning on every (re)start, so `--persist` installs a small guard (systemd `.path` + timer, or boot/periodic hooks without systemd) that re-strips it automatically.

```sh
sudo ./remove-komari-motd.sh            # one-shot removal (with backup)
sudo ./remove-komari-motd.sh --persist  # keep it removed
./remove-komari-motd.sh --help          # all options
```

Only the exact Komari block is removed; other MOTD content is untouched. The agent itself is never stopped or modified. Alternative: add `--disable-web-ssh` to the agent (also disables remote control).
