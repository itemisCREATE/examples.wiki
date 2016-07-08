When you start the example wizard for the first time, it does not yet have any examples available that it could show to you. Thus downloading the online examples repository is required as a special first step.  

1. In order to start the examples wizard, select _File → New → Example…_ in the YAKINDU Statechart Tools main menu. The _New Example_ dialog opens.
1. In the _New Example_ dialog, select _YAKINDU Statechart Examples_, then click on _Next >_. The example wizard opens.
1. The examples wizard outputs a message saying that it could not find any examples and offers to download them.
1. Click on the _Download_ button. The example wizard downloads the online examples repository and creates a clone of it on your local computer. This can take some time. – Downloading can fail for a variety of reasons, not being able to access the Github server being one of them. If this happens, don't panic – and read how to [manually creating a local copy of the examples repository](Manually-Creating-a-Local-Copy-of-the-Examples-Repository).

When the download is completed, you can [browse the example repository](Browsing-the-Example-Repository).

## Changing the Repository Location
You can change the location used by the example wizard to store the online repository's local clone.

### Changing the Repository Location on the First Start
1. When the example wizard shows the _Download_ button on its first start, click on the link _"change the storage location here"_. The example wizard's preferences dialog opens.
1. On the examples preferences page, enter the desired directory into the _Storage Location_ text field. In order to download the online examples repository, the specified directoy must not yet exist.
1. Click on _OK_. The dialog closes.
1. Click on _Download_. The example wizard creates the storage location directory and clones the online examples repository into it.

### Changing the Repository Location at a Later Time
You can change the storage location of your local examples repository clone at any time. In fact, it doesn't even need to be a clone of the official examples repository. Any directory containing subdirectories with YAKINDU Statechart Tools examples suffices. See section ["Creating a YAKINDU Statechart Tools Example"](Creating-a-YAKINDU-Statechart-Tools-Example) to learn how proper examples look like.

To change the storage location, proceed as follows:

1. In the YAKINDU Statechart Tools main menu, select _Windows → Preferences_. The _Preferences_ dialog opens.
1. In the navigation on the left, select _YAKINDU SCT → Example Wizard_. The example preferences page is shown on the right.
1. On the examples preferences page, enter the desired directory into the _Storage Location_ text field. Alternatively, click on _Restore Defaults_ to reset the storage location to a system-dependend, predefined directory. 
1. Click on _OK_. The dialog closes.

The next time you start the example wizard, it will use the specified directory.
* If the directory exists, the example wizard searches it for examples and displays them.
* If the directory does not exist, the example wizard behaves as if being called for the first time. That is, is informs the user that it does not have any examples yet and offers to download them.

