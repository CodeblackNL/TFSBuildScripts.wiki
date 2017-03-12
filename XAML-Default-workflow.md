The image below shows the default build-workflow that comes with TFS 2013. This is the TFVC version, but the Git version is very similar. If you want more information on this build-workflow, and how to use it, check [this MSDN article](http://msdn.microsoft.com/en-us/library/dd647547.aspx).

For this project, the important activities are the ones inside the red squares. In short, you can specify a script to run [[before|XAML PreBuild script]] and [[after|XAML PostBuild script]] the MSBuild-activity, as well as before and after the Test-activity. The scripts can be configured as [[described here|XAML Default workflow scripts]].

![Default build-workflow](https://github.com/CodeblackNL/TFSBuildScripts/wiki/images/Buildworkflow.png)
