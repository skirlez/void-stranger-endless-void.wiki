## Setup

Steps for developers on Windows
- Download and install GameMaker 2023.4.0.84 from GameMaker's legacy [release notes](https://gms.yoyogames.com/ReleaseNotes.html) page
- Launch it to install the 2023.4.0.113 runtime. Note that you'll need to have an account for building to work.
- Clone this repository/find the Code button on the main page, press download ZIP and extract it
- Download UndertaleModTool, open it and select Void Stranger's data.win
- Run the `g3man/copy-game-assets.csx` script to copy all the required Void Stranger assets into the GameMaker project.

Once you've followed these steps, you can already build and run Endless Void on its own inside GameMaker. You won't be able to play levels, but it is useful when developing the UI.

## Merging

Void Stranger is a g3man mod and it uses `frida.py` (from the `g3man` folder) for CLI building. You need any version of Python 3 to run it. The first time you run `frida.py` it will create a `frida-config.ini` for you, which you must open for editing to fill all the variables.

Once the variables have been filled, you may do
```
python3 frida.py package
```
To package the mod as a profile (in `out`), or
```
python3 frida.py apply
```
to apply it to the game directly.
