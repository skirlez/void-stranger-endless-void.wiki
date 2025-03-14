This page contains instructions for building Endless Void and on how to merge it with Void Stranger.

All `.sh`/`.bat` scripts mentioned are in the `projectscripts` folder.

All `.csx` scripts mentioned are in the `projectscripts/csx` folder.

Make sure to run the .csx scripts without moving them.
The scripts rely on their relative location to the rest of the project to find other folders for convenience reasons, so moving the files would break the scripts.

The `.sh`/`.bat` scripts may be moved (as long as `.variables.sh`/`.bat` is present with them)

# Setup

Endless Void targets [UndertaleModTool/UndertaleModCli v0.7.0.0](https://github.com/UnderminersTeam/UndertaleModTool/releases/tag/0.7.0.0).

Steps for developers on Windows
- Download and install GameMaker 2023.4.0.84 from GameMaker's legacy [release notes](https://gms.yoyogames.com/ReleaseNotes.html) page
- Clone this repository/find the Code button on the main page, press download ZIP and extract it
- Download UndertaleModTool, open it and select Void Stranger's data.win
- Run the `copier.csx` to copy all the required Void Stranger assets into the GameMaker project

Steps for developers on Linux
- an Ubuntu build of GameMaker 2023.4.0.84 does seem to exist and function! The button for it on the release notes page is just missing, for some mysterious reason. Obtain it by changing the extension in macOS release link to `.deb` (or click [here](https://gms.yoyogames.com/GameMaker-2023.4.0.84.deb)). Install this version
- Clone this repository/find the Code button on the main page, press download ZIP and extract it
- Download UndertaleModCli
- Run `path/to/UndertaleModCli (the executable) load path/to/void_stranger/data.win --scripts path/to/copier.csx`

Once you've followed these steps, you can already build and run the editor on its own inside GameMaker. You won't be able to play levels, but it is useful when developing the UI.

# Merging

### Fast, simple method (Windows only)
If you are not going to be merging a lot, this might be ideal.
- Open the void-stranger-endless-void.yyp project in GameMaker
- Build the project as a .zip
- From the .zip, copy the data.win to the `projectscripts` folder
- Open UndertaleModTool and select Void Stranger's data.win
- Run the `merger.csx` script and save once it's done

### Setting up the build scripts (Windows & Linux)
This method takes a bit of time to set up, but it's a lot more ideal for development.

Linux users should use the `.sh` scripts, and Windows users should use the `.bat` scripts.
- Download UndertaleModCli
- Copy and rename `.variables.structure.sh`/`.bat` to `.variables.sh`/`.bat` (Running any of the `.sh/.bat` scripts does this for you automatically)
- Open `.variables.sh`/`.bat` (for editing) to fill the path variables

You may now run `build_and_merge.sh`/`.bat`. Linux also has `clean_assets.sh` and `copy_assets.sh` (feel free to make a PR with Windows versions)
