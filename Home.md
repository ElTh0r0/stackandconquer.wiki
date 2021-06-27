# StackAndConquer
StackAndConquer is a challenging tower conquest board game inspired by [Mixtour](https://spielstein.com/games/mixtour) created by Dieter Stein who allows free copying and using the rule texts and graphics under [CC license (BY-NC)](https://creativecommons.org/licenses/by-nc/4.0/). Objective is to build a stack of stones with at least five stones and a stone with the players color on top.

## Installation
* [Build for Windows, macOS (untested) or ReactOS](https://github.com/ElTh0r0/stackandconquer/releases)
* [AppImage](https://download.opensuse.org/repositories/home:/ElThoro/AppImage/StackAndConquer-latest-x86_64.AppImage)
* [Ubuntu PPA](https://launchpad.net/~elthoro/+archive/stackandconquer)
* [Builds for Cent OS, Debian, Fedora, openSUSE, SLE](http://software.opensuse.org/download.html?project=home%3AElThoro&package=stackandconquer)
* [Arch AUR](https://aur.archlinux.org/packages/stackandconquer/)

Note: The **macOS** release was created automatically on a build server and is untested due to missing hardware! If you are facing any trouble, [please create an issue](https://github.com/ElTh0r0/stackandconquer/issues).

## Create CPU opponent
**ECMAScript version:** Qt <= 5.11 supports only ECMAScript 5, so ES5 should be chosen for compatibility reasons!

Computer opponents are scripted in a separate JavaScript file. If one wants to create his own CPU opponent, one has to put the new created **.js** file into the user folder **~/.local/share/stackandconquer/cpu/** (Linux) or into the sub folder **cpu** of the installation (Windows). After restarting the application, the script shows up inside the settings dialogue for choosing an opponent. One can use any [available script](https://github.com/ElTh0r0/stackandconquer/blob/master/data/cpu/) as a template.

While the script is loaded the first time at game start, the (optional) function `initCPU()` is called, which could be used for initialization purposes. The only mandatory function is `callCPU(jsonBoard, jsonMoves, nDirection)`, which is the interface between game and script and is called as soon as it is CPUs turn. The function has 3 parameters (names could be changed):
1. `jsonBoard`: Current board encoded as JSON string. It is an array including padding around the board and the board itself with the placed stones. Each field is represented as string (padding: "-", outside board only used for non rectangular boards: "#", e.g. empty field: "", tower example: "112" = stone of second player is on top).
1. `jsonMoves`: List of all legal moves for the current player encoded as JSON string. Description of a move, see below.
1. `nDirection`: Current playing direction (only interesting for more than 2 players): +1 clockwise / -1 counter clockwie

The return value of `callCPU` is an array with size 3 and has to contain a valid move. The game checks, if CPU is making a valid move and throwing an exception in case of an invalid move.

### Move
* A move is an array with size 3 containing only integers
* General move array: [index **from**, number of stones, index **to**]
* Example place a stone on empty field with index 80: [-1, 1, 80]
* Example move 2 stones from field 80 to field 83: [80, 2, 83]

### Board field indices (rectangular 5x5, padding 5)
![boardindex](https://user-images.githubusercontent.com/26674558/123554625-25cee080-d781-11eb-848c-2575d514e157.png)