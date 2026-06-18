
Foo Scrobbler can be built either from Visual Studio or from the command line with MSBuild.

## Requirements

- Visual Studio with the MSVC C++ toolset and Windows SDK installed.
- Python 3 installed and available as `python`.
- The bundled foobar2000 SDK and WTL headers kept in their repository locations under `sdk/`.
- Your own Last.fm API key and shared secret exported in your build environment before building.

Create your own Last.fm API account from the official Last.fm API page:

https://www.last.fm/api/account/create

Then set the values in the terminal used to start Visual Studio or MSBuild:

```cmd
set LASTFM_API_KEY=your_api_key_here
set LASTFM_API_SECRET=your_shared_secret_here
```

In PowerShell, use:

```powershell
$env:LASTFM_API_KEY="your_api_key_here"
$env:LASTFM_API_SECRET="your_shared_secret_here"
```

For persistent local use, add those values to your Windows user environment variables.

Take care not to leak your Last.fm API key or shared secret accidentally on the internet, for example in public commits, logs, screenshots, or copied build output.

## Build Static Libraries

The Visual Studio solution builds the included foobar2000 SDK, helper, PFC, shared, and PPUI static libraries through project references. No manual copy step is required.

Keep the repository layout intact. The main project expects the SDK and helper projects under `sdk/` and the WTL headers under:

```text
sdk/WTL10_10320_Release/Include
```

## Build With Visual Studio

1. Open `src/foo_scrobbler_win.sln` in Visual Studio.
2. Select the desired configuration and platform, for example `Release|x64`.
3. Build the solution.

Visual Studio runs the project custom build step, which generates the local Last.fm API header from `LASTFM_API_KEY` and `LASTFM_API_SECRET`.

## Build From Command Line

Open a Developer Command Prompt or Developer PowerShell, then from the repository root run:

```cmd
msbuild src\foo_scrobbler_win.sln /m /p:Configuration=Release /p:Platform=x64
```

Other supported solution platforms include:

```cmd
msbuild src\foo_scrobbler_win.sln /m /p:Configuration=Release /p:Platform=x86
msbuild src\foo_scrobbler_win.sln /m /p:Configuration=Release /p:Platform=ARM64EC
```

The resulting component DLL is written under the selected platform and configuration output folder, for example:

```text
src/x64/Release/foo_scrobbler_win.dll
src/ARM64EC/Release/foo_scrobbler_win.dll
src/Release/foo_scrobbler_win.dll
```
