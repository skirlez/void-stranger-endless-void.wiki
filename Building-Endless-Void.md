This page contains instructions for building Endless Void and on how to merge it with Void Stranger.

All `.sh`/`.bat` scripts mentioned are in the `projectscripts` folder.

All `.csx` scripts mentioned are in the `projectscripts/csx` folder.

Make sure to run the .csx scripts without moving them.
The scripts rely on their relative location to the rest of the project to find other folders for convenience reasons, so moving the files would break the scripts.

The `.sh`/`.bat` scripts may be moved (as long as `.variables.sh`/`.bat` is present with them)

# Setup

Endless Void targets [UndertaleModTool/UndertaleModCli Commit Hash 3112518](https://github.com/UnderminersTeam/UndertaleModTool/commit/3112518ecb93b6d68886412d2c910bb258ba710f).

(Unfortunately we can't use the latest stable release...)

You can download the artifacts [here](https://github.com/UnderminersTeam/UndertaleModTool/actions/runs/12875152957).
Once they expire you will have to compile it yourself. (Instructions on their README, it's pretty straightforward.)

Steps for developers on Windows
- Download and install GameMaker 2023.4.0.84 from GameMaker's legacy [release notes](https://gms.yoyogames.com/ReleaseNotes.html) page
- Download/Compile UndertaleModTool, open it and select Void Stranger's data.win
- Run the `copier.csx` to copy all the required Void Stranger assets into the GameMaker project

Steps for developers on Linux
- an Ubuntu build of GameMaker 2023.4.0.84 does seem to exist and function! The button for it on the release notes page is just missing, for some mysterious reason. Obtain it by changing the extension in macOS release link to `.deb` (or click [here](https://gms.yoyogames.com/GameMaker-2023.4.0.84.deb))
- Download/Compile UndertaleModCli
- Run `path/to/UndertaleModCli (the executable) load path/to/void_stranger/data.win --scripts path/to/copier.csx`

Once you've followed these steps, you can already build and run the editor on its own inside GameMaker. You won't be able to play levels, but it is useful when developing the UI.

# Merging

### Fast, simple method (Windows only)
If you are not going to be merging a lot, this might be ideal.
- Build the project as a .zip in GameMaker.
- Copy the data.win to the `projectscripts` folder
- Open UndertaleModTool and select Void Stranger's data.win
- Run the `merger.csx` script and save once it's done

### Setting up the build scripts (Windows & Linux)
This method takes a bit of time to set up, but it's a lot more ideal for development.

Linux users should use the `.sh` scripts, and Windows users should use the `.bat` scripts.
- Download/compile UndertaleModCli
- Copy and rename `.variables.structure.sh`/`.bat` to `.variables.sh`/`.bat` (Running any of the `.sh/.bat` scripts does this for you automatically)
- Open `.variables.sh`/`.bat` (for editing) to fill the path variables

You may now run `build_and_merge.sh`/`.bat`. Linux also has `clean_assets.sh` and `copy_assets.sh` (feel free to make a PR with Windows versions)
