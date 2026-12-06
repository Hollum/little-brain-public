# Install, update or remove the server

The MCP server is the program `memory-server`. If it is not on the PATH and not in `~/.local/bin`, it is not installed. Tell the person, and ask what to install.

## Install

Give the person the install command for a terminal. The command works on macOS 14.2 or later, and on Linux on x86_64:

```sh
curl -fsSL https://github.com/Hollum/little-brain-public/releases/latest/download/install.sh | bash
```

The command installs for this user only, with no administrator rights. When `~/.local/bin` is not on the PATH, it says how to add it. The installer compares each download with the release's `SHA256SUMS`, and stops if they are different.

Run the command yourself only when the person asks you to. It downloads a program and changes their computer, so it is their decision. After the install, go back to the step that sent you here.

## Update, install one version, or remove

- To update, run the install command again.
- To install one version, add `-s -- --version <version>` after `bash`.
- To remove the program, add `-s -- --uninstall`. The memory stays, so a later install finds it again. For a full uninstall (the connection, the access, the skills, and the memory if the person asks), read [uninstall.md](uninstall.md).

## Where to download

All downloads come from one place: the releases of the public repository, https://github.com/Hollum/little-brain-public/releases. Do not use another source, because only these files are checked against the release's `SHA256SUMS`. Each release has:

- The installer, `install.sh`.
- One archive for each platform: `memory-server-macos-arm64.tar.gz` (Apple Silicon), `memory-server-macos-x86_64.tar.gz` (Intel Mac) and `memory-server-linux-x86_64.tar.gz`.
- `SHA256SUMS`, the checksum of each archive.

When the installer cannot run, the person can download an archive by hand. Tell them to compare it with `SHA256SUMS` before they open it.

## What has no download

There is no build for Windows or for Linux on ARM. The software with a window has no download yet. If the person asks for one of these, tell them. Do not offer a build from the source in its place: the source is not public, and a build from it is not the released program.
