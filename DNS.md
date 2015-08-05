At the moment you can chose between two resolvers, the [JavaScript DNS library ](./DNS#javascript-dns-library) and [libunbound](./DNS#libunbound).

If you have `Get DNS servers from OS configuration` enabled, the resolvers will first try to use the DNS servers configured in the OS. If this does not work, the configured `DNS name servers` in the add-on options are used as fallback.

You can configure more than one DNS server by separating them with a ";".

# JavaScript DNS library

Note that this resolver can only connect via TCP to the DNS servers, not UDP. So if you use this resolver, make sure your configured DNS servers accept queries over TCP. DNS servers who accept TCP connections are for example the [Google Public DNS servers](https://developers.google.com/speed/public-dns/) `8.8.8.8` and `8.8.4.4`.

The resolver will wait the time specified in `DNS connect timeout` to try to connect to the DNS server. If establishing the connection fails, the DNS server is marked as being down, and the next DNS Server is tried. At the start of Thunderbird, or the changing of the DNS servers in the option, all DNS servers are marked as alive.

**This resolver does not support DNSSEC.** Use the [libunbound](./DNS#libunbound) resolver instead.

### Advanced options

##### `extensions.dkim_verifier.dns.timeout_read_write` (Integer)

Timeout for sending and receiving data to the DNS server. To enable it, the preference must first be created.

##### `extensions.dkim_verifier.dns.jsdns.autoResetServerAlive` (Boolean)

If set to true, all DNS servers are set to alive again after a *no DNS Server alive* error occurs.

# libunbound

For this resolver to work, you need the [libunbound](http://unbound.net/documentation/libunbound.html) library, and set the correct path to it. Note that at the moment, the preferences are only loaded at the first resolve by libunbound. So in most cases, changing of the DNS preferences requires a restart of Thunderbird.

libunbound supports DNSSEC. The used trust anchor can be set by the `extensions.dkim_verifier.dns.dnssec.trustAnchor` preference. Under the advanced options, you can specify how a DKIM key that was not signed by DNSSEC should be treated. You can also mark stored DKIM keys subsequently as being secure.

### [Windows] Use the libunbound library in the DNSSEC Validator
Under Windows, the [DNSSEC Validator add-on](https://addons.mozilla.org/thunderbird/addon/dnssec-validator/) includes the libunbound library since version 2.0.1.
To use the included library, download the add-on from the [AMO website](https://addons.mozilla.org/thunderbird/addon/dnssec-validator/versions) or the [add-on homepage](http://www.dnssec-validator.cz/pages/download.html) and install it in Thunderbird. Then enable `Path relative to profile directory` and set the path to libunbound according to the installed version of DNSSEC Validator.

**Version 2.0.1**: `extensions/dnssec@nic.cz/plugins/ub_ds_windows-x86.dll`

**Version 2.1.0 and 2.1.1**: `extensions/dnssec@nic.cz/plugins/DANEcore-windows-x86.dll` or `extensions/dnssec@nic.cz/plugins/DNSSECcore-windows-x86.dll`

**Version 2.1.2**: `extensions/dnssec@nic.cz/plugins/libDANEcore-windows-x86.dll` or `extensions/dnssec@nic.cz/plugins/libDNSSECcore-windows-x86.dll`

**Version 2.2.0 and 2.2.0.1**: This version does not support Thunderbird. Because of this installing does not work. Install one of the older versions.

Note that the DNSSEC Validator add-on must only be installed, not enabled for this to work.

### [Linux] Install the libunbound library with the package manager
1. Install the libunbound2 package.
2. Disable `Path relative to profile directory`.
3. Set path to `libunbound.so.2`.

_Tested under Ubuntu._

### [OSX] Install from Source
1. Download and install libunbound from https://www.unbound.net/download.html
2. Select the DKIM_Verifier's Preferences > General > DNS
3. Select Resolver `libunbound`
4. If you have also installed the unbound server daemon and want to use it for caching:
  1. Disable `Get DNS server from OS configuration`
  3. Set DNS server to `127.0.0.1:53`
5. Disable `Path relative to profile directory`
6. Set path to `[your-prefix-here]/lib/libunbound.2.dylib`
7. Restart Thunderbird

### Advanced options
With the string preference `extensions.dkim_verifier.dns.libunbound.conf`, you can specify a [unbound.conf](http://unbound.net/documentation/unbound.conf.html) file to be loaded through `ub_ctx_config`.

With the integer preference `extensions.dkim_verifier.dns.libunbound.debuglevel`, you can specify a debug level to be set through `ub_ctx_debuglevel`.
