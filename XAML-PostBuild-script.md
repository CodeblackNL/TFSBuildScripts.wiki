This is a [script](https://github.com/CodeblackNL/TFSBuildScripts/blob/master/src/PostBuild.ps1) that is to be used as the post-build script in a build-workflow. It uses the [[Remove-BOM|XAML Remove-BOM]] and [[Invoke-SonarRunner|XAML Invoke-SonarRunner]] functions to remove the Byte Order Marks from the source-files and then run a sonar-analysis.

Select this script as the 'Post-build script path' process parameter. It is in the 'Advanced' sub-section of the 'Build' section, which is collapsed by default. The actual path depends on how you [[installed|XAML Installation]] the scripts into your version-control.

The parameters for the script are provided as the 'Post-build script arguments' process parameter. See the description of the [[Invoke-SonarRunner|XAML Invoke-SonarRunner]] function to see what parameters are available. The SourcesDirectory for both functions is provided by this script and taken from the build-environment; it cannot be provided to this script. The other parameters are passed to the [[Invoke-SonarRunner|XAML Invoke-SonarRunner]] function.

The image below shows an example of explicitly provided parameters. (This is a build-definition for a Git-repository.)

![PostBuild-script in build-definition](https://github.com/CodeblackNL/TFSBuildScripts/wiki/images/ProcessBuildAdvancedPost.png)

## Parameters

### SonarRunnerBinDirectory
Specifies the directory containing the SonarRunner binaries. Default is 'C:\sonar\bin'.

### SonarPropertiesFileName
Specifies the name of the sonar-properties file. Default is 'sonar-project.properties'. This file-name should be relative to the sources-directory on the build-agent, as specified by the $(SourceDir) in the workspace of the build-definition.

### Disabled
Specifies that no changes should be made.

### Verbose
Specifies that more detailed logging should be provided.
