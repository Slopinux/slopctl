# slopctl

Controls the services of [Slopinux](https://github.com/Slopinux/slopinux). It asks `slopinit`, the first
process, and only root may do that. slopctl is written from scratch in C and needs only the Linux kernel.

```
slopctl list
slopctl status|start|stop|restart|disable NAME
slopctl enable [--now] NAME
slopctl reload [NAME]
slopctl poweroff|reboot
```

In the answer to `status`, `exit` is how the last process ended: its status, such as `3`, or
`killed by signal 9`.

If a service does not start or its file is wrong, `start`, `status` and `reload` say why. The status of
`reload` is 1 if it could not do everything, and a running service whose new file is wrong goes on as before.
For that `slopinit` must be as new as this version.

`slopinit.header` pins the protocol, which belongs to
[slopinit](https://github.com/Slopinux/slopinit).
[docs/slopctl/STATUS.md](docs/slopctl/STATUS.md) says what is missing.
[CONTRIBUTING.md](CONTRIBUTING.md) says how to build, test and release it.
