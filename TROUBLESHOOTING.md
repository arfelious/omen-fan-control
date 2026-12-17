# Troubleshooting

## CLI/GUI `"bad interpreter"` or systemd `203/EXEC` after a distro/Python upgrade

### Symptoms
After a distribution major upgrade (for example, Fedora 44 → 45 where Python 3.14 is replaced by 3.15), the `pipx` or `uv` virtual environment still points to the removed Python binary:

- **GUI:** `unable to execute /usr/local/sbin/omen-fan-control-gui: No such file or directory` (the launcher exists, but its shebang points to the missing interpreter)
- **CLI:** `.../venvs/omen-fan-control/bin/python: bad interpreter: No such file or directory`
- **systemd service:** `ExecMainStatus=203` (`203/EXEC`) with journal errors like:
  `Unable to locate executable '.../bin/python': No such file or directory`
- **Fans:** Revert to automatic/BIOS control (`pwm1_enable = 2`) because the daemon cannot start.

### Fix

Rebuild the tool's virtual environment with the new system Python:

**If installed with `pipx`:**
```bash
pipx reinstall omen-fan-control
```
If `pipx reinstall` refuses because the existing venv is unusable, force-reinstall:
```bash
pipx install --force git+https://github.com/arfelious/omen-fan-control.git
```

**If installed with `uv`:**
```bash
uv tool install --reinstall git+https://github.com/arfelious/omen-fan-control.git
```

The systemd unit uses `Restart=on-failure` with `RestartSec=5`, so it should recover automatically within a few seconds. If not, you can restart it manually:
```bash
sudo systemctl restart omen-fan-control.service
```

### Verification
```bash
sudo omen-fan-control status                  # -> RUNNING
systemctl status omen-fan-control.service     # -> active (running)
cat /sys/class/hwmon/hwmon*/pwm1_enable       # -> 1 (manual: daemon in control)
```

### Notes
- **Configs and DKMS are untouched:** `~/.config/omen-fan-control/config.json`, `/etc/omen-fan-control/config.json`, and the kernel module are unaffected.
- **You don't need to run `install-patch`** for this issue, and **no reboot is needed**.
- Any other `pipx` or `uv` apps built against the removed Python version will have the same issue; list them with `pipx list` (or `uv tool list`) and reinstall each one.

---

## Kernel header or kbuild errors during `install-patch`

If `sudo omen-fan-control install-patch permanent` fails during environment checks:

- **Missing build directory or `include/generated/autoconf.h`:**
  Install or reinstall the kernel headers for your running kernel:
  - **Arch Linux:** `sudo pacman -S linux-headers base-devel`
  - **Debian / Ubuntu:** `sudo apt install --reinstall linux-headers-$(uname -r) build-essential`
  - **Fedora / RHEL:** `sudo dnf install kernel-devel-$(uname -r) kernel-headers gcc make`
- **Missing kbuild scripts on Debian / Ubuntu:**
  ```bash
  sudo apt install "linux-kbuild-$(uname -r | cut -d. -f1,2,3 | cut -d+ -f1)*"
  ```
