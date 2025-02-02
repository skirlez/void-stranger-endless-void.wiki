This page contains instructions for building Endless Void and on how to merge it with Void Stranger.

All .csx scripts mentioned are in the `csx` folder.
Make sure to run the scripts without moving them.
The scripts rely on their relative location to the rest of the project to find other folders for convenience reasons, so moving the files would break the scripts.


# Setup

Endless Void targets [UndertaleModTool Commit Hash 3112518](https://github.com/UnderminersTeam/UndertaleModTool/commit/3112518ecb93b6d68886412d2c910bb258ba710f).

(Unfortunately we can't use the latest stable release...)

You can download the artifacts [here](https://github.com/UnderminersTeam/UndertaleModTool/actions/runs/12875152957).
Once they expire you will have to compile it yourself. (Instructions on their README, it's pretty straightforward.)

### Project Setup
- Download and install GameMaker 2023.4.0.84 from GameMaker's legacy [release notes](https://gms.yoyogames.com/ReleaseNotes.html) page. Void Stranger was compiled with the 2023.4 runtime
- Run the `copier.csx` script on Void Stranger's data.win to copy all the required Void Stranger assets into the GameMaker project

### Note for developers on Linux
- an Ubuntu build of GameMaker 2023.4.0.84 does seem to exist and function! The button for it on the release notes page is just missing, for some mysterious reason. Obtain it by changing the extension in macOS release link to `.deb` (or click [here](https://gms.yoyogames.com/GameMaker-2023.4.0.84.deb))
- There is no UndertaleModTool for Linux, but UndertaleModCli works


Once you've done these steps, you can already build and run the editor on its own inside GameMaker. You won't be able to play levels, but it is useful when developing the UI.

# Merging

### Fast, simple method (Windows only)
If you are not going to be merging a lot, this might be ideal.
- Build the project as a .zip in GameMaker.
- Copy the data.win to the `csx` folder
- Open UndertaleModTool and select Void Stranger's data.win
- Run the `merger.csx` script and save once it's done

### Setting up the build scripts (Linux Only)
This method takes more time to set up, but it's a lot more ideal for development.
- Download/compile UndertaleModCli
- Open (for editing) the build.sh
- Fill the empty variables. There are comments in the files to help you.

Running build.sh will now build Endless Void's GameMaker project and merge it with Void Stranger for you.

There could potentially be a build.bat script for Windows, but I have not gotten around to writing it.
