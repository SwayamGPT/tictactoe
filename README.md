# Tic Tac Toe

A Tic Tac Toe game in C++17 with [SFML](https://www.sfml-dev.org/). Play against the computer, a friend on the same computer, or someone on your network.

## Features

- **Play vs AI** at three levels. The AI picks its best move (minimax) 30% of the time on Easy, 70% on Medium and always on Hard.
- **2 Player Local** on one computer
- **Host Game / Join Game** over a local network
- Animated pieces

## Download for Windows

Every push to `main` builds the game. Open the latest **Build Windows EXE** run in the [Actions tab](https://github.com/SwayamGPT/tictactoe/actions), sign in to GitHub, and download `TicTacToe-Windows-Playable`. Keep all the extracted files together.

## Build it yourself

You need a C++17 compiler and SFML 2.5 or 2.6. SFML 3 does not work.

**Linux (Debian or Ubuntu).** Compile directly, because `CMakeLists.txt` covers only Windows and macOS:

```bash
sudo apt install g++ libsfml-dev
g++ -std=c++17 tictactoe.cpp -o tictactoe -lsfml-graphics -lsfml-window -lsfml-system -lsfml-network -lsfml-audio
./tictactoe
```

**Windows.** Set `SFML_DIR` to the folder that holds `SFMLConfig.cmake`:

```powershell
cmake -B build -S . -DSFML_DIR="C:\SFML\SFML-2.6.2\lib\cmake\SFML"
cmake --build build --config Release
```

Copy the SFML DLLs and `LiberationSans-Regular.ttf` next to the built `TicTacToe.exe`.

**macOS.** Install SFML 2, then:

```bash
cmake -B build -S .
cmake --build build
```

## Play over a network

1. One player chooses **Host Game** and shares the IP address on screen.
2. The other chooses **Join Game** and enters it.

The host plays X and goes first. The game uses TCP port 53000, so allow it through the host's firewall.

## Font

The game uses Liberation Sans, which has its own license in `LiberationSans-LICENSE.txt`.

## License

Copyright (c) Swayam Gupta. Source-available and free to use for any purpose. You may change your own copy and send pull requests, but you may not copy the code into another project or use it to build a clone. See [LICENSE](LICENSE) for the full terms.
