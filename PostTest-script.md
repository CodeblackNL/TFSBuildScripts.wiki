This is a [script](https://github.com/CodeblackNL/TFSBuildScripts/blob/master/src/PostTest.ps1) that is to be used as the post-test script in a build-workflow. It uses the [[Get-Build]], [[New-NuGetPackage]] and [[Push-NuGetPackage]] functions to create & push NuGet-packages if the build succeeded (so far).

Select this script as the 'Post-test script path' process parameter. It is in the 'Advanced' sub-section of the 'Test' section, which is collapsed by default. The actual path depends on how you [[installed|Installation]] the scripts into your version-control.

The parameters for the script are provided as the 'Post-test script arguments' process parameter. See the description of the [[New-NuGetPackage]] and [[Push-NuGetPackage]] functions to see what parameters are available. Especially check the description of the [[New-NuGetPackage]] function to learn how to specify the base-path for the files in the nuspec-file and how to use a pre-package script.
The SourcesDirectory and BinariesDirectory parameters for the [[New-NuGetPackage]] function, and the DropDirectory parameter for both functions are provided by this script and taken from the build-environment; it cannot be provided to this script. The other parameters are passed to the [[New-NuGetPackage]] and [[Push-NuGetPackage]] functions as appropriate.

Packages are only created and pushed when the compilation- and test-status of the build is 'Succeeded'. To actually push any packages, you need to specify the Source- and Push-parameters.

The image below shows an example of explicitly provided parameters. (This is a build-definition for a Git-repository.) Note that the BasePath-parameter specifies a pre-packaging folder, so a pre-package script should be provided for each nuspec-file.

![PostTest-script in build-definition](https://github.com/CodeblackNL/TFSBuildScripts/wiki/images/ProcessTestAdvancedPost.png)

## Parameters

### NuspecFilePath
Specifies the file-path for one or more nuspec-files, relative to the sources-directory.
If not provided, all nuspec-files in the sources-directory will be processed.

### BasePath
Specifies the path to use as the base-path for the files in the nuspec-file(s), relative to the drop- or binaries-directory.
If the drop-directory is present and populated, the base-path is relative to the drop-directory; otherwise it is relative to the binaries-directory.
If not provided, or empty, the base-path is the drop- or binaries-directory itself.

### OutputPath
Specifies the path to use as the output-path for the package(s), relative to the drop-directory.
Default is 'Package'.

### AdditionalPackOptions
Specifies additional command-line options for the pack-command. The '-Verbosity' options is added automatically, with value 'Detailed', if the Verbose parameter is provided to this script.

### Source
Specifies the package-source to push the package(s) to.

### ApiKey
Specifies the API-key to use when pushing the package(s).

### Package
Specifies whether the package(s) should be created. If creating package(s) is disabled, pushing will be skipped.

### Push
Specifies whether the package(s) should be pushed. Creating package(s) must be enabled for the package(s) to be pushed.

### Disabled
Specifies that no changes should be made.

### Verbose
Specifies that more detailed logging should be provided.
