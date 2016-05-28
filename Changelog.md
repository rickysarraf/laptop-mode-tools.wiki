**This page is maintained for historical purpose.**<br><br>
All new release are documented in the [Documentation/revision-history.txt](https://github.com/rickysarraf/laptop-mode-tools/blob/lmt-upstream/Documentation/revision-history.txt) file and on the [Project Release](https://github.com/rickysarraf/laptop-mode-tools/releases) page.

<span style="font-weight: bold;">1.68.1</span> --  Sun Sep 27 14:00:13 IST 2015
<ul style="margin-top: 0px; margin-bottom: 0px;">
<li>Update details about runtime-pm in manpage
<li>Revert "Drop out reload"
<li>Log error more descriptively
<li>Write to common stderr. Do not hardcode a specific one
<li>Call lmt-udev in lmt-poll. Don't call the laptop_mode binary directly.
      Helps in a lot of housekeeping
<li>Direct stderr/stdout to journal
<li>Fix stdout descriptor
<li>Install the new .timer and poll service
<li>Use _sbindir for RPM
</ul>


<span style="font-weight: bold;">1.68</span> --  Thu Aug 27 22:36:43 IST 2015
<ul style="margin-top: 0px; margin-bottom: 0px;">
<li>Fix all instances for BATTERY_LEVEL_POLLING
<li>Group kill the polling daemon so that its child process get the same signal
<li>Release the descriptor explicitly
<li>Add identifier about who's our parent
<li>Narrow down our power_supply subsystem event check condition
<li>Fine tune the .service file
<li>On my ultrabook, AC as reported as ACAD
<li>Enhance lmt-udev to better work with systemd
<li>Add a timer based polling for LMT. It is the equivalent of battery-polling-daemon, using systemd
<li>Disable battery level polling by default, because most systems will have systemd running
<li>Add documentation reference in systemd files
<li>Update release-checklist
</ul>

<span style="font-weight: bold;">1.67</span> --  Thu Jul  2 17:05:07 IST 2015
<ul style="margin-top: 0px; margin-bottom: 0px;">
<li>Relax minimum window size to accomodate low res screens
<li>Fix variable name to comply with our "constants" assuptions
<li>Get more aggressive in power saving for Intel HD Audio
<li>Account Device Mapper devices
<li>Add swsusp freeze support
<li>Switch battery-level-polling default to True
<li>Detect ethernet carrier, early and relibaly
<li>changes the boolean setting *_ACTIVATE_SATA_POWER to a customizable
      *_SATA_POLICY, with backward-compatible defaults and documentation
      Thanks Yuir D'Elia
</ul>

<span style="font-weight: bold;">1.66</span> -- Fri Sep 26 13:37:17 IST 2014
<ul style="margin-top: 0px; margin-bottom: 0px;">

<li>Handle device names with whitespaces. Thanks: Zoltan Hidvegi
<li>Detach reliably closing all descriptors. Thanks: Matthew Gabeler-Lee
<li>Add new Radeon power saving module. Thanks: M. Ziebell
<li>Don't run LMT if it is disabled in config file. Thanks: bendlas@Github
<li>GUI Tool refactoring. Thanks to Juan.
</ul>

<span style="font-weight: bold;">1.65</span> -- Wed Jun 18 19:22:35 IST 2014
<ul style="margin-top: 0px; margin-bottom: 0px;">

<li>fix grep error on missing $device/uevent
<li>ethernet: replace sysfs/enabled by 'ip link down'
<li>wireless-iwl-power: sysfs attr enbable -> enabled
<li>wireless-iwl-power: Add iwlwifi support
<li>Use Runtime Power Managemet Framework is more robust now. Deprecates module usb-autosuspend
<li>Fix multiple hibernate issue
<li>When resuming, run LMT in force initialization mode
<li>Add module for Intel PState driver
<li>GUI: Implement suspend/hibernate interface
</ul>

<span style="font-weight: bold;">1.64</span> -- Sun Sep  1 13:15:02 IST 2013
<ul style="margin-top: 0px; margin-bottom: 0px;">

<li>Don't touch USB Controller power settings. The individual devices, when plugged in, while on battery, inherit the power settings from the USB controller
<li>start-stop-programs: add support for systemd. Thanks to Alexander Mezin
<li>Replace hardcoded path to udevadm with "which udevadm". Thanks to Alexander Mezin
<li>Honor .conf files only. Thanks to Sven Köhler
<li>Make '/usr/lib' path configurable. This is especially useful for systems that use /usr/lib64, or /lib64 directly. Thanks to Nicolas Braud-Santoni
<li>Don't call killall with the -g argument. Thanks to Murray Campbell
<li>Fix RPM Spec file build errors
</ul>


<span style="font-weight: bold;">1.63</span> -- Sat Mar 23 15:01:31 IST 2013
<ul style="margin-top: 0px; margin-bottom: 0px;">

<li>Kick the power savings back in, as soon as the stick is unplugged
<li>Release lock descriptors in start-stop-programs module. Thanks Renat Sabitov
<li>Add option to disable alarm level check. This is helpful if you have a broken battery reporting incorrect states. Thanks Mike Roddewig
<li>Check for external helper application's presence. And if not available, handle it. Thanks Alain Kalker
<li>Added PCIe ASPM module. Thanks Martin Wimpress
<li>Do not ship the board-specific/ folder in default installs
</ul>


<span style="font-weight: bold;">1.62</span> -- Tue Oct 30 16:45:46 IST 2012
<ul style="margin-top: 0px; margin-bottom: 0px;">

<li>Add systemd support
<li>Be specific on what file systems we want to handle. Given the wide range of file systems Linux has, we don't want to consider them all as not all of them fall under the power saving scenarios.
<li>Factor out some common code
<li>Do not touch autonegotiation settings. Fiddling with auto-negotiation settings can cause more problems and the standards expect them to be always on
<li>Trim mount point display
<li>Organize state/STATE tracking so that we get actual results.
<li>cleaner output when asking status. Thanks Jasmine Hassan
<li>Append to stdout/stderr to avoid truncating file logs
<li>Fix spec file for RPM syntax
</ul>


<span style="font-weight: bold;">1.61</span> -- Thu May 17 17:44:26 IST 2012
<ul style="margin-top: 0px; margin-bottom: 0px;">

<li>Handle devices with persistent device naming. This fixes the issues where you don't have a disk referenced by a block name, the commit= value was completely skipped
<li>Fix issue where hdparm skips SSDs for power management
<li>Add parallel execution for the modules. In theory this should speeden up the execution. See git commit log comments for details
<li>Add support for non-deafult customized settings
<li>calculate design_capacity_warning on machines/arches where it is not readily available
</ul>


<span style="font-weight: bold;">1.60</span> -- Fri Oct 14 13:08:09 IST 2011
<ul style="margin-top: 0px; margin-bottom: 0px;">

<li>Use proper device reference for iwconfig (Debian BTS: #639388)
<li>Check for block device's existence. Thanks to Simon Que
<li>Add suspend/resume helper tools: pm-helper, pm-suspend, pm-hibernate
<li>What laptop-mode-tools is stopped from init, also kill polling daemon
<li>Reliable and much better locking mechanics
<li>Make polling dameon lock safe
<li>Make lmt-udev distro neutral. Thanks to Simon Que
<li>Change Intel HDA Audio's default power save timeout to 2 seconds
</ul>


<span style="font-weight: bold;">1.59</span> -- Mon Aug  8 00:56:48 IST 2011
<ul style="margin-top: 0px; margin-bottom: 0px;">

<li>really don't call batt-poll-daemon inside from the flock instance
<li>USB auto-suspend whitelist
<li>Add myself as the maintainer
<li>Don't call true which forks a subshell
<li>Use exit instead of return
<li>Check for files instead of kernel version numbers.
</ul>

<span style="font-weight: bold;">1.58</span> -- Sat Jul 23 23:21:22 IST 2011
<ul style="margin-top: 0px; margin-bottom: 0px;">

<li>Initialize the PATH variable within us. This helps when our caller did not have a proper environment
<li>Enable new in-kernel polling mechanism for block devices (Debian BTS: #617705, #574867)
<li>Check for kernel's native suspend functionality
<li>Support execution of complex commands. Thanks to Changaco for the patch
<li>Add new module nmi-watchdog to handle NMI Watchdog related power savings. Thanks to
      Quentin Denis for the report
<li>Fix error messages during early boot if /usr is on a different partition. (Debian BTS: #624678)
<li>Add support for new Linux 3.x kernels. (Debian BTS: #6628764)
<li>Fix locking problems when battery polling daemon is enabled
</ul>

<span style="font-weight: bold;">1.57</span> -- Sun Feb 27 12:50:19 IST 2011
<ul style="margin-top: 0px; margin-bottom: 0px;">

<li>Pass calling application's arguments to the main function. Thanks to Radek for the
      report and the patch
<li>Use governor policy from the config file. Thanks to Michael Orlov for the report
</ul>

<span style="font-weight: bold;">1.56</span> -- Mon Feb 14 23:57:50 IST 2011
<ul style="margin-top: 0px; margin-bottom: 0px;">

<li>Enable ENABLE_AUTO_MODULES by default. When a user installs the package,
      the first immediate expectation is to see some changes
<li>USB suspend interface has changed with kernels 2.6.35 and above.
      (Debian BTS: #589000)
<li>Add support for Linux Runtime Power Management (Debian BTS: #592661)
<li>On many other distributions, wireless-tools packages is still old and does not
      return proper exit status on failures. Thanks to Luca Landolfi for the patch.
<li>Add support to blacklist USB Devices by types. Thanks to Simon Que for the patch
<li>Re-initialize dev_path before the next iteration. Thanks to Faustus for the bug
      report and the patch (LP: #662924)
<li>ENABLE_LAPTOP_MODE_TOOLS was ignore because of wrong check. Thanks to Matus Harvan
      for reporting this. (Debian BTS: #602278)
<li>Add support to invoke laptop-mode-tools with hotplug events. This currently only has
      support for the usb-autosuspend module. Thanks to Simon Que for the patch
<li>Add locking support using flock. (Debian BTS: #566613)
<li>Add 99-laptop-mode.rules to trap multiple kernel events
</ul>

<span style="font-weight: bold;">1.55</span> -- Wed May 26 21:22:33 IST 2010
<ul style="margin-top: 0px; margin-bottom: 0px;">

<li>On Intel HD Audio, revert power saving changes when switching back to AC. Thanks to Christoph Langguth for the report and the patch
<li>Install the pm-utils hook as 01laptop-mode to ensure proper execution in reverse ordering
<li>Add wireless-power module, for generic non-Intel wireless interfaces that support the iwconfig "power" option.
<li>Fixed upgrade path for configurations which didn't have the LM/NOLM options in the Intel SATA Power Management module config.
<li>Add flush-* to ignored programs for lm-profiler, because it is the successor to pdflush.
<li>Fix WoL regression introduced by DISABLE_ETHERNET_ON_BATTERY. Thanks to Matthias Dienstbier for the report and the patch
<li>Update comments in wireless-iwl-power.conf. (Debian BTS: #580730)
<li>Check for old hook in pm-utils and remove it
<li>Update manpage for all missing modules and options.
</ul>

<span style="font-weight: bold;">1.54</span> -- Wed Mar 10 16:09:34 IST 2010
<ul style="margin-top: 0px; margin-bottom: 0px;">

<li>Fix wireless-iwl module. Activation of power saving using iwconfig was never done. Thanks to Sergio Cambra for the report
<li>Handle new generic interface for ignore_nice_load. The new sysfs interface is no more core specific. Thanks to Roman v. Gemmeren for reporting it
<li>Add a new "exec-commands" module. With this module, users can add custom commands specific to their requirements.
<li>Document cpufreq frequency behavior about older P4 processors and set the default to 0
<li>ThinkPads running with thinkpad_acpi driver have a simpler interface for bluetooth and video. Currently utilizing the bluetooth interface
<li>Don't log VERBOSE messages to syslog unless VERBOSE_OUTPUT=1
</ul>

<span style="font-weight: bold;">1.53</span> -- Sat Jan  2 23:42:50 IST 2010
<ul style="margin-top: 0px; margin-bottom: 0px;">
<li>Add global enable/disable switch for laptop-mode-tools
<li>Add scheduler power saving module for SMT processors. Thanks to John Reilly.
<li>Add a new "Auto Modules" mode which enables all modules whitelisted as auto with a single configuration setting, ENABLE_AUTO_MODULES.
<li>Add LM/NOLM option for Intel SATA Power Management
<li>Do a check before trying to write to the SuperHE Control File
</ul>

<span style="font-weight: bold;">1.52</span> -- Thu Oct  8 14:12:23 IST 2009
<ul style="margin-top: 0px; margin-bottom: 0px;">
<li>Initialize DEBUG to 0 by default. THanks to Matthijs Kooijman for pointing it out.
<li>Add an option to completely disable ethernet devices when on battery.
<li>Introduce hooks to enable debug mode for individual modules
<li>Use iwconfig to determine device type for iwlwifi devices also
<li>Collect the correct exit code for iwconfig execution.
<li>Use iwconfig in wireless-iwl-power. Thanks to Darren Hoo for spotting it
<li>Handle spaces in mount point names. Thanks to Louis Simard for the patch
<li>Clarify about Global Debug mode and Module Specific Debug mode.
<li>Fix incorrect variable reference in video-out module. Thanks to Hans Werner for noticing that.
</ul>

<span style="font-weight: bold;">1.51</span> -- Tue Sep  1 20:48:29 IST 2009

<ul style="margin-top: 0px; margin-bottom: 0px;">
<li>Add option to blacklist usb devices by their device id. Thanks to ich@phuk.ath.cx for the patch
<li>Trigger timer change for power mgmt by doing a device open/close. The open/close operation can fail if the audio device is busy. Since this failure is non-fatal (worst case is that the timer changes don't get activated), we don't bother if it was successful or not.
<li>Add support for EeePC FSB Control. Thanks to James Rayner
<li>Update iwlwifi power modes. Thanks to Clemens Buchacher See Debian BTS: #540639
<li>Use the standard pm-hibernate script from pm-utils for hibernation. See Debian BTS: #541447
<li>Check if wireless device is disabled before attempting to power configure it. Thanks to Clemens Buchacher. See Debian BTS: #541997
<li>On speed change, an ethernet device can lose connectivity. Document that in the config file

</ul>

<span style="font-weight: bold;">1.50</span> -- 24 July 2009

<ul style="margin-top: 0px; margin-bottom: 0px;">
<li>Ship pm-utils hooks in /usr/lib/ and not in /etc/pm/ Distributions will always want to have customized settings in /etc and default upstream settings in /usr/lib. See LP: #384875
<li>Fix incorrect explanation of Intel HDA Power Savings. See Debian BTS: #532733
<li>Don't clutter screen with print messages.
<li>Add patch from Mulyadi Santosa that adds ability to lm-profiler to show read/write frequency of each collected program. Thank you.
<li>Enhance usb-autosuspend module to be executed under conditions. Also explain the weirdness of broken usb drivers. Fixes Debian Bug #535051
<li>Do the test comparision of integeres using string operators. Fixes Debian Bug #535650
<li>Run pidof with the -x Script Mode switch. Thanks Matthijs Kooijman
<li>Disconnect descriptors when backgrounding a script. Thanks Matthijs Kooijman
<li>Add option to run in shell debug mode
<li>Add a spec file to generate an RPM package

</ul>

<span style="font-weight: bold;">1.49</span> -- 03 June 2009

<ul style="margin-top: 0px; margin-bottom: 0px;">
<li>Update runlevel priority to 99. This is require to ensure that we start after hald. See LP #369807
<li>Reload acpid on restart. Thanks Wido.
<li>Handle all power management daemons (apmd,pbbuttonsd,pmud)
<li>Allow custom timeout values to be set for Intel HDA Cards
<li>Handle Intel HDA powersaving in multiple modes
<li>Add syslog logging functionality. Fixes LP #370005
<li>Fix shell syntax error in laptop_mode. Fixes Debian Bug #528835
<li>Add check with iwconfig when determining a ipw* based wireless device. Fixes: LP #369113
<li>Explicitly commit messages to stdout/stderr. This way, user can filter irrelevant messages.
</ul>

<span style="font-weight: bold;">1.48</span> -- 06 April 2009

<ul style="margin-top: 0px; margin-bottom: 0px;">
<li>Fix udevinfo calls. See Debian BTS #522043</li>
<li>Laptops usually have only a single ethernet device, usually being the first one, referred as eth0.</li>
<li>Don't hard code ethernet configuration to 100MBit speed.</li>
<li>Restore ethernet speed to MAX_SPEED when back ON_AC. See Debian BTS #519426</li>
<li>Don't throttle ethernet when on AC power</li>
<li>Restore auto-negotiation and speed, one at a time</li>
<li>Create the pm/sleep.d directory when DESTDIR is given</li>
<li>udevadm info (or udevinfo) output has changed in version 140</li>
<li>Handle friendly names for ethernet speed</li>
<li>Handle udev versions in different formats</li>
<li>Reliably get ethernet speed</li>
<li>Restore ethernet speed throttling in both situations</li>
<li>Bump the version to 1.48 in laptop_mode</li>
<li>Proper check for Hal Polling. Thanks Vincent Panel</li>

</ul>

<span style="font-weight: bold;">1.47</span> -- 26 January 2009

<ul style="margin-top: 0px; margin-bottom: 0px;">
<li>Fix typo in usb-autosuspend module, see Debian BTS #513078.</li>
<li>Support ext4 file system. The mount options on these file systems are now adapted for laptop mode as well.</li>
</ul>

<span style="font-weight: bold;">1.46</span> -- 25 January 2009

<ul style="margin-top: 0px; margin-bottom: 0px;">
<li>iwl4965 driver has been replaced by iwlagn in Linux 2.6.27. Add support for this. See Debian BTS #502022.</li>
<li>Prefer PMU over APM power information when available. (APM emulation adds a delay, which causes incorrect actions.)</li>
<li>Add intel-hda-powersave module, to support Intel HDA audio chipset power saving mode.</li>
<li>Improve comments in hal-polling.conf, and change default for AC so that hal polling stays enabled on AC. See Debian BTS #495364.</li>
<li>Add module usb-autosuspend, based on a patch contributed by Ritesh Raj Sarraf. See Debian BTS #506839.</li>
<li>Improved error reporting in lcd-brightness module. See Debian BTS #507640.</li>
<li>Fixed verbose output mode. LM_VERBOSE was inverted, which caused a lot of output to remain hidden. See Debian BTS #510294.</li>
<li>Set sched_mc_power_savings to 2 instead of 1, for more power savings (see http://lwn.net/Articles/312230). Contributed by Ritesh Raj Sarraf.</li>
<li>Include integration with pm-utils so that hardware settings are re-applied on resume from suspend/hibernate. See Debian BTS #481766.</li>
<li>Use a different method to determine X displays and authorizations in the dpms-standby module. The old method depended on w -hs output, which was very unreliable.</li>
<li>Add battery-level-polling module, which allows systems with unreliable ACPI battery events to use battery level dependent features such as auto-hibernate and the disabling of data loss sensitive features when the battery runs low.</li>
<li>Relax permissions on most files installed by install.sh. We now give read/execute permissions to other users as well for the config files and executables, since there's no sensitive info in the files.</li>
</ul>

<span style="font-weight: bold;">1.45</span> -- 15 July 2008

<ul style="margin-top: 0px; margin-bottom: 0px;">
<li>Cleanup of install.sh, contributed by Alon Bar-Lev.</li>
</ul>

<span style="font-weight: bold;">1.44</span> -- 15 July 2008

<ul style="margin-top: 0px; margin-bottom: 0px;">
<li>Use POSIX compliant call to "head" in lm-profiler.</li>
<li>Support for DESTDIR and other configuration options in install.sh, so that package managers can use this installer.</li>
<li>Strip non-numeric suffixes from kernel minor version number. (See Debian BTS #488950.)</li>
<li>Remove spurious error message on machines that don't have /sys/class/power_supply. See Debian BTS #490167.</li>
<li>Fix incorrect path to laptop-mode.conf in the laptop-mode.conf(8) manual page. See Debian BTS #488261.</li>
<li>Add sched-mc-power-savings module, to control the Linux kernel process scheduler's multi-core power saving mode. Contributed by Ritesh Raj Sarraf, see Debian BTS #490587.</li>
<li>Add video-out module to selectively disable video outputs depending on the power mode.</li>
<li>Fix dpms-standby module so that it actually detects the displays.</li>
</ul>

<span style="font-weight: bold;">1.43</span> -- 22 June 2008

<ul style="margin-top: 0px; margin-bottom: 0px;">
<li>Don't use temp file in init script, that doesn't work if /tmp is mounted readonly. (See Debian BTS #480946.)</li>
<li>Fix IPW2100 power management so that power management mode stays enabled even on AC. If we don't do this, we can't control the transmit power at all because we let the chipset handle it. (See Debian BTS #481180.)
Replace *_ENABLE_HAL_POLLING settings by *_DISABLE_HAL_POLLING. More intuitive that way. The old settings were also interpreted in reverse. The backward compatibility layer *fixes that* because it was a bug, so behaviour will change for 1.42 installations as well. (See Debian BTS #482307.)</li>
<li>Get rid of bashism in laptop-mode module.</li>
<li>Write all output to $OUTPUT in ac97-powersave module.</li>
<li>Remove spurious output in main laptop_mode script.</li>
<li>Remove spurious output in bluetooth module.</li>
<li>Minor optimization of inner loop in main laptop_mode script.</li>
<li>Add intel-sata-powermgmt module for enabling Aggressive Link Power Management on Intel AHCI compliant SATA controllers.</li>
<li>Add ethernet module to optimize ethernet power usage.</li>
<li>Performance optimizatons throughout: remove subshells, avoid output instead of throwing it away. (Thanks to Omair Eshkenazi for suggestions.)</li>
<li>Coding style improvements throughout. (Thanks to Omair Eshkenazi for patches.)</li>
<li>Remove bashism in lm-profiler (See Debian BTS #480606.)</li>
</ul>


<span style="font-weight: bold;">1.42</span> -- 12 May 2008

<ul style="margin-top: 0px; margin-bottom: 0px;">
<li>Remove "echo -e" bashism in lm-profiler.</li>
<li>Allow different names for AC adapter in /sys/class/power_supply.</li>
<li>Decrease startup priority, because we definitely need to start after HAL now.</li>
<li>Add "hal-polling" module to control HAL polling of CD/DVD drives. (Taken from powertop tips.)</li>
<li>Add "bluetooth" module to disable bluetooth in battery mode.  (Taken from powertop tips.)</li>
</ul>

<span style="font-weight: bold;">1.41</span> -- 22 April 2008

<ul style="margin-top: 0px; margin-bottom: 0px;">
<li>Rename core module to laptop-mode. Files with the name "core" were cleaned up a bit too diligently by package manager helper scripts such as dh_clean.</li>
<li>Add missing assignment to ACTIVATE_WITH_POSSIBLE_DATA_LOSS in the path where ENABLE_LAPTOP_MODE_ON_AC was set and the computer was on AC power.</li>
<li>Add support for energy_* in sysfs battery interface. This adds support for batteries which report their energies in mWh instead of mAh (which was already supported through the charge_* interface).</li>
</ul>

<span style="font-weight: bold;">1.40</span> -- 15 April 2008

<ul style="margin-top: 0px; margin-bottom: 0px;">
<li>Add support for getting lid button state from HAL instead of from /proc/acpi.</li>
<li>Sanity check -- battery levels of 0 are interpreted as errors and do not cause auto-hibernation.</li>
<li>Improved checking for presence of ACPI batteries, so that absent batteries do not cause auto-hibernation.</li>
<li>Support /sys/class/power_supply interface to determine battery levels.</li>
<li>Added generic support for configuration file swapping, in the form of the module "configuration-file-control". The old syslog configuration control feature is deprecated, removed from the default config file, and removed from the manual page (except for a section mentioning that it is deprecated). By default the new module has settings to support syslogd, syslog-ng and rsyslogd.</li>
<li>Laptop mode was not run when the enabled/disabled state changed, but none of the other states changed. This was incorrect, because esp. the config files should be restored to their non-laptop-mode-tools variants when laptop mode tools is stopped.</li>
<li>Add the module "wireless-iwl-power" for setting the power levels for Intel 3945 and 4965 wireless adapters when using the iwlwifi drivers.</li>
<li>Moved CONTROL_START_STOP to start-stop-programs.conf, and the code into a separate module.</li>
<li>Moved auto-hibernation settings to auto-hibernate.conf.</li>
<li>Moved terminal blanking settings into terminal-blanking.conf, and the code into a separate module.</li>
<li>Moved CPU frequency settings to cpufreq.conf, and the code into a separate module.</li>
<li>Moved LCD brightness settings to lcd-brightness.conf, and the code into a separate module.</li>
<li>Moved DPMS standby settings to dpms-standby.conf, and the code into a separate module.</li>
<li>Moved hdparm functionality to hdparm module (config remains in main config file).</li>
<li>Moved core laptop_mode functionality to core module (config remains in main config file).</li>
<li>laptop-mode.conf(8) manual page split up by module; updated to include all modules (because some modules were not documented yet).</li>
<li>All manual pages updated to correct standards: file names in italics, config values in bold.</li>
<li>Converted all scripts to use /bin/sh instead of /bin/bash. This should yield performance improvements on systems that use a non-bash shell. Tested using dash on Ubuntu.</li>
<li>Added support for starting/stopping services by service name to the start-stop-programs module. That's a lot more user friendly than having to create symlinks in directories.</li>
<li>Added the USE_RELATIME option, which causes laptop mode tools to remount file systems using "relatime" instead of "noatime".</li>
<li>Changed default maximum CPU frequency on battery to "fastest", to satisfy the "race to idle" principle.</li>
</ul>

<span style="font-weight: bold;">1.36</span> -- 2 March 2008

<ul style="margin-top: 0px; margin-bottom: 0px;">
<li>Support /sys/class/power_supply interface to determine power state.</li>
<li>Fix incorrect workaround description for DPMS settings in the config file. Replaced it by a reference to the manual page.</li>
<li>Change default CPU frequency governor on AC power to "ondemand". It works just as well as "performance" these days, setting the governor to "performance" just wastes a lot of power.</li>
<li>Change some output redirection which was causing drive capability checking to fail in some situations. Kudos go to Christoph Lange for the fix!</li>
</ul>


<span style="font-weight: bold;">1.35</span> -- 18 November 2007

<ul style="margin-top: 0px; margin-bottom: 0px;">
<li>Set HD power management values to 254 instead of 255. Some hard drives go into "no power management" mode only on 254, while 255 yields some kind of default that you don't want.</li>
<li>Listen on ACPI events ac_adapter.* instead of just ac_adapter. This will catch more events, required for some laptops.</li>
<li>Give better error messages when "laptop_mode status" is called by a non-root user.</li>
<li>Install laptop-mode.conf world-readable by default. It contains no sensitive information and it is required by "laptop_mode status" when it is run as a non-root user.</li>
<li>Properly remove temporary file created in init script.</li>
<li>Properly log output in init script.</li>
<li>Fix error in lm-profiler.conf manual page.</li>
<li>Move /var/run/laptop-mode-* to /var/run/laptop-mode-tools/*.</li>
<li>Use blockdev --setfra instead of --setra. This is a new option in util-linux (actually, util-linux-ng) version 2.13, which makes readahead setting work on 2.4 linux kernels. On 2.6 --setfra and --setra are equivalent.</li>
<li>Remove LSB dependency. If it's not present, normal console output will be generated by the init script, and it will use logger to write the output to the system log.</li>
<li>Only include *.conf files in /etc/laptop-mode/conf.d. (In Debian, the .dpkg-dist versions were included as well, which could lead to very strange situations.)</li>
<li>Make IPW3945 and IPW2100 power levels configurable in /etc/laptop-mode/conf.d/wireless-ipw-power.conf.</li>
<li>Disable power management correctly on IPW2100 when switching to AC mode.</li>
<li>Allow iwpriv and iwconfig in /usr/sbin instead of /sbin.</li>
<li>Add a module that enables AC97 power saving.</li>
<li>Move modules to /usr/share from /usr/lib. According to the FHS 2.3 architecture-independent files should go into /usr/share. For backward compatibility /usr/local/lib/... remains supported, but /usr/local/share is added as an option.</li>
</ul>

<span style="font-weight: bold;">1.34</span> -- 28 May 2007

<ul style="margin-top: 0px; margin-bottom: 0px;">

<li>Added support for modules. Modules should be executables, and they should be placed in /usr/lib/laptop-mode-tools/modules, /usr/local/lib/laptop-mode-tools/modules, or /etc/laptop-mode/modules. The modules are called directly from the laptop_mode script, and can use all configuration settings from the laptop-mode.conf, plus the ON_AC and ACTIVATE variables.</li>
<li>Added modularized configuration file. The main configuration file still works, but in addition, configuration files in /etc/laptop-mode/conf.d are processed as well. Modules should use modularized configuration files. Module configuration files are loaded after the main configuration file.</li>
<li>The IGNORE_NICE_LOAD setting would only be set for the ondemand governor, while it is also available for some other CPU frequency governors. (Debian BTS #425387)</li>
<li>Silenced error message from modprobe when the CPU frequency governor was not compiled as a module. (Debian BTS #425957)</li>
<li>Included support for setting IPW3945 and IPW2200 power management levels. This feature is implemented as a module, with configuration file /etc/laptop-mode/conf.d/wireless-ipw-power.conf. (Debian BTS #425551)</li>
</ul>


<span style="font-weight: bold;">1.33</span> -- 19 May 2007

<ul style="margin-top: 0px; margin-bottom: 0px;">

<li>LSB logging functions fixed. Apparently the stuff that was submitted by David was Debian-specific, so it would only work on Debian. I now fixed the "normal" script to use the real LSB functions, while the Debian diff contains the prettier Debian-only versions. Thanks to all who reported this.</li>
<li>PARTITIONS didn't support wildcards. Now it does, thanks to a nice clean patch by Mikko Rapeli. (Debian BTS #394557.)</li>
<li>Laptop mode state is now restored on resume for systems using pbbuttonsd, thanks to a patch from John Wright. (Debian BTS #398179.)</li>
<li>The FAQ has been removed from the package, as is the HTML version of the revision history. For now, only the text version of the revision history remains. The reason for this is that previously, I generated all of these from a common source. Now, however, I can't do that anymore since the HTML must satisfy the syntax accepted by the CMS used for the web site. Perhaps it will be back some day when I generate everything using some XSLT or something.<li>
<li>Fixed a bug in the DPMS standby calculation code that caused incorrect values to be calculated.</li>
<li>Updated laptop mode homepage URL in /usr/sbin/laptop_mode.</li>
<li>Layout tweaks in config file.</li>
<li>Added ability to specify the ignore_nice_load setting for CPU frequency scaling governors. The "IGNORE_NICE_LOAD" setting specifies that background programs that have a low priority ("nice level") should not cause the CPU frequency to be increased. (You generally want this to be enabled in battery mode.) The settings are called BATT_CPU_IGNORE_NICE_LOAD, LM_AC_CPU_IGNORE_NICE_LOAD and NOLM_AC_CPU_IGNORE_NICE_LOAD. (Debian BTS #416445.)</li>
<li>Fix for terminal blanking (thanks in part to Giorgio Lando). This adds a new configuration setting "TERMINALS", which should specify the device file of at least one of the virtual consoles. (The default is /dev/tty1.)</li>
<li>Fix for X blanking. Determining the correct consoles and users has caused a tremendous amount of headaches, I hope this solution will work properly. At least this time I've thoroughly tested it. :-)</li>
<li>Added documentation hints on how to configure apply X blanking settings on new login sessions as well.</li>
<li>Updated lm-profiler to be able to handle timestamps at the beginning of kernel output lines.</li>
<li>Updated lm-profiler so that it reports read and write accesses separately. This was done because read accesses usually have a very different cause (e.g., lack of prefetching) than write accesses (e.g., synchronous I/O calls).</li>
<li>Added ability to set LCD brightness. The facility is extremely simple, because brightness support is very different between laptop systems. Basically, you need to set CONTROL_BRIGHTNESS=1 and then you need to specify commands to set the LCD brightness in *_BRIGHTNESS_COMMAND, and where the output of those commands should go in BRIGHTNESS_OUTPUT. Suggestions for commands are given in laptop-mode.conf.</li>
</ul>

<span style="font-weight: bold;">1.32</span> -- 6 October 2006


<ul style="margin-top: 0px; margin-bottom: 0px;">
<li>CPU frequency settings now affect all CPUs instead of just CPU #0.</li>
<li>The init script output now uses LSB logging functionality. (Thanks David Härdeman!)</li>
<li>Original mount options for filesystems were not correctly restored, causing mounts to look like atime when they were actually originally noatime. (Thanks Karl Tomlinson, Remy Blank!)</li>
<li>Calls to "blockdev" now use the full path, in case /sbin is not in the path.</li>
<li>If multiple binaries for "xset" are found, use the first one instead of applying the settings using each binary found. (Thanks Cyrill Helg!)</li>
<li>Correctly figure out screen to apply DPMI settings to. (Thanks Cyrill Helg!)</li>
<li>Increased default HD idle timeout to 20 seconds (from 5 seconds). (I'd appreciate some feedback on good values for this setting!)</li>
<li>Changed restart, reload and force-reload behaviour to forcibly disable and stop laptop mode, remove all stored state files in /var/run, and then enable and start laptop mode again. This is supposed to make things work better when rebooting on Slackware, where users have been instructed to put "/etc/rc.d/init.d/laptop-mode restart" in rc.local.</li>

<li>The FAQ now includes a "date last updated" line.</li>
<li>Fixed terminal powerdown/blanking default values. (Thanks Jose!)</li>
<li>Modprobe CPU frequency governor modules before attempting to set the governor.</li>
<li>Don't redirect blockdev error output to /dev/null.</li>
</ul>


<span style="font-weight: bold;">1.31</span> -- 17 April 2006

<ul style="margin-top: 0px; margin-bottom: 0px;">

<li>Removed incorrect assumption that gawk's asort() cou