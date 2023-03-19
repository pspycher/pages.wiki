* `\` Backslash in Commandline erlaubt auf nächster Zeile weiterschreiben
* `/etc/X11/[XF86Config-4]` X-Windows Konfigfile
* `startx` oder `xinit` startet X-Windows
* `<ctrl+alt+backspace>` beendet X-Windows
* `<ctrl+alt+F7>` zurück zu X-Windows
* `<ctrl+alt+[F1-F6]`(javascript:;)> Virtual Console 1-6
* `set` Zeigt Uservariablen an
* `/sbin/lilo` Startet LInuxLOader. VORSICHT: Schreibt MBR!
* `-v` verbose
* `-t `test (wichtig um zu schauen ob alles OK.)
* `/etc/lilo.conf` Konfigfile von LILO
* `/etc/inittab` Boottabelle ???
* `/etc/fstab` Filesystem Tabelle. Listet was beim Booten mounten >> mount
* `/boot/boot.b` Bootfile ???
* `/etc/sysconfig/networking/devices/ifcfgeth0` Aktuelle IP Konfig.
* `/var/log/` Dort sind die Logfiles zu finden.
* `reboot` Reboot
* `halt -h` reboot ?
* `kill -9 PID` Kill a process "sudo kill -9"
* `killall`
* `pkill`
* `xkill`
* `shutdown -t3 -r now` =<ctrl+alt+del>
* > `-r` now reboot
* > `-h` now halt
* `sudo user` wechselt nur für command temporär zu root
* `sudo -s user` wechselt permanent zu root

* `init 3` change runlevel. VORSICHT !
* > `2`
* > `0` Shutdown
* > `5` Grafikmode
* `lsmod` listet alle Kernelmodule
* `modinfo` listet Moduleinfo eines einzelnen Modules

* `fdisk -l` listet gefundene disks und cdroms
* `mount` listet aktuelle mounts
* `mount /dev/fd0 /mnt/floppy` Mountet Floppy
* `mount /dev/hda1 /mnt/windows/c` Mountet drive hda1 nach /mnt/windows/c
* `mount /dev/sda1 /mnt/usb` Mountet usb device sda1 nach /mnt/usb
* `umount /dev/hda1` Unmountet hds1
* `lsusb` listet USB Devices
* `dmesg` listet messages log

* `tcpdump` Startet [PacketSniffer](javascript:;)
> `-i` eth0 interface eth0
> `-l` Buffer
> `-n` no DNS
> `-x` Hexdump
* `netconfig` Netzwerkkonfiguration
* `iptables -save` speichert iptables FW
> `-restore` schreibt gesavte iptables zurück
* `service` Services starten/stoppen
* `iptables start` startet iptables
> `stop`
> `restart`
> `save`
> `panic` löscht iptables und macht FW zu
* `ntsysv` Services definieren, die bei reboot aktiviert werden
> `tksysv` "
> `chkconfig` "
* `split` File zerstückeln
* `cat append` File zusammensetzen
* `socksify telnet 1.1.1.1` Telnet auf adr 1.1.1.1 wird socksified
* `rpm -qa` Listet alle RPM's
* `lsmod` Listet Kernelmodules
* `uname -a` Zeigt Kernelversion
*** `cat /etc/lsb-release`** Release Version anzeigen
* `ipsec lock` Listet ipsec Infos
* `ipsec barf` debug ipsec
* `ipsec ranbits 256 > file` generiert neuen Schlüssel (256Bit)
* `whereis xxx` findet Pfad der gesuchten Applikation (xxx)
* `dig @cns2 AXFR bfh.ch | grep -e "IN\s*A" | grep -v 147.87` alle A records welche nicht auf eine 147.87ger addi zeigen
* `dig @cns2 AXFR bfh.ch | grep -e "IN\s*CNAME" | grep -ve "CNAME.*bfh.ch.$"` alle CNAMEs welche nicht auf einen bfh.ch namen zeigen
* 'recode windows-1252.. file_to_change.txt' Korrigiert End of Line CR Problem mit Windows-Linux