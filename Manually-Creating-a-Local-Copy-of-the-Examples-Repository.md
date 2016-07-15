## Network Problems Inhibiting Access to the Examples Repository
The example wizard tries to download a copy of the YAKINDU Statechart Tools examples repository and install it on your local machine. However, if your Internet access is restricted or you don't have Internet access at all, this will fail.

## Creating a Local Copy
To circumvent this problem, you can

1. download the examples repository elsewhere, i.&nbsp;e. on a computer with Internet access,
1. copy it to the computer you want to run YAKINDU Statechart Tools, and
1. have the examples wizard work with that local copy.

Subsequently we will explain the necessary steps in detail.

### Downloading the Repository as a ZIP Archive
1. On a computer with Internet access, go to the [examples repository's release branch](https://github.com/Yakindu/examples/tree/release).
1. Click on the green _Clone or download_ button. A submenu opens.
1. In the submenu, click on _Download ZIP_.
1. The download starts and transfers the ZIP archive file _examples-release.zip_ to your computer.
1. Copy the _examples-release.zip_ file to the computer without Internet access and continue with the following steps on that machine.
1. Unpack the archive file with a ZIP tool, like for instance [7-Zip](http://www.7-zip.org/). A directory named _examples-release_ is created, containing the YAKINDU Statechart Tools examples repository.
1. In YAKINDU SCT, select _Window → Preferences_.
1. Inside there, navigate to _YAKINDU SCT → Example Wizard_.
1. Click on _Browse..._, and select the folder you just extracted from the zip-file.
1. Select _OK_.
1. On the next try, the example wizard will now show a catalogue of YAKINDU SCT examples.

### Cloning the Git Repository
Cloning the examples repository containing the YAKINDU Statechart Tools examples is more complex than just downloading a ZIP archive. However, you will get certain advantages in return, like the ability to detect and receive updates, the option to create your own examples and submit them as a pull request, or the complete history of the examples repository – which could also be considered a drawback, taking its size into account.

1. Clone [https://github.com/Yakindu/examples.git] to your local computer. If you are using a command-line tool, the proper command is ``git clone 'https://github.com/Yakindu/examples.git'``. It will create the directory _examples_ on your disk.
1. Step into that directory: ``cd examples``.
1. Checkout the _release_ branch: ``git checkout release``. Now the _examples_ directory reflects the current release state.
1. In the YAKINDU Statechart Tools main menu, select _File → New → Example…_. The _New Example_ dialog opens.
1. In the _New Example_ dialog, select _YAKINDU Statechart Examples_ and click on _Next >_. The example wizard opens.
1. When the example wizard is opened for the first time, there are no examples on the local disk yet.
1. In YAKINDU SCT, select _Window → Preferences_.
1. Inside there, navigate to _YAKINDU SCT → Example Wizard_.
1. Click on _Browse..._, and select the folder you just cloned.
1. Select _OK_.
1. On the next try, the example wizard will now show a catalogue of YAKINDU SCT examples.
1. Use the button 