# Celwick · 3D animation for Windows

Make a short 3D cartoon, edit individual shots and bring the same cast back for another episode. Write a script offline or use your own AI connection. The Windows preview is free to test.

**[Play Tea Time in your browser](https://hi12323233.github.io/Celwick-Downloads/)** · Change Bea’s cardigan, give her a punchline and share a replay. No sign-up or installation.

**[Download Celwick for Windows x64 · 157 MB](https://github.com/hi12323233/Celwick-Downloads/releases/download/v1.0.0-preview.4/Celwick-1.0.0-preview.4-win-x64.zip)** · [SHA-256](https://github.com/hi12323233/Celwick-Downloads/releases/download/v1.0.0-preview.4/SHA256SUMS.txt) · [Release notes](https://github.com/hi12323233/Celwick-Downloads/releases/tag/v1.0.0-preview.4)

[Share test feedback](https://github.com/hi12323233/Celwick-Downloads/issues/new?template=01-playtest.yml) · [Report a bug](https://github.com/hi12323233/Celwick-Downloads/issues/new?template=02-bug.yml) · [Report a security issue privately](https://github.com/hi12323233/Celwick-Downloads/security/advisories/new)

[![Try the cartoon and give Bea the last line](docs/preview.jpg)](https://hi12323233.github.io/Celwick-Downloads/)

## First launch

1. Use Windows 11 x64 with a Windows desktop speech voice and WebGL 2. Download the **Windows ZIP** above. GitHub’s automatic source archives contain the public guide and demo site. The two silent MP4s are demo clips.
2. This testing build is **unsigned**. Compare the ZIP with the checksum file using `Get-FileHash .\Celwick-1.0.0-preview.4-win-x64.zip -Algorithm SHA256` in PowerShell. Keep Windows protections enabled. If your device blocks the program, stop and report the problem.
3. Extract the whole ZIP to a new folder and open **Celwick.exe**. Start with built-in projects and keep important originals backed up.
4. For MP4 export, select **Enable video export**. Choose the optional GitHub download or **Choose ZIP** with the [unchanged FFmpeg 9.1 Essentials ZIP from Gyan](https://github.com/GyanD/codexffmpeg/releases/download/9.1/ffmpeg-9.1-essentials_build.zip). The editor checks the file before installing it in your profile. To return to setup, press Ctrl+K and search for “Enable video export”.

## Try your first episode without an AI account

![Series Studio with a two-line script for the returning cast](series-studio.png)

1. Open **Series Studio**, select **Clock shop**, name your series and choose **Start series**.
2. In **Next episode**, select **Script · offline**. Name it *Tea Time* and try these lines.

> Pip: Is my tea ticking?<br>
> Bea: It needs five more minutes!

3. Change Bea’s reply. With video export enabled, check **Render MP4 automatically** and click **Generate & render episode 02**. You can also preview the edit without exporting.
4. [Tell us where you got stuck](https://github.com/hi12323233/Celwick-Downloads/issues/new?template=01-playtest.yml). Even a failed launch is useful feedback. GitHub requires sign-in to post. Reports are public, so leave out personal details, files, tokens and logs.

## Preview limits

Prompt generation needs your own AI connection and may use plan allowance or incur charges. The offline script test requires no paid provider. This build supports GLB export and excludes the Blender add-on, Blender runtime and optional vision tools. Automatic interpretation of footage is approximate. Projects are limited to three minutes and 60 shots.

This repository hosts builds and feedback. Development happens separately. Read [security and privacy notes](SECURITY.md) before testing.

## Share the cartoon challenge

> Pip’s teacup is ticking. What should Bea say next? Write the punchline, play your 10-second cartoon and save it as a comic.
> https://hi12323233.github.io/Celwick-Downloads/
>
> #Celwick #3DAnimation #IndieAnimation #CharacterAnimation
