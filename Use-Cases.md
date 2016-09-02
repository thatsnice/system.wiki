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

## Less squishy

* Systemd provides a D-Bus API to control service management and access system settings, as well as bindings to do that from Python, node.js, php, lua, Qt… GNOME is relying on these services.
  * NOTABLY, anything with a sane CLI or RESTful API is automatically readily accessible from these platforms. This is not an impressive capability.
* Systemd can run without any configuration change in a virtual machine or a container. It will automatically skip unwanted services
  * whoopty dooo
* Systemd provides full watchdog support. If configured to do so, PID 1 will enable the watchdog and will perform the watchdog notifications itself. Suitably configured services use systemd as the watchdog, and notify it regularly to be considered alive. In this way, the whole system is supervised, with the hardware supervising systemd, and systemd supervising the rest.
* Systemd can be used used inside the initramfs (see dracut on Fedora), which means the same code serves an additional purpose, and there's less stuff to maintain. It can also hand control back to the initramfs at shutdown, making it possible to cleanly unmount the root filesystem even in very complicated, stacked setups.
  * I'm pretty sure this is true of existing alternatives as well?
* Systemd is introspectable and easy to debug: in addition to the ability to provide debugging output and a debugging shell much earlier in the boot process than other boot systems can, systemd features command-line and GUI tools to debug the state of individual services and understand precisely why they fail to work correctly.
  * I (rdeforest) need to look into this since it would help in the situation I mentioned before with wonky net slowing down boot
  * On the other hand, Debian already had this in the form of the initramfs having busybox and being easy to extend
* Systemd is moving strongly in the direction of configuration-less system (i.e. “empty /etc/”). So /etc/fstab might be empty on a system with a GPT partition table, with partitions mounted in appropriate places based on their type id. This means that the configuration of the common one-machine-one-disk setup becomes even simpler.
  * I'm not sure if this is good or not. /etc has been a public interface for a long time, so this is likely breaking compatibility with legacy software.
  * This "feature" may not be a goal of the NiceSystem

# Observed

Here we note aspects of systemd in the wild. What does /sbin/init do? That kind of thing.