ZenIRCd release notes
=====================

ZenIRCd is an IRC server built primarily for the ZEnet IRC Network. It is
based on UnrealIRCd 6 and shares its code, server-to-server protocol,
module ABI and configuration syntax. Changes made by the UnrealIRCd
project reach ZenIRCd through upstream syncs, listed for each release
below. For the details of those, see the
[UnrealIRCd release notes](https://github.com/unrealircd/unrealircd/blob/unreal60_dev/doc/RELEASE-NOTES.md).

ZenIRCd 0.0.1
-------------
*Not released yet.* This is the first ZenIRCd version. It is based on
**UnrealIRCd 6.2.8** and includes all of its fixes, including every
security fix from 6.2.7.1 (among them the critical CVE-2026-114713).

### Upgrading from UnrealIRCd
ZenIRCd can replace UnrealIRCd 6 on an existing network. It links with
UnrealIRCd 6 servers and works with the same services (Anope, Atheme),
clients and configuration files.

* The control script is `./zenircd` and the binaries are `bin/zenircd`
  and `bin/zenircdctl`. The old `unrealircd` names are kept as symlinks.
* The default install directory is `~/zenircd-server`.
* The main configuration file is `conf/zenircd.conf`. If it is missing,
  `conf/unrealircd.conf` is used.
* The PID file is `data/zenircd.pid`. Update cron jobs, systemd units
  and scripts that read `data/unrealircd.pid`.
* `./Config` can import build settings and 3rd party modules from a
  previous UnrealIRCd source directory.
* Third party modules for UnrealIRCd 6 keep working, and the module
  manager still uses the unrealircd-contrib repository.

### Differences from UnrealIRCd
* Server identity: the version reply, banners, `/INFO`, logs and
  messages say ZenIRCd (`ZenIRCd-0.0.1`). Linked servers and services
  still see the link-compatible identifiers (eg the `UnrealIRCd-`
  prefix in `PROTOCTL EAUTH` and the `unrealircd.org/*` message tags).
* `./zenircd upgrade`, `hot-patch` and `cold-patch` are disabled,
  because they would install UnrealIRCd code over ZenIRCd. Updates come
  through ZenIRCd releases instead.
* Crash reports are only written locally. They are never uploaded to
  the UnrealIRCd crash server.
* HTTP requests (remote includes, the module manager, webhooks) send a
  ZenIRCd User-Agent, and the built-in webserver identifies as ZenIRCd.
* JSON-RPC: an `rpc-user` block without `rpc-class` is now a config
  error. UnrealIRCd only warns, and then gives that account **full**
  access. If your config has such a block, add `rpc-class full;` (or a
  restricted class such as `read-only`) before upgrading.
* Remote includes: an incomplete or malformed download and a URL
  that is too long now give an error, instead of loading a partial
  or wrong file. In builds with libcurl, an `https://` URL can no longer
  be redirected to an insecure protocol.
* Stopping the server while it is still starting no longer overwrites
  the saved bans and other databases with empty ones.
* `/RESTART` saves the bans and other databases before restarting.
* A `/REHASH` while the hostname of a link block is being resolved now cancels
  that connect attempt. Before, the server still connected with the old link
  block (even if it was removed) once the DNS answer arrived.
* An empty filename in `set::geoip-mmdb`, `set::geoip-classic` or
  `set::geoip-csv` gives a config error instead of a crash, and a damaged
  header in an encrypted database is refused instead of hanging the server.
* The CA certificate bundle is newer (curl, 2026-12-03). It no longer
  trusts five root certificates that Mozilla removed: Buypass Class 2 and
  Class 3, QuoVadis Root CA 1 G3 and 3 G3, and Certigna Root CA.
* Support and bug reports go to
  [GitHub issues](https://github.com/zenircd/zenircd/issues), not to the
  UnrealIRCd forums or IRC channel. Security issues are reported
  privately, see [SECURITY.md](../SECURITY.md).

### Enhancements
* WEBIRC gateways can update the IP of a user who is already connected,
  with the new opt-in `proxy::allow-ip-update`. This avoids a visible
  quit and rejoin when a web user comes back from a different IP.
  Other servers learn the new IP through a new server-sourced `CHGIP`
  command, which stock UnrealIRCd ignores.
  See [docs/WEBIRC-IP-UPDATE.md](../docs/WEBIRC-IP-UPDATE.md).

### Fixes
* maxperip: per-IP connection counts stayed wrong after a user's IP
  changed (through WEBIRC IP updates or `CHGIP`). This could leave
  phantom connections that locked out users of an IP.
* The oper filter of `WHO` now follows usermode `+H`, like the rest of
  the `WHO` output does.
* A multiline message that is refused (for example by `+m` or a ban) now
  gives the sender the normal error, instead of disappearing silently.
* The `join-flood` limit now always uses the settings of the user's own
  group. Before, a `set::anti-flood` block for a custom security group
  could turn the limit off for everyone.
* Blacklist (DNSBL) replies for an old IP are ignored after a WEBIRC
  gateway sets the real IP. The user could be banned for a listing of
  the gateway.
* In channels with mode `+D`, a host change no longer reveals hidden members
  to clients with the `chghost` capability.
* Text bans: the limit of 15 per channel is enforced again (existing bans
  stay), and a `censor` text ban that matches everything is refused.
* Channel operators without `+v` keep their part message in `+m` channels.
* The same nick can be on both the `WATCH` and the `MONITOR` list.
* A rule with too many arguments for a function and an unknown
  `set::server-linking::autoconnect-strategy` now give a config error.
* With `set::send-isupport-updates`, tokens that disappear on rehash are
  announced as removed.
* Removing a DCC file ban through services now reaches all servers.
* geoip_classic: the default database filenames work again.

### Security hardening
* The send code now refuses to send any line with an embedded CR or LF,
  and logs a `[BUG]` error instead (without the line contents). This is
  defence in depth against the bug class behind CVE-2026-114713, where
  a forged command could be smuggled into a line.

### Shipped libraries
* c-ares 1.34.9, PCRE2 10.50 and Jansson 2.15.1, all security releases
  and newer than what UnrealIRCd 6.2.8 ships.

### Upstream sync
* Synced with UnrealIRCd 6.2.8 (upstream commit `42ceb6dae`), plus the fix
  for message tags of `+H` channels being lost when linked with a server
  without `MTAGS` support (upstream commit `0f0cecd62`).
