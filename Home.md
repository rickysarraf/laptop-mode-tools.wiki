# Welcome to the Laptop Mode Tools wiki


Laptop Mode Tools is a laptop power saving package for Linux systems. It allows you to extend the battery life of your laptop, in several ways. It is the primary way to enable the Laptop Mode feature of the Linux kernel, which lets your hard drive spin down. In addition, it allows you to tweak a number of other power-related settings using a simple configuration file.

Installation
Install a package from the [packages page](https://github.com/rickysarraf/laptop-mode-tools/wiki/Packages). If you are going to use this on a non-laptop machine, be sure to read the [FAQ](https://github.com/rickysarraf/laptop-mode-tools/wiki/FAQ) first.

**Internationalization**<br>
The language internationalization of laptop mode tools refers to the implementation of Qt language internationalization. If developers want to add a local language, they can refer to the following steps.

1. Environment configuration<br>
You need to install the two packages `qttools5-dev-tools` and `pyqt5-dev-tools`.

2. Generate the corresponding language file<br>
- Enter the `laptop-mode-tools/gui` directory and generate the `ts` file(named in the language of the system, such as zh_CN.ts) of the corresponding language, for example:<br>
    `pylupdate5 ./lmt.py -ts ../usr/share/laptop-mode-tools/locale/zh_CN.ts`

- Enter the `laptop-mode-tools/usr/share/laptop-mode-tools/locale` directory and generate the `qm` file(named in the language of the system, such as zh_CN.qm) of the corresponding language, for example:<br>
    `lrelease ./zh_CN.ts`

**Support**<br>
If you experience any problems, be sure to check the FAQ first. Otherwise, Open a [ticket](https://github.com/rickysarraf/laptop-mode-tools/issues), or ask a question on the [mailing list](https://groups.google.com/d/forum/laptop-mode-tools). If neither work, you can send an e-mail to Ritesh Raj Sarraf


