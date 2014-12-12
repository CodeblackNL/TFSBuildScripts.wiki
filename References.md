If you want to know more about running PowerShell-scripts as part of TFS build, you may find the following projects, articles and blog-posts interesting.

##### MSDN
###### [Run a script in your build process](http://msdn.microsoft.com/en-us/library/dn376353.aspx)
This is an MSDN-page describing the scripts in a build, with references to examples from the [Community TFS Build Extensions](https://tfsbuildextensions.codeplex.com/).

###### [Team Foundation Build environment variables](http://msdn.microsoft.com/en-us/library/hh850448.aspx)
This is an MSDN-page describing the environment-variables that are available in the scripts. The collection-uri (TF_BUILD_COLLECTIONURI) was introduced in TFS 2013 Update 2.

##### Open Source Projects
###### [TfsVersioning (Codeplex)](http://tfsversioning.codeplex.com/)
This project provides assembly-versioning using workflow-activities. The latest release supports TFS 2012. There has been no updates since July 2013.

###### [Tfs NuGetter (Codeplex)](http://nugetter.codeplex.com/)
This project provides packaging & pushing of NuGet-packages using workflow-activities. The latest release supports TFS 2012. There has been no updates since July 2013.

###### [Community TFS  Build Extensions (Codeplex)](https://tfsbuildextensions.codeplex.com/)
This project provides workflow-activities, scripts and tools for TFS build.
In the Scripts folder in Source Control, you'll find some examples of build scripts, like [ApplyVersionToAssemblies](https://tfsbuildextensions.codeplex.com/SourceControl/latest#Scripts/ApplyVersionToAssemblies.ps1).

###### [Community TFS  Build Extensions (GitHub)](https://github.com/tfsbuildextensions)
New home of the project. In the [Scripts](https://github.com/tfsbuildextensions/CustomActivities/tree/master/Source/Scripts) folder in Source Control, you'll find some examples of build scripts

##### Blog-posts
###### [Visual Studio ALM: Get started with some basic TFBuild scripts](http://blogs.msdn.com/b/visualstudioalm/archive/2013/07/24/basic-tfbuild-scripts.aspx)

###### [Codewrecks: Versioning assembly during TFS 2013 build with Powershell Scripts](http://www.codewrecks.com/blog/index.php/2014/01/11/customize-tfs-2013-build-with-powershell-scripts/)

###### [Codewrecks: Automatically build and publish nuget packages during TFS Build](http://www.codewrecks.com/blog/index.php/2014/02/01/automatically-build-and-publish-nuget-packages-during-tfs-build/)

###### [Codewrecks: Publish NuGet Package to a private NuGet Server with TFS Build and Symbol Server](http://www.codewrecks.com/blog/index.php/2014/02/13/publish-nuget-package-to-a-private-nuget-server-with-tfs-build-and-symbol-server/)


