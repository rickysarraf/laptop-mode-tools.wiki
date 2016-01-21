<h3>Introduction</h3>

Laptop mode is a kernel "mode" that allows you to extend the battery life of your laptop. It does this by making disk write activity "bursty", so that only reads of uncached data result in a disk spinup. It causes a significant improvement in battery life (for usage patterns that allow it).

The initial version, written by Jens Axboe, appeared in Linux 2.4.23. A port by Bart Samwel has been included in kernels starting from 2.6.6. This page was originally written by Bart Samwel to host his 2.6 port; as the port has been merged a long time ago, the current page only serves as a placeholder.

<h3>Usage</h3>

Install the <a href="internal:<front>">laptop mode tools</a>, they contain all you need to use laptop mode. Read the included manual page <span style="font-family: monospace;">laptop-mode.conf</span> and the <a href="faq">FAQ</a>.

<h3>Bug reports</h3>

Please create an issue on the [Issue Tracker](https://github.com/rickysarraf/laptop-mode-tools/issues), or mail/CC bug reports and feature requests to <a href="mailto:rrs@researchut.com ">Ritesh Raj Sarraf</a> or send them to the [Laptop Mode Tools Mailing List](https://groups.google.com/d/forum/laptop-mode-tools). If you post them on the linux kernel mailing list I will probably not see them.


<h3>Linux Journal Article</h3>

The September 2004 issue of <a href="http://www.linuxjournal.com/">Linux Journal</a> contains an <a href="http://www.linuxjournal.com/article.php/7539">article</a> on Laptop Mode (written by <a  ref="http://www.samwel.tk/bart">me</a>). I'll take this opportunity to point out a number of changes that have taken place since the article was written.

<ol>

<li><i>Setting it up:</i> the whole setup process has been simplified by the introduction of <a href="wiki">laptop mode tools</a>. Installing them is all you need to do to get laptop mode up and running. If you're running <span style="font-family: monospace;">acpid</span> or <span style="font-family: monospace;">pbbuttonsd</span>, laptop mode tools will automatically start when your laptop goes into battery mode. In addition, the laptop mode tools package will automatically manage your hard drive's idle timeout and power management settings (if you've configured it properly, of course), so you don't have to worry about manually invoking <span style="font-family: monospace;">hdparm</span> anymore.</li>
</li>

<li><i>Configuration:</i> the article mentions configuration settings in <span style="font-family: monospace;">/sbin/laptop_mode</span>. First of all, laptop mode tools installs the script in <span style="font-family: monospace;">/usr/sbin/laptop_mode</span>. Second, the configuration has been moved to a separate file, <span style="font-family: monospace;">/etc/laptop-mode/laptop-mode.conf</span>. The laptop mode tools package contains a full description of all the available configuration settings in the manual page <span  style="font-family: monospace;">laptop-mode.conf(8)</span>.</li>

</ol>

If you're interested, the article can be read online <a href="http://www.linuxjournal.com/article/7539">here</a>.