# StackAndConquer
StackAndConquer is a challenging tower conquest board game inspired by [Mixtour](https://spielstein.com/games/mixtour) created by Dieter Stein who allows free copying and using the rule texts and graphics under [CC license (BY-NC)](https://creativecommons.org/licenses/by-nc/4.0/). Objective is to build a stack of stones with at least five stones and a stone with the players color on top.

## Installation
* Ubuntu PPA:
  * https://launchpad.net/~elthoro/+archive/stackandconquer
* Builds for Arch, Cent OS, Debian, Fedora, openSUSE:
  * https://software.opensuse.org/download.html?project=home%3AElThoro&package=stackandconquer
* Build for Windows, macOS (untested) or AppImage:
  * https://github.com/ElTh0r0/stackandconquer/releases

Note: The **macOS** release was created automatically on a build server and is untested due to missing hardware! If you are facing any trouble, [please create an issue](https://github.com/ElTh0r0/stackandconquer/issues).

## Create CPU opponent
**ECMAScript version:** Qt <= 5.11 supports only ECMAScript 5, so ES5 should be chosen for compatibility reasons!

**Attention:** With v0.9.0 the JS opponent handling will be slightly changed and v0.8.0 scripts won't be compatible with newer game versions! This page will be updated as soon as v0.9.0 is released.

**For v0.8.0:** Computer opponents are scripted in a separate JavaScript file. If one wants to create his own CPU opponent, one has to put the new created **.js** file into the user folder **~/.local/share/stackandconquer/cpu/** (Linux) or into the sub folder **cpu** of the installation (Windows). After restarting the application, the script shows up inside the settings dialogue for choosing an opponent. One can use [DummyCPU.js](https://github.com/ElTh0r0/stackandconquer/blob/master/data/cpu/DummyCPU.js) script as a template.

Every script file needs a function `makeMove()`, which is the interface between game and script and is called as soon as it is CPUs turn. The return value of this function tells the game, if CPU wants to set a stone onto a free field (e.g. return value "`0,0`": A stone shall be put on field with coordinate `0,0`) or if a tower shall be moved (e.g. return value "`0,0|1,1|2`": Two stones shall be moved from field `0,0` to field `1,1`). The game checks, if CPU is making a valid move. The variable `board` represents the complete playing field and includes all towers as three-dimensional array.