# SpigotFileRename
Utility for replace files with backup in Bukkit/Spigot servers

This plugin is made just for replace files on Bukkit/Spigot servers.
It accepts 3 arguments on the following way:

/sfr path file-to-delete new-file

Explaining:

/sfr	- make the request to plugin
path	- is the directory way
file-to-delete	- is the old file that you want to replace for other
new-file	- is the new file, of course

To make this plugin work is necessary that both files (old and new) stay on the same directory.

Made by bbruno5 a B5 Team.

Donate us:

  https://b5team.com/donate

---

## Revival port — Paper 1.21.1

This repository is an unofficial revival fork of [bbruno5/SpigotFileRename](https://github.com/bbruno5/SpigotFileRename). The original project is no longer maintained for current servers, so it has been ported to **Paper 1.21.1** (Java 21). All credit for the original plugin goes to its original author(s). The original license and copyright notices are preserved unchanged — see `LICENSE` in this repository (license: GPL-3.0).

Current port version: **1.0.1-lakuna.2** — see [CHANGELOG.md](CHANGELOG.md) for the port's change history.

What changed in the port:
- Maven build rebuilt (the original pom was a copy-paste leftover from another plugin); Paper API 1.21.1; Java 21. The original Java code is unchanged.
- 1.0.1-lakuna.2: the player rejection message now translates colour codes instead of printing a raw &4.
