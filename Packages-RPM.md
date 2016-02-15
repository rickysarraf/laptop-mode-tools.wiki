<h3>Package Source / Downloads</h3>
<b>The tarball ships a rpm spec file which can help build the binary rpm package.</b> You can try to use:
<pre style="margin-left:80px">  rpmbuild -tb laptop-mode-tools-1.XX.tar.gz</pre>
This should create you the final rpm binary package.
(This command should work on any RPM based distribution. If you run into any problems, please report)

<br><h3>Pre-Built Binaries</h3>, based on the steps mentioned above

<ol>
  <li>Make sure you have a kernel that supports laptop mode. Any version starting from 2.6.6 should do, or any version that includes the file /proc/sys/vm/laptop_mode.</li>
  <li>Make sure you have <a href="http://sourceforge.net/projects/acpid/">acpid</a> (preferred for PC-style laptops), <a href="http://www.worldvisions.ca/%7Eapenwarr/apmd/">apmd</a> (for older PC-style laptops that don't support ACPI) or <a href="http://pbbuttons.sourceforge.net/projects/pbbuttonsd/">pbbuttonsd</a> (for Apple hardware) installed.

Note: The dependency on a power management daemon is not required anymore. Laptop Mode Tools, since around version 1.56+, has support for kernel hotplug events. Thus Laptop Mode Tools will instantly act on the power saving measures as and when the machine has a state change.
  </li>
</ol>

<br><h3>Downloads</h3>
<a href="internal:tools/downloads/rpm/fedora/laptop-mode-tools-1.68.1-1.noarch.rpm">laptop-mode-tools-1.68.1-1.noarch.rpm</a>
<a href="internal:tools/downloads/rpm/fedora/laptop-mode-tools-1.68-1.noarch.rpm">laptop-mode-tools-1.68-1.noarch.rpm</a>


<h3>Installation instructions</h3>
Download the package and install it  using the following command:
<pre style="margin-left:80px">  rpm -ihv laptop-mode-tools-y.xx-1.rf.noarch.rpm</pre>
where y.xx should be replaced by the version number.

As an alternative, you can subscribe to the <a href="http://dag.wieers.com/rpm/">DAG RPMforge repository</a>, which generally contains recent packages for Fedora.