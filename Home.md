# StackAndConquer
StackAndConquer is a challenging tower conquest board game inspired by [Mixtour](https://spielstein.com/games/mixtour). Objective is to build a stack of stones with at least five stones and a stone with the players color on top.

## Installation
* Ubuntu PPA:
  * https://launchpad.net/~elthoro/+archive/stackandconquer
* Builds for Arch, Cent OS, Debian, Fedora, openSUSE:
  * https://software.opensuse.org/download.html?project=home%3AElThoro&package=stackandconquer
* Build for Windows, macOS (untested) or AppImage:
  * https://github.com/ElTh0r0/stackandconquer/releases

Note: The **macOS** release was created automatically on a build server and is untested due to missing hardware! If you are facing any trouble, [please create an issue](https://github.com/ElTh0r0/stackandconquer/issues).

## Create CPU opponent
Computer opponents are scripted in a separate JavaScript file. If one wants to create his own CPU opponent, one has to put the new created **.js** file into the user folder **~/.local/share/stackandconquer/cpu/** (Linux) or into the sub folder **cpu** of the installation (Windows). After restarting the application, the script shows up inside the settings dialogue for choosing an opponent. One can use in the installation included "DummyCPU" script as a template: **/usr/share/stackandconquer/cpu/DummyCPU.js** (Linux) or in sub folder **cpu/DummyCPU.js** of the installation (Windows).

Every script file needs a function `makeMove()`, which is the interface between game and script and is called as soon as it is CPUs turn. The return value of this function tells the game, if CPU wants to set a stone onto a free field (e.g. return value "`0,0`": A stone shall be put on field with coordinate `0,0`) or if a tower shall be moved (e.g. return value "`0,0|1,1|2`": Two stones shall be moved from field `0,0` to field `1,1`). The game checks, if CPU is making a valid move. The variable `board` represents the complete playing field and includes all towers as three-dimensional array.