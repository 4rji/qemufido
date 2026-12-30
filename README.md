# qemufido

Test FIDO2 security keys without buying one. `qemufido` is a single Bash script that builds QEMU with an emulated [CanoKey](https://www.qemu.org/docs/master/system/devices/canokey.html), creates a Debian 13 VM and plugs the virtual key into it.

Use it to try SSH security keys (`ed25519-sk`, `ecdsa-sk`), WebAuthn logins in a browser, passkeys and `fido2-token`.

![Debian Xfce desktop running in a QEMU window](img/desktop-app.webp)

> [!WARNING]
> This is a test lab. The virtual key stores its private keys in an ordinary file on your computer, without the protection of real hardware. Don't use it for real accounts.

## Features

- **Two modes:** headless for SSH and automation, or an Xfce desktop with Chromium and Firefox ESR.
- **macOS and Linux hosts:** ARM64 and x86-64. The VM uses the same architecture as your computer.
- **SSH keys included:** it creates an `ed25519-sk` and an `ecdsa-sk` key on the CanoKey.
- **Snapshots:** save and restore the VM together with its key.
- **Factory reset:** start over without rebuilding QEMU.

## Requirements

**macOS**

```bash
brew install cmake ninja pkgconf glib pixman libslirp
```

**Debian**

```bash
sudo apt install build-essential cmake ninja-build pkg-config \
  python3-venv libglib2.0-dev libpixman-1-dev libslirp-dev \
  git curl xz-utils genisoimage

# Only for desktop mode
sudo apt install libgtk-3-dev
```

On Linux, your user needs write access to `/dev/kvm`. Without it the VM still runs, but slowly.

If a build tool is missing, the script stops and prints the install command:

![qemufido reporting that cmake and ninja are missing](img/script.webp)

## Quick start

```bash
git clone https://github.com/4rji/qemufido.git
cd qemufido
./qemufido
```

Choose `d` for the desktop or `l` for headless. You can also skip the menu with `./qemufido -d` or `./qemufido -l`.

The first run takes a while: it compiles QEMU, downloads the Debian image and verifies its checksum. Later runs reuse that work. When you see `Ready`, open a shell in the VM:

```bash
./qemufido ssh
```

![qemufido status with the VM running, followed by an SSH session](img/installed.webp)

*These terminal screenshots are from an earlier version. The current menu also has snapshot, restore and factory reset.*

## Check the key

Inside the VM:

```bash
lsusb
fido2-token -L
fido2-token -I /dev/hidraw0
```

The CanoKey appears as USB device `20a0:42d4`. It supports U2F, FIDO2/CTAP 2.0 and CTAP 2.1. The [full guide](https://docs.4rji.com/qemufido.html#key-details) explains each field.

![Output of lsusb and fido2-token for the CanoKey](img/cli-verif.webp)

The key starts without a PIN. Set one before testing passkeys or resident SSH credentials:

```bash
fido2-token -S /dev/hidraw0
```

## Try it in the browser

In desktop mode, open Firefox in the VM and go to [demo.yubico.com/playground](https://demo.yubico.com/playground).

<table>
  <tr>
    <td width="50%"><img src="img/web1.webp" alt="Yubico demo page with no security keys added"><br>1. Click <b>Add security key</b>.</td>
    <td width="50%"><img src="img/allow.webp" alt="Firefox asking to share information about the security key"><br>2. Click <b>Allow</b> when Firefox asks.</td>
  </tr>
  <tr>
    <td><img src="img/Register.webp" alt="Registration success dialog with a field to name the key"><br>3. Name the key and click <b>Done</b>.</td>
    <td><img src="img/key-fips.webp" alt="The registered key in the Security Keys list"><br>4. The key is registered. "fips" is only the name typed here, not a certification.</td>
  </tr>
</table>

## Yubico Authenticator

Yubico Authenticator is optional and isn't installed by `qemufido`. In desktop mode, you can install it in the VM with [`install-yubikey-desktop`](https://github.com/4rji/todo/blob/main/binarios/install-yubikey-desktop). Run it as `tester`, without `sudo`. The app detects the virtual key but labels it a YubiKey NEO. It's still the emulated CanoKey.

![Yubico Authenticator showing the virtual key as a YubiKey NEO](img/key-fido-detected.webp)

## Use it for SSH

The script copies the public keys to `~/.local/share/canokey-vm/` on your computer. Add one to a server, then log in through the VM:

```bash
ssh-copy-id -f -i ~/.local/share/canokey-vm/id_ed25519_sk.pub user@server
./qemufido device-ssh user@server
```

`device-ssh` offers the server only the security key, so a successful login proves the key works. To use the other key, copy `id_ecdsa_sk.pub` instead and add `ecdsa` after the server. The server must be reachable from the VM.

## Commands

| Command | What it does |
|---|---|
| `./qemufido` | Opens the menu |
| `./qemufido -l` | Starts the VM headless |
| `./qemufido -d` | Starts the VM with the desktop |
| `./qemufido ssh [command]` | Opens a shell in the VM, or runs a command there |
| `./qemufido device-ssh user@host [ed25519\|ecdsa] [command]` | Logs in to a server with the virtual key |
| `./qemufido status` | Shows whether the VM is built and running |
| `./qemufido stop` | Shuts down the VM. Do this before switching modes |
| `./qemufido -s` | Saves a snapshot. A running VM is shut down and restarted |
| `./qemufido snapshots` | Lists snapshots |
| `./qemufido -r NAME` | Replaces the current VM and key with a snapshot |
| `./qemufido -f` | Factory reset: creates a new VM, key and SSH keys. Keeps QEMU and snapshots |
| `./qemufido destroy` | Deletes the VM and its key **without asking**. Keeps QEMU and snapshots |

Snapshot (if the VM is running), restore and factory reset ask you to type a word to confirm. Snapshots contain unencrypted private keys, so don't share them.

## Settings

Set these as environment variables, for example `VM_MEM=8192 ./qemufido -d`.

| Variable | Default | Meaning |
|---|---|---|
| `CANOKEY_VM_DIR` | `~/.local/share/canokey-vm` | Where QEMU, the VM and snapshots are stored |
| `SSH_PORT` | `2222` | Local port for SSH to the VM |
| `VM_MEM` | `4096` | Memory, in MiB |
| `VM_CPUS` | `2` | Virtual CPUs |
| `VM_RESOLUTION` | `1920x1080` | Desktop resolution |
| `QEMU_VERSION` | `11.1.4` | QEMU version to build |

## Troubleshooting

Logs are in `~/.local/share/canokey-vm/`:

| Problem | Log |
|---|---|
| The CanoKey library doesn't build | `canokey-qemu-build.log` |
| QEMU doesn't build | `qemu-configure.log`, `qemu-build.log` |
| The VM doesn't start | `vm/qemu.log` |
| The VM starts but never becomes ready | `vm/console.log` |
