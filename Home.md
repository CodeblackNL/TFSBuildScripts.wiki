# TFSBuildScripts
This project provides PowerShell scripts that can be used to extend TFS Build Workflows.

To learn the background of this project, read the [[Introduction]]. To learn how to get started with the scripts, read the [[Installation]] instructions.

## Status
The [[Update-Version]] and [[Invoke-SonarRunner]] functions are done, as well as the [[PreBuild|PreBuild script]] and [[PostBuild|PostBuild script]] build-scripts. Also, the [[NuGet package]] is available.

I also added the [[New-NuGetPackage]] and [[Push-NuGetPackage]] functions and the [[PostTest|PostTest script]] build-script. This is available in the latest version of the [[NuGet package]].

I'm currently working on the Invoke-Release function, which will be part of the PostTest script.

## Roadmap
I already have a lot of the scripts and functions working, but it's all still a bit R&D-ish. I will bring in each function and script, one at a time, with documentation and unit tests.

Check the [[changelog|Changelog]] to see what's already available.

Here's the short version of the backlog:

* ~~Add Update-Version function; to update version-attributes in the code before building~~
* ~~Add PreBuild script; to be executed during the pre-build phase of the build-process (calls Update-Version)~~
* ~~Add documentation for installation~~
* ~~Add NuGet package~~
* ~~Add Invoke-SonarRunner; to run sonar-analysis (see [SonarQube](http://www.sonarqube.org/))~~
* ~~Add PostBuild script; to be executed during the post-build phase of the build-process (calls Invoke-SonarRunner)~~
* ~~Add New-NuGetPackages; to create NuGet (or Chocolatey) packages~~
* ~~Add Push-NuGetPackages; to publish NuGet (or Chocolatey) packages~~
* Add Invoke-Release; to trigger a release in Release Management
* Add custom build-workflows (based on TFS 2013 default workflows and for both TFVC and Git) with an option to specify a PowerShell script to be run when the build-agent is done
* Add PostExecution script; to be executed when the build-agent is done (calls New-NuGetPackages & Push-NuGetPackages), which is needed when creating [symbol packages](http://docs.nuget.org/docs/creating-packages/creating-and-publishing-a-symbol-package)

If there's anything else you'd like or need, let me know by creating an issue. 