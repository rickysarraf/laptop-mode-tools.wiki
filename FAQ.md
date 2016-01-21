<h2 style="margin-bottom:30px; margin-top:40px">1. Things You Might Want To Know</h2>

<div style="margin-left:40px">

  <h3>Mailing list</h3>

There is a laptop-mode mailing list <a href="https://groups.google.com/d/forum/laptop-mode-tools">here</a>, on which you are free to discuss anything related to laptop mode, laptop mode tools, and power saving in general. Mailing list <a href="https://groups.google.com/d/forum/laptop-mode-tools">archives</a> are also available.

<h3>My USB Mouse / Keyboard stops working after seconds of inactivity</h3>

Many devices advertise power savings but misbehave when power savings
is triggered. Laptop Mode Tools, by default, enabled power savings
for all devices.

If you have devices, that mis-behave when running on battery, you
can blacklist them.

For details on blacklisting the device, please refer to the configuration
details in _**/etc/laptop-mode/conf.d/runtime-pm.conf**_

  <h3>Spinning down too many times may kill hard drives</h3>

Desktop hard drives (Magnetic Rotational Drives) are usually rated for only 40,000-50,000 spinups, and one spinup every 10 minutes will kill your 40,000-spinup HD in 277 days. So this is NOT recommended for server use, unless you increase the spinup interval dramatically, to say once every hour or two. Laptop hard drives are usually rated for around 300,000 spinups, so those will last about 2083 days or 6 years if you have them powered on 24-7.

Note: With newer SSD Drives (Flash Storage/MTD), the above mentioned problem does not apply.

  <h3>If my machine crashes or runs out of power, will I lose all my work?</h3>

If you have laptop mode enabled and your machine crashes, then you will lose up to MAX_LOST_WORK_SECONDS seconds of work. If you really need to have something written to disk, issue the "sync" command. If you have laptop mode enabled and your machine runs out of power, you will not lose as much work (provided you have an ACPI laptop, as most current PC laptops are) because laptop mode is automatically disabled when the battery almost runs out.

  <h3>Linux Journal article</h3>

There's an article in the Linux Journal September 2004 issue. It can be found online at <a href="http://www.linuxjournal.com/article/7539">http://www.linuxjournal.com/article/7539</a>. It's not really up-to-date anymore BTW. The most important conclusion from the article is that it doesn't really pay to increase the spun-down time over a minute. I often get mails in which people tell me that they want to go up to one hour or more without disk activity. This is nice for noise reduction purposes, but not for saving power.

  <h3>FOSDEM 2006 presentation</h3>

I did a talk on power saving, Laptop Mode and the Laptop Mode Tools at FOSDEM 2006. A pdf version of the presentation can be downloaded <a href="internal:tools/presentations/Laptop%20Mode%20FOSDEM%202006.pdf">here</a>.

</div>



<h2 style="margin-bottom:30px; margin-top:40px">2. Relationship with Other Packages</h2>

<div style="margin-left:40px">

  <h3>What does all this have to do with Smart Spindown?</h3>

Nothing really. You use Smart Spindown if your hard drive can't spin down by itself, or if you're irritated by repeated spindown attempts while you're actually actively using the computer and don't want spindowns at all. It's not well-integrated with Laptop Mode Tools and it isn't maintained at the moment, so I'd advise against using it. :)

<h3>What is the relationship between Laptop Mode Tools and the script in the kernel documentation?</h3>

Laptop Mode Tools is a fork of the script in the kernel documentation. The script in the kernel documentation is currently pretty much unmaintained AFAIK, so I don't recommend using it.

<h3>What is the relationship between the Ubuntu package "laptop-mode" and the Debian package "laptop-mode-tools"?</h3>

There is a big thread about this on ubuntuforums, <a href="http://ubuntuforums.org/showthread.php?t=36976">http://ubuntuforums.org/showthread.php?t=36976</a>. Ubuntu used to have a rather outdated package for controlling laptop mode, based on the aforementioned kernel documentation script. Laptop mode tools basically is a much more recent version of the same code. Ubuntu has switched to laptop-mode-tools somewhere in 2006.

  <h3>How does Laptop Mode Tools relate to noflushd?</h3>

It doesn't. Don't install both together. Noflushd does the same thing for your disks as laptop mode tools if you don't run a journaling filesystem such as ext3, ReiserFS or XFS. If you do, Laptop Mode Tools is currently your only option.

</div>



<h2 style="margin-bottom:30px; margin-top:40px">3. Is Laptop Mode Enabled?</h2>

<div style="margin-left:40px">

  <h3>How do I check if laptop mode is enabled?</h3>

Execute <span style="font-family: monospace;">cat /proc/sys/vm/laptop_mode</span>. If it contains a nonzero value, then laptop mode is enabled, if it says 0, then it isn't.

  <h3>What's <span style="font-family: monospace;">/var/run/laptop-mode-enabled</span> got to do with things?</h3>

Well, this file is created and destroyed by the <span style="font-family: monospace;">laptop-mode</span> init script to enable/disable laptop mode activity. If this file is not present, then laptop mode tools will not do a thing except disable itself, even when you unplug your computer from the mains.

  <h3>And what about <span style="font-family: monospace;">/etc/default/laptop-mode</span>?</h3>

That's only supported for backward compatibility with the old Ubuntu <span style="font-family: monospace;">laptop-mode</span> package. It contains a setting using which you can enable or disable laptop mode entirely.

</div>



<h2 style="margin-bottom:30px; margin-top:40px">4. Configuration Questions / Issues</h2>

<div style="margin-left:40px">

  <h3>Can I run Laptop Mode Tools on a Desktop machine?</h3>

Yes. Laptop Mode Tools is a generic power savings tool for Linux. It picked the name <b>Laptop</b> Mode Tools because power savings is more obvious on laptops. But there are many users that run Laptop Mode Tools on Desktops, Headless Jukeboxes, and even Servers.

  <h3>Can I force laptop mode on/off?</h3>

Yes, kind of. If you want to manually control laptop mode, you need to set all ENABLE_LAPTOP_MODE_* to 1, and then control laptop mode by manually calling the <span style="font-style: italic;">/etc/init.d/laptop-mode</span> script with the "start" and "stop" arguments.

Note that the <i>/usr/sbin/laptop_mode</i> command does not support the "start" and "stop" commands anymore. These commands interfere with the low-battery detection code, and they default to "auto" for that reason. This design flaw will be corrected by the 2.x major release, which will feature a profile-based configuration system that will allow manual profile switching without interfering with the low-battery detection code.

  