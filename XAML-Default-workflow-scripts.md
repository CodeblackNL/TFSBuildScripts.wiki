The image below shows the process-parameters that are available in the default build-workflow that comes with TFS 2013. This is the TFVC version, but the Git version is very similar. If you want more information on this build-workflow, and how to use it, check [this MSDN article](http://msdn.microsoft.com/en-us/library/dd647547.aspx).

Each of the script-activities, as [[described here|XAML Default-workflow]], has two process parameters: one to specify the path of the script to run, and one to specify the parameters to pass to the script. The parameters for the scripts are marked with the red squares. The names are self-explanatory.

![Default workflow process parameters](https://github.com/CodeblackNL/TFSBuildScripts/wiki/images/ProcessParameters.png)

