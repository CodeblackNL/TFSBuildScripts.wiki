## Invoke-SonarRunner

Runs a sonar analysis (see [SonarQube](http://www.sonarqube.org/)).

It runs the 'sonar-runner.bat' batch-file in the directory specified by the SonarRunnerBinDirectory-parameter, which is available when the sonar-runner is installed. By default, it uses the 'sonar-project.properties' file in the directory specified by the SourcesDirectory-parameter.

For more information on SonarQube, see [the SonarQube website](http://www.sonarqube.org). There are a lot of plugins for different languages, like [C#](http://docs.codehaus.org/display/SONAR/C%23+Plugin), [VB.NET](http://docs.codehaus.org/display/SONAR/Visual+Basic%20.NET+(commercial)) or [JavaScript](http://docs.codehaus.org/display/SONAR/JavaScript+Plugin).

It takes a little work to setup a SonarQube server and to setup the SonarQube-runner, and the necessary language-plugins, on a build-server. I don't really have an installation instruction, since our Sonar-environment was already up and running. But I found a [blog-post](http://www.wrightfully.com/setting-up-sonar-analysis-for-c-projects/) that describes the setup-process, which looks pretty detailed; although not completely up-to-date (last update is for v4.0 on 18-12-2013). I haven't used that description myself, so no guarantees.
 
## Parameters

### SourcesDirectory
Specifies the root-directory containing the source-files.

### SonarRunnerBinDirectory
Specifies the directory containing the SonarRunner binaries. Default is 'C:\sonar\bin'.

### SonarPropertiesFileName
Specifies the name of the sonar-properties file. Default is 'sonar-project.properties'. This file-name should be relative to the sources-directory on the build-agent, as specified by the $(SourceDir) in the workspace of the build-definition.

### WhatIf
Specifies that no changes should be made.