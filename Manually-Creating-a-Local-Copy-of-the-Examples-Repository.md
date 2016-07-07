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
1. Unpack the archive file with a ZIP tool, like for instance [7-Zip](http://www.7-zip.org/). A directory named _examples-release_ is created. It contains the YAKINDU Statechart Tools examples repository.

## To be Explained
* How to direct the example wizard to the unpacked directory
* Doing the same with a clone of the Git repository