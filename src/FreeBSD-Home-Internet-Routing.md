title: FreeBSD Home Internet Routing
date: 2026-11-29
css: style.css
tags: freebsd routing


## FreeBSD Home Internet Routing

After writing the OpenBSD and Linux home internet routing posts, I started this one as a challenge to myself. Prior to this, the last time I had used FreeBSD was version 4 in college around the year 2000. I did not necessarily expect much, but this has turned out to be my favorite of the router builds. It's fast like the Linux build, but has the "classic UNIX" feel and conceptual legibility of the OpenBSD build.

I began by carrying over the most successful parts of the Linux router build. I am serving local DNS and DHCP 4+6 using ```dnsmasq```, and using ```dhcpcd``` to request IPv6 prefix delegation from my ISP. This is in contrast to my OpenBSD setup where, in its last iteration, I was using base packages for all of these services. ```dnsmasq``` can update local DNS to resolve the dynamically assigned addresses of its local clients. I have found this very convenient.

Like my OpenBSD build, the firewall is ```pf```. 

FreeBSD by default relies on a single config file, ```/etc/rc.conf```, for basic network and service config. I try to avoid big monolithic config files at work, but for a hand-tuned home device, it's nice and compact. Here's mine (minus defaults):

```
gateway_enable="YES"
ipv6_gateway_enable="YES"
pf_enable="YES"
pf_rules="/etc/pf.conf"
pflog_enable="YES"
dnsmasq_enable="YES"
dhcpcd_enable="YES"
ipv6_cpe_wanif="igb0"
ifconfig_igb1="inet 192.168.11.1 netmask 255.255.255.0"
ifconfig_igb1_ipv6="inet6 auto_linklocal"
dnsproxy_enable="YES"
```

```gateway_enable``` and its ipv6 counterpart enable IP forwarding in the kernel. ```ipv6_cpe_wanif``` tells FreeBSD to accept router advertisements on the specificed WAN interface, which it would otherwise reject due to being configured as a router (ie with forwarding enabled). I found that I had to enable IPv6 link local addressing explicitly on my LAN interface. Otherwise ```dnsmasq``` could not configure the ISP-delegated prefix on it.

On the Linux router, I was using the ```stubby``` encrypted DNS forwarder to convert ```dnsmasq``` upstream requests to DNS-over-TLS. ```stubby``` worked well, but it's apparently minimally maintained. Here I am using AdGuard's [dnsproxy](https://github.com/adguardteam/dnsproxy/releases) instead. AdGuard builds official releases for FreeBSD (it is a golang single executable), but no service is packaged. With LLM assistance I tried my hand at the somewhat arcane art of FreeBSD service file creation:

```
$ cat /usr/local/etc/rc.d/dnsproxy 
#!/bin/sh

# PROVIDE: dnsproxy
# REQUIRE: NETWORKING
# KEYWORD: shutdown

. /etc/rc.subr

name="dnsproxy"
rcvar="dnsproxy_enable"

pidfile="/var/run/${name}/${name}.pid"
procname="/usr/local/bin/${name}"

: ${dnsproxy_enable:="NO"}
: ${dnsproxy_user:="dnsproxy"}

command_user="${dnsproxy_user}"
command="/usr/sbin/daemon"
command_args="-c -f -p ${pidfile} -o /var/log/dnsproxy.log ${procname} -l 127.0.0.1 -p 5454 --cache -u quic://dns.quad9.net -f https://dns.google/dns-query"

start_precmd="dnsproxy_precmd"

dnsproxy_precmd()
{
    if [ ! -d "/var/run/${name}" ]; then
        install -d -o "${dnsproxy_user}" -g "${dnsproxy_user}" -m 0755 "/var/run/${name}"
    fi
    if [ ! -f "/var/log/${name}.log" ]; then
        install -o "${dnsproxy_user}" -g "${dnsproxy_user}" -m 0600 /dev/null "/var/log/${name}.log"
    fi
}

load_rc_config $name
run_rc_command "$1"
```

Even with LLM assistance, this took a few tries to get right. The dnsproxy user has to be created separately, but the ```dnsproxy_precmd``` section at the bottom ensures other required files are automatically created with proper ownership.

After I had routing worked out, I decided to try running some VMs with FreeBSD's built in hypervisor, bhyve, and the [vm](https://github.com/freebsd/vm-bhyve) management CLI. So far, it seems like a great virtualization stack, fast but without ```libvirt```'s complexity.

Next up, I plan to try running full AdGuard Home in a jail. I have no plans for a "NetBSD Home Internet Routing" article, but who knows what the future holds.
