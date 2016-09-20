NAME
----

amplet2 - AMP measurement daemon

SYNOPSIS
--------

**amplet2** \[**-dhrvx**\] \[**-c** *config*\] \[**-I** *iface*\]
\[**-4** *address*\] \[**-6** *address*\] \[**-Z** *microseconds*\]

DESCRIPTION
-----------

**amplet2** is the process responsible for scheduling the tests to other
machines in the AMP mesh, or to nominated ad-hoc targets. It can also
run servers for tests that require cooperation from an end host to
perform, such as throughput tests.

OPTIONS
-------

**-c, --config** *`config`*
Read configuration information from the file *config*. The default
configuration file is /etc/amplet2/client.conf.

**-d, --daemonise**
Detach and daemonise the process.

**-h, --help**
Show summary of options.

**-I, --interface** *`iface`*
Specifies the interface (device) that tests should use when sending
packets. By default the interface will be selected according to the
routing table.

**-r, --noremote**
Do not attempt to update test schedules from a remote server.

**-v, --version**
Show version of program.

**-x, --debug**
Enable extra debugging output.

**-Z, --interpacketgap** *`microseconds`*
Minimum number of microseconds between sending probe/query packets.

**-4, --ipv4** *`a.b.c.d`*
Specifies the source IPv4 address that tests should use when sending
packets to IPv4 targets. This address must belong to one of the
interfaces. By default the IPv4 address of the outgoing interface will
be used.

**-6, --ipv6** *`a:b:c:d:e:f:g:h`*
Specifies the source IPv6 address that tests should use when sending
packets to IPv6 targets. This address must belong to one of the
interfaces. By default the IPv6 address of the outgoing interface will
be used.

FILES AND DIRECTORIES
---------------------

*/etc/amplet2/clients/*
Default client configuration directory.

*/etc/amplet2/clients/default.conf*
Default client configuration file.

*/etc/amplet2/nametables/*
Default client nametable directory.

*/etc/amplet2/keys/*
Default location for client SSL keys/certificates.

*/etc/amplet2/schedules/*
Default client schedule directory.
SEE ALSO
--------

**[[amplet2-remote|amplet2-remote]]**(8),
**[[amp-icmp|amp-icmp]]**(8),
**[[amp-trace|amp-trace]]**(8),
**[[amp-dns|amp-dns]]**(8),
**[[amp-throughput|amp-throughput]]**(8),
**[[amp-http|amp-http]]**(8),
**[[amp-tcpping|amp-tcpping]]**(8),
**[[amp-udpstream|amp-udpstream]]**(8).

SECURITY
--------

While **amplet2** can be run unprivileged, many of the tests that it
performs require higher level access. **amplet2** will need root
privileges to run any test that uses raw sockets (icmp, traceroute).

AUTHOR
------

amplet2 was written by Brendon Jones &lt;<brendonj@waikato.ac.nz>&gt;.

This manual page was written by Brendon Jones
&lt;<brendonj@waikato.ac.nz>&gt;.