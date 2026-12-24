# Licensing

`abgeordnetenwatch-cli` is licensed under the
[GNU Affero General Public License v3.0 or later](LICENSE) (AGPL-3.0-or-later).
There is no other licensing option.

You are free to use, modify, and distribute it under those terms.

The key obligation is the AGPL's **§13 network clause**: if you run a modified
version of this software to provide a service to others over a network, you must
make the complete corresponding source code of your modified version available
to the users of that service. The usual copyleft terms also apply when you
distribute the software or works based on it.

The only third-party dependency that ships with the package,
[`commander`](https://github.com/tj/commander.js), is MIT-licensed and compatible
with the AGPL.

> **The licence above covers this CLI's own source code only — not the data it
> fetches.** The abgeordnetenwatch.de data served by the API is released
> separately under **CC0 1.0** (public domain); see [DATA_LICENSE.md](DATA_LICENSE.md).

---

Copyright © 2026 Sebastian Schürmann. All rights reserved.

## Container images

The container images of a release contain, besides this software, the packages of their base
image ([distroless](https://github.com/GoogleContainerTools/distroless) Node.js on Debian 13),
each under its own licence. Their sources are Debian's and Node.js's; the image SBOMs attached
to each release list every package with its version and licence.
