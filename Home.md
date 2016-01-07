**CodeCake** is a wrapper around the **Cake** build automation system (https://github.com/cake-build/cake), written in C#. Instead of using scripts, you write your build chain in real C#, with all the associated benefits of your favorite IDE. It supports both **MSBuild** and **DNX** projects.

# MSBuild projects
- Create a new **Console Application Project** named `CodeCakeBuilder`
- Add a reference to `Code.Cake`
- Create a new `Build.cs` file: it will contain all the build tasks.

## Minimal Build.cs file
`Build` class must be defined in the `CodeCake` namespace.

```C#
using Cake.Core;
using Code.Cake;

namespace CodeCake
{
    /// <summary>
    /// Sample build "script".
    /// It can be decorated with AddPath attributes that inject paths into the PATH environment variable. 
    /// </summary>
    [AddPath( "CodeCakeBuilder/Tools" )]
    [AddPath( "packages/**/tools*" )]
    public class Build : CodeCakeHost
    {
        public Build()
        {
            // The Default task for this script can be set here.
            Task( "Default" )
                .IsDependentOn( "First-Task" )
                .IsDependentOn( "Another-Task" );
        }
    }
}

```

## Program.cs
`Program.cs` is the entry point of the program. It will launch the **CodeCake** tasks. Here is a minimal example.

```C#
using Code.Cake;
using System;
using System.Collections.Generic;
using System.IO;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

namespace CodeCake
{
    class Program
    {
        /// <summary>
        /// CodeCakeBuilder entry point. This is a default, simple, implementation that can 
        /// be extended as needed.
        /// </summary>
        /// <param name="args"></param>
        /// <returns>An error code (typically -1), 0 on success.</returns>
        static int Main( string[] args )
        {
            var app = new CodeCakeApplication();
            bool interactive = !args.Contains( '-' + InteractiveAliases.NoInteractionArgument, StringComparer.OrdinalIgnoreCase );
            int result = app.Run( args );
            Console.WriteLine();
            if( interactive )
            {
                Console.WriteLine( "Hit any key to exit. (Use -{0} parameter to exit immediately)", InteractiveAliases.NoInteractionArgument );
                Console.ReadKey();
            }
            return result;
        }
    }
}
```

## Setup the environment for CodeCake
- Create a new `Bootstrap.ps1` in the Solution folder. It will contain the setup script.

### Script example
```PowerShell
# This script builds CodeCakeBuilder with the help of nuget.exe (in Tools/, downloaded if missing)
# and MSBuild.
#
# You may move this bootstrap.ps1 to the solution directory or let it in CodeCakeBuilder folder:
# The $solutionDir and $builderDir are automatically adapted.
#
$solutionDir = $PSScriptRoot
$builderDir = Join-Path $solutionDir "CodeCakeBuilder"
if (!(Test-Path $builderDir -PathType Container)) {
    $builderDir = $PSScriptRoot
    $solutionDir = Join-Path $builderDir ".."
}

# Ensures that CodeCakeBuilder project exists.
$builderProj = Join-Path $builderDir "CodeCakeBuilder.csproj"
if (!(Test-Path $builderProj)) {
    Throw "Could not find CodeCakeBuilder.csproj"
}
# Ensures that packages.config file exists.
$builderPackageConfig = Join-Path $builderDir "packages.config"
if (!(Test-Path $builderPackageConfig)) {
    Throw "Could not find packages.config"
}

# Find MSBuild 4.0.
$dotNetVersion = "4.0"
$regKey = "HKLM:\software\Microsoft\MSBuild\ToolsVersions\$dotNetVersion"
$regProperty = "MSBuildToolsPath"
$msbuildExe = join-path -path (Get-ItemProperty $regKey).$regProperty -childpath "msbuild.exe"
if (!(Test-Path $msbuildExe)) {
    Throw "Could not find msbuild.exe"
}

# Tools directory is for nuget.exe but it may be used to 
# contain other utilities.
$toolsDir = Join-Path $builderDir "Tools"
if (!(Test-Path $toolsDir)) {
    New-Item -ItemType Directory $toolsDir | Out-Null
}

# Try download NuGet.exe if do not exist.
$nugetExe = Join-Path $toolsDir "nuget.exe"
if (!(Test-Path $nugetExe)) {
    Invoke-WebRequest -Uri http://nuget.org/nuget.exe -OutFile $nugetExe
    # Make sure NuGet it worked.
    if (!(Test-Path $nugetExe)) {
        Throw "Could not find NuGet.exe"
    }
}

&$nugetExe restore $builderPackageConfig -SolutionDirectory $solutionDir
&$msbuildExe $builderProj /p:Configuration=Release

```

## Configuration with a CI Server
Regardless of your CI Server provider, you just have to configure it to launch the `Bootstrap.ps1` file, then `CodeCakeBuilder.exe` with the `-nointeraction` argument at build time. You can eventually setup environment variables to be used in **CodeCakeBuilder**, or pass more arguments to the program.

Here is an example with **AppVeyor**:

```YAML
# Basic appveyor configuration: CodeCakeBuilder does the job.
version: build{build}
branches:
  only:
  - master
  - develop
environment:
  NUGET_API_KEY:
    secure: MyKeyHere
  SECURE_FILE_PASSPHRASE:
    secure: AnotherKeyHere
  AUTHENTICODE_PASSPHRASE:
    secure: MyLastKeyHere
install:
- ps: CodeCakeBuilder\Bootstrap.ps1
build_script:
- CodeCakeBuilder\bin\Release\CodeCakeBuilder.exe -nointeraction
test: off

```

## Task Snippets
All the tasks must be defined in the `Build()` method.

### Select the projects to publish with filters
```C#
 var projectsToPublish = Cake.ParseSolution( "MySolution.sln" )
                                        .Projects
                                        .Where( p => p.Name != "CodeCakeBuilder" 
                                                     && p.Name != "MyProject.DoNotPublish"
                                                     && !p.Path.Segments.Contains( "Tests" ) );
```

### Clean the solution
```C#
Task( "Clean" )
    .Does( () =>
    {
        Cake.CleanDirectories( "**/bin/" + configuration, d => !d.Path.Segments.Contains( "CodeCakeBuilder" ) );
        Cake.CleanDirectories( "**/obj/" + configuration, d => !d.Path.Segments.Contains( "CodeCakeBuilder" ) );
        Cake.CleanDirectories( nugetOutputDir ); // If it produces NuGet packages
    } );
```

### Restore the NuGet packages
```C#
Task( "Restore-NuGet-Packages" )
    .Does( () =>
    {
        Cake.NuGetRestore( "MySolution.sln" );
    } );
```

### Build the solution
```C#
Task( "Build" )
    .IsDependentOn( "Clean" )
    .IsDependentOn( "Restore-NuGet-Packages" )
    .Does( () =>
    {
        using( var tempSln = Cake.CreateTemporarySolutionFile( "MySolution.sln" ) )
        {
            tempSln.ExcludeProjectsFromBuild( "CodeCakeBuilder", "AnotherProjectIfNeeded" );
            Cake.MSBuild( tempSln.FullPath, new MSBuildSettings()
                    .SetConfiguration( configuration )
                    .SetVerbosity( Verbosity.Minimal )
                    .SetMaxCpuCount( 1 )
                    .WithProperty( "GenerateDocumentation", "true" ) ); // Generate documentation automatically
        }
    } );
```

### Unit testing with NUnit
```C#
Task( "Unit-Testing" )
    .IsDependentOn( "Build" )
    .Does( () =>
    {
        Cake.NUnit( "Tests/*.Tests/bin/" + configuration + "/*.Tests.dll", new NUnitSettings()
        {
            Framework = "v4.5",
            OutputFile = outputDir.Path + "/TestResult.txt",
            StopOnError = true
        } );
    } );
```

### Sign Assemblies
In this example, `SECURE_FILE_PASSPHRASE` and `AUTHENTICODE_PASSPHRASE` are environment variables. However, this snippet can be adapted to fit your needs.

```C#
Task( "Sign-Assemblies" )
    .IsDependentOn( "Unit-Testing" )
    .Does( () =>
    {
        var assembliesToSign = projectsToPublish
                   .Select( p => p.Path.GetDirectory() + "/bin/" + configuration + "/" + p.Name )
                   .SelectMany( p => new[] { p + ".dll", p + ".exe" } )
                   .Where( p => Cake.FileExists( p ) );

        if( secureFilePassPhrase == null )
            secureFilePassPhrase = Cake.InteractiveEnvironmentVariable( "SECURE_FILE_PASSPHRASE" );
        if( string.IsNullOrEmpty( secureFilePassPhrase ) ) throw new InvalidOperationException( "Could not resolve SECURE_FILE_PASSPHRASE." );

        using( TemporaryFile pfx = Cake.SecureFileUncrypt( "CodeCakeBuilder/My-Authenticode.pfx.enc", secureFilePassPhrase ) )
        {
            var signSettingsForRelease = new SignToolSignSettings()
            {
                TimeStampUri = new Uri( "http://timestamp.verisign.com/scripts/timstamp.dll" ),
                CertPath = pfx.Path,
                Password = Cake.InteractiveEnvironmentVariable( "AUTHENTICODE_PASSPHRASE" )
            };
            Cake.Sign( assembliesToSign, signSettingsForRelease );
        }
    } );
```

### Create NuGet packages
In this example, you must have a `NuSpec` folder with the `.nuspec` files for each project.
You can use interpolated values in your `.nuspec` with the `{{variable}}` syntax.

```C#
var nugetOutputDir = Cake.Directory( "CodeCakeBuilder/Release" );

Task( "Create-NuGet-Packages" )
    .IsDependentOn( "Sign-Assemblies" )
    .IsDependentOn( "Unit-Testing" )
    .Does( () =>
    {
        var settings = new NuGetPackSettings()
        {
            Version = nuGetVersion,
            BasePath = Cake.Environment.WorkingDirectory,
            OutputDirectory = nugetOutputDir
        };
        Cake.CopyFiles( "CodeCakeBuilder/NuSpec/*.nuspec", nugetOutputDir );
        foreach( var nuspec in Cake.GetFiles( nugetOutputDir.Path + "/*.nuspec" ) )
        {
            Cake.TransformTextFile( nuspec, "{{", "}}" ).WithToken( "configuration", configuration ).Save( nuspec );
            Cake.NuGetPack( nuspec, settings );
        }
        Cake.DeleteFiles( nugetOutputDir.Path + "/*.nuspec" );
    } );
```

### Push your packages to NuGet
In this example, `NUGET_API_KEY` is an environment variable. However, you can change it.

```C#
Task( "Push-NuGet-Packages" )
    .IsDependentOn( "Create-NuGet-Packages" )
    .Does( () =>
    {
        if( Cake.IsInteractiveMode() )
        {
            string localFeed = Cake.FindDirectoryAbove( "LocalFeed" );
            if( localFeed != null )
            {
                Cake.Information( "Local feed directory found: {0}", localFeed );
                if( Cake.ReadInteractiveOption( "Press Y to copy nuget packages to LocalFeed.", 'Y', 'N' ) == 'Y' )
                {
                    Cake.CopyFiles( nugetOutputDir.Path + "/*.nupkg", localFeed );
                }
            }
        }

        // Resolves the API key.
        var apiKey = Cake.InteractiveEnvironmentVariable( "NUGET_API_KEY" );
        if( string.IsNullOrEmpty( apiKey ) )
        {
            Cake.Information( "Could not resolve NuGet API key. Push to NuGet is skipped." );
        }
        else
        {
            var settings = new NuGetPushSettings
            {
                Source = "https://www.nuget.org/api/v2/package",
                ApiKey = apiKey
            };

            foreach( var nupkg in Cake.GetFiles( nugetOutputDir.Path + "/*.nupkg" ) )
            {
                Cake.NuGetPush( nupkg, settings );
            }
        }
    } );
```

# DNX projects
- Create a new **DNX Console Application Project** named `CodeCakeBuilder`
- Add a reference to `Code.Cake` and define the `CodeCakeBuilder` command in `project.json`
- Create a new `Build.cs` file: it will contain all the build tasks.

## Configure project.json
Here is an example.

```json
{
  "version": "1.0.0",
  "description": "CodeCakeBuilder Console Application",
  "authors": [ "TheAuthor" ],
  "tags": [ "" ],
  "projectUrl": "",
  "licenseUrl": "",

  "commands": {
    "CodeCakeBuilder": "CodeCakeBuilder"
  },

  "dependencies": {
    "Code.Cake": "0.7.0",
    "Microsoft.Extensions.PlatformAbstractions": "1.0.0-rc1-final"
  },

  "frameworks": {
    "dnx451": {
      "dependencies": {
      }
    }
  }
}

```

## Minimal Build.cs file
`Build` class must be defined in the `CodeCake` namespace.

```C#
using Cake.Core;
using Code.Cake;

namespace CodeCake
{
    /// <summary>
    /// Sample build "script".
    /// It can be decorated with AddPath attributes that inject paths into the PATH environment variable. 
    /// </summary>
    [AddPath( "CodeCakeBuilder/Tools" )]
    public class Build : CodeCakeHost
    {
        public Build()
        {
            Setup( () =>
            {

            } );

            Teardown( () =>
            {

            } );
         
            // The Default task for this script can be set here.
            Task( "Default" )
                .IsDependentOn( "MyFirstTask" );
        }
    }
}

```

## Program.cs
`Program.cs` is the entry point of the program. It will launch the **CodeCake** tasks. Here is a minimal example.

```C#
using Code.Cake;
using CodeCake;
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading.Tasks;
using System.IO;
using Microsoft.Extensions.PlatformAbstractions;

namespace CodeCakeBuilder
{
    public static class Program
    {
        public static int Main( string[] args )
        {
            string solutionDir = Path.GetDirectoryName( PlatformServices.Default.Application.ApplicationBasePath );
            var app = new CodeCakeApplication( solutionDir, typeof(Program).Assembly );
            bool interactive = !args.Contains( '-' + InteractiveAliases.NoInteractionArgument, StringComparer.OrdinalIgnoreCase );
            int result = app.Run( args );
            Console.WriteLine();
            if( interactive )
            {
                Console.WriteLine( "Hit any key to exit. (Use -{0} parameter to exit immediately)", InteractiveAliases.NoInteractionArgument );
                Console.ReadKey();
            }
            return result;
        }
    }
}

```

## Setup the environment for CodeCake
- Create a new `Bootstrap.ps1` in the Solution folder. It will contain the setup script.

### Script example
```PowerShell
# This script builds CodeCakeBuilder with the help of nuget.exe (in Tools/, downloaded if missing)
# and MSBuild.
#
# You may move this bootstrap.ps1 to the solution directory or let it in CodeCakeBuilder folder:
# The $solutionDir and $builderDir are automatically adapted.
#
$solutionDir = $PSScriptRoot
$builderDir = Join-Path $solutionDir "CodeCakeBuilder"
if (!(Test-Path $builderDir -PathType Container)) {
    $builderDir = $PSScriptRoot
    $solutionDir = Join-Path $builderDir ".."
}

# Tools directory is for nuget.exe but it may be used to 
# contain other utilities.
$toolsDir = Join-Path $builderDir "Tools"
if (!(Test-Path $toolsDir)) {
    New-Item -ItemType Directory $toolsDir | Out-Null
}

# Try download NuGet.exe if do not exist.
$nugetExe = Join-Path $toolsDir "nuget.exe"
if (!(Test-Path $nugetExe)) {
    Invoke-WebRequest -Uri http://nuget.org/nuget.exe -OutFile $nugetExe
    # Make sure NuGet it worked.
    if (!(Test-Path $nugetExe)) {
        Throw "Could not find NuGet.exe"
    }
}
# Installing dnvm.
&{$Branch='dev';iex ((new-object net.webclient).DownloadString('https://raw.githubusercontent.com/aspnet/Home/dev/dnvminstall.ps1'))}

```

## Configuration with a CI Server
Regardless of your CI Server provider, you just have to configure it to launch the `Bootstrap.ps1` file, then launch the `CodeCakeBuilder` command with the `-nointeraction` argument at build time. You can eventually setup environment variables to be used in **CodeCakeBuilder**, or pass more arguments to the program.

Here is an example with **AppVeyor**:

```YAML
# Basic appveyor configuration: CodeCakeBuilder does the job.
version: build{build}
branches:
  only:
  - master
  - develop
install:
- ps: CodeCakeBuilder/Bootstrap.ps1
- dnvm use -p -r clr 1.0.0-rc1-final
- dnu restore
build_script:
- dnx -p CodeCakeBuilder CodeCakeBuilder -nointeraction
test: off
```

## Task Snippets
All the tasks must be defined in the `Build()` method. Some tasks are common in **MSBuild** and **DNX projects**. However, some may be different and are listed here.