# From https://wiki.debian.org/Debate/initsystem/systemd

## Squishy stuff

* initial advertisement
  * clean and efficient design
  * new functionality that makes the life of users, administrators and packagers easier
  * reliable and easy service management
  * cleaner dependencies
  * service monitoring
  * security features
  * global system integration
  * session management
  * multi-seat
  * unified system interfaces
  * integration with udev, D-Bus and other system services
  * speed improvements
  * shell-less design (?!)
  * ability to remove optional components
  * lower memory footprint
* architecture
  * handle the entire boot process from head to toe, without needing to use any of the existing shell scripts.
    * what is "the entire boot proces"? What do alternatives not handle that systemd does and why should systemd be in charge of them?
    * why is not using legacy scripts a goal?
  * CLI is argued by proponents to be the best available.
  * "unit" file format is asserted to be a selling point.
  * Quick boot times.
    * Systemd advocates claim 1 second boot times, presumably timed from start of process 1 to computer being usable.
    * I can attest that this is not always the case, such as when the network is misbehaving. Alternatives may not be better, but we have to be realistic.
  * Advocates assert the transition plan was easy. This applies to us in our goal of making ours a drop-in replacement.
* functionality
  * Systemd uses control groups to ensure that any service, regardless of its state, can be shut down properly
  * Systemd extends the [[logging|Logging]] features of the system in many ways with journald, and can remain integrated with the existing rsyslog daemon. Logs are in a structured f
  * Systemd's virtual TTY management allows real multi-seat support, and revoking access to input devices on session switch
  * Systemd can trivially add security settings to a service without any need to patch it: user/group change, chroot, private network, private /tmp, read-only access to parts of the tree, tcp wrappers, filtering system calls, ?NoNewPrivileges (kernel feature to avoid privilege changes), limiting effective capabilities, limiting whatever the kernel provides in an integrated manner (device bandwidth, CPU usage, memory usage, OOM settings, nice levels, timer slack, ulimits…)

...