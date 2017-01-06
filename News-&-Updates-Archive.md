The News & Updates Archive contains information that previously appeared in
News & Updates section of the onoff README.

### onoff v1.0.0 - No more superuser issues with user pi on Raspbian

User pi on recent versions of Raspbian can access GPIOs without superuser
privileges and the techniques for avoiding superuser issues previously
described in section "How to handle superuser issues" no longer need to be
applied. Section "How to handle superuser issues" has since been removed from
the documentation.

One of the techniques for avoiding superuser issues on older versions of
Raspbian was titled "Resolving superuser issues with onoff". This technique
is no longer supported with onoff v1.0.0 or higher.

### onoff v0.3.0 - Breaking persistentWatch change

The persistentWatch option that was supported by onoff v0.1.2 through v0.2.3
was removed with onoff v0.3.0. As of v0.3.0 watchers are always persistent.
Note that this is a breaking change as the persistentWatch option defaulted
to false which resulted in one-shot watchers.

If you were explicitly setting persistentWatch to true, the migration step is
easy, simply remove the persistentWatch option.

If you were explicitly setting persistentWatch to false, or letting it default
to false, you'll need to re-work your code. If one-shot watchers are needed,
the effect can be achieved by calling unwatch or unwatchAll in the watcher
callback the first time it's called.

### Newsflash - November 2nd 2015

The mechanisms that enable user pi on Raspbian to access GPIOs without
superuser privileges function correctly in the 2015-05-05 release of Raspbian
Wheezy. However, if Raspbian Wheezy is upgraded with `sudo apt-get update` and
`sudo apt-get upgrade`, these mechanisms will break. This is a known
[Raspbian Wheezy issue](https://github.com/raspberrypi/linux/issues/1117). The
issue also describes how to work around the problem. Note that this is only an
issue on Raspbian Wheezy. On Raspbian Jessie the mechanisms function correctly.