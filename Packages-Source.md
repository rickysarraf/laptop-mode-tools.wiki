<h3>Installation Instructions</h3>

First, check above if there is a package for your distribution listed on the <a href="internal:packages">packages page</a>. If one exists, it is preferable to install that. If not, then do the following:

<ol>
  <li>Make sure you have a kernel that supports laptop mode. Any version starting from 2.6.6 should do, or any version that includes the file /proc/sys/vm/laptop_mode.</li><br>
  <li>Make sure you have <a href="http://sourceforge.net/projects/acpid/">acpid</a> (preferred for PC-style laptops), <a href="http://www.worldvisions.ca/%7Eapenwarr/apmd/">apmd</a> (for older PC-style laptops that don't support ACPI) or <a href="http://pbbuttons.sourceforge.net/projects/pbbuttonsd/">pbbuttonsd</a> (for Apple hardware) installed.
                 Note: The dependency on a power management daemon is not required anymore. Laptop Mode Tools, since around version 1.56+, has support for kernel hotplug events. Thus Laptop Mode Tools will instantly act on the power saving measures as and when the machine has a state change.
  </li><br>

  <li>Download the file (laptop-mode-tools_x.y.tar.gz, where x.y is the version number) further down this page, and extract it using:
<pre style="margin-left: 80px;">tar xzf laptop-mode-tools_x.y.tar.gz</pre></li>
  <li>Become root and install it:
<pre style="margin-left: 80px;">su
(type your root password)
cd laptop-mode-tools_x.y
./install.sh
</pre></li>
<li>If you are running Slackware, add this line: <pre style="margin-left: 80px;">/etc/rc.d/init.d/laptop-mode restart</pre> to your rc.local.
</li></ol>

<h3>Downloads</h3>
<a href="internal:tools/downloads/laptop-mode-tools_1.68.1.tar.gz">laptop-mode-tools_1.68.1.tar.gz</a>
