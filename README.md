# Poker

A multiplayer Texas Hold'em poker game written in Python (2023). The game started as a single-window version where all players share one terminal, and was then extended into a client–server version where each player connects from their own terminal over TCP sockets on a local network.

## Features

- **Hand evaluation:** detects royal flush, straight flush, four of a kind, full house, flush, straight, three of a kind, two pair, pair and high card, and compares hands (including ties and split pots).
- **Full betting rounds:** ante, small/big blinds with rotating positions, pre-flop betting, and betting after the flop, turn and river.
- **Player actions:** check, call, raise, fold and all-in.
- **Bankroll handling:** broke players are detected and can rebuy.
- **Networked play:** a socket server runs the game and serialises the game state to each client with `pickle`. Clients send back their chosen action.

## Project structure

| File | Description |
|---|---|
| `cards.py` | Deck, dealing, hand ranking and scoring |
| `players.py` | `player` class (bets, folds, all-in, winnings) and a lightweight `sendable_player` sent to clients |
| `game.py` | `Game` class: blinds, betting rounds, pot handling and messaging to clients |
| `server.py` | Starts the socket server, waits for players to join and runs the game loop |
| `client.py` | Terminal client: connects to the server, shows your cards/bank and prompts for actions |
| `initial-version/` | The original single-window version (all players in one terminal) |
| `test/` | Scratch scripts used while developing |

## Running

Requires Python 3. The networked version uses only the standard library. The initial version also imports `pandas`.

### Networked version (one terminal per player)

1. Set the server's local IP address in both `server.py` (`server = ...`) and `client.py` (`self.server = ...`). Both are currently set to `192.168.1.4`, port `5050`.
2. Start the server:
   ```bash
   python server.py
   ```
   By default it waits for **3 players** with a starting bank of **1000** (see `start(3, 1000)` in `server.py`).
3. On each player's machine (or terminal), start a client and enter a name:
   ```bash
   python client.py
   ```

### Single-window version

```bash
cd initial-version
python players.py
```

You will be asked for three player names and a starting bank.

## Possible extensions

The game currently only works over a local network. A natural next step would be a web front end with logins and game rooms so that people could play across the internet.
