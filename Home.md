# Welcome to the Dependencies Analyzer Wiki
## Description of Use:

### Configure Repository of Code
1) To start the code analysis you must have a repository in Git. Open the tool and in the menu click on the button "Set Remote Repository"
2) In this action will open a modal window where you request to enter url of the repository, the user and password to access.
3) Configure the data in the requested fields and click "Save Configuration", done this you can set a local working directory, the working directory is where the branches are saved locally, click the "Set Work Directory".
4) This action triggers a dialog box where you can select a folder or create it to be our working directory, done this and if the credentials are well configured, the remote branches are filled in automatically where you can select one to begin the analysis.
5) Once you have selected the branch to be analyzed, you must press the "Checkout Branch" button to download the changes locally and if this action has already been done you can press the "Pull" button to make the changes update.

The left panel displays the settings saved so that each time you start the program, these data are not re-entered unless required.

### Analyze of Modules Affected
Having the correct configuration starts the analysis by clicking on the "Start" button, this action starts an intensive scan of the files that changed with respect to the master and the components that were affected.

At the end of the analysis will be a file tree where you can see which files had a change. Also on the bottom is a status bar that has a summary of the modified file count and the central panel shows affected system modules.

### Visualize Graph of Dependencies

To view the visualization of a call graph and obtain a more complete detail of the affected effects, click on any of the files coming from the tree and wait for the analysis to take a detailed graph.

