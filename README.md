# Nova

> **A learning project from before the ChatGPT/Claude era.** All of the code here was written by hand in 2023–24, while I was teaching myself Python, networking and web development. It's kept as it was written, without any later cleanup of the code.

A multiplayer Texas Hold'em poker game in Python, built in two stages:

1. **[`terminal/`](terminal/), 2023:** the game engine, first as a single-window game and then as a client–server game where each player connects from their own terminal over TCP sockets on a local network.
2. **[`web/`](web/), 2024:** a Flask web application around the same engine, with user accounts, game rooms, real-time chat and gameplay over WebSockets (Flask-SocketIO).

## Game engine

- **Hand evaluation:** detects royal flush, straight flush, four of a kind, full house, flush, straight, three of a kind, two pair, pair and high card, and compares hands (including ties and split pots).
- **Full betting rounds:** ante, small/big blinds with rotating positions, pre-flop betting, and betting after the flop, turn and river.
- **Player actions:** check, call, raise, fold and all-in.
- **Bankroll handling:** broke players are detected and can rebuy.

---

## Stage 1: terminal and socket version (`terminal/`)

A socket server runs the game and serialises the game state to each client with `pickle`. Clients send back their chosen action.

| File | Description |
|---|---|
| `cards.py` | Deck, dealing, hand ranking and scoring |
| `players.py` | `player` class (bets, folds, all-in, winnings) and a lightweight `sendable_player` sent to clients |
| `game.py` | `Game` class: blinds, betting rounds, pot handling and messaging to clients |
| `server.py` | Starts the socket server, waits for players to join and runs the game loop |
| `client.py` | Terminal client: connects to the server, shows your cards/bank and prompts for actions |
| `initial-version/` | The original single-window version (all players in one terminal) |
| `test/` | Scratch scripts used while developing |
| `socket-prototype/` | The first socket test bench (Dec 2023), built with dummy player objects before networking was added to the game |

### Running

Requires Python 3. The networked version uses only the standard library. The initial version also imports `pandas`.

**Networked version (one terminal per player):**

1. Set the server's local IP address in both `server.py` (`server = ...`) and `client.py` (`self.server = ...`). Both are currently set to `192.168.1.4`, port `5050`.
2. Start the server:
   ```bash
   cd terminal
   python server.py
   ```
   By default it waits for **3 players** with a starting bank of **1000** (see `start(3, 1000)` in `server.py`).
3. On each player's machine (or terminal), start a client and enter a name:
   ```bash
   python client.py
   ```

**Single-window version:**

```bash
cd terminal/initial-version
python players.py
```

You will be asked for three player names and a starting bank.

---

## Stage 2: web version (`web/`)

The next step was to make the game playable through a browser. Before building it, I worked through publicly available Flask tutorials (a login site and a Socket.IO chat room). This app merges and extends those ideas:

- **User accounts:** sign-up and login with hashed passwords (`werkzeug.security`) and session management via Flask-Login.
- **Rooms:** create a room with a random 4-letter code or join an existing one. Empty rooms are cleaned up automatically.
- **Chat:** real-time room chat over Flask-SocketIO, with messages stored in SQLite (Flask-SQLAlchemy) so they persist across reloads.
- **Poker integration:** once at least two players are in a room, the host sets a starting bank and starts a game. The poker engine (`website/poker/`, adapted from the terminal version) runs in a background thread and talks to the web clients through queues and Socket.IO events.

| Path | Description |
|---|---|
| `main.py` | Entry point: creates the app and starts the Socket.IO server |
| `website/__init__.py` | App factory, database and login manager setup |
| `website/models.py` | `User`, `Game`, `my_room` and `Message` models |
| `website/auth.py` | Sign-up, login and logout routes |
| `website/views.py` | Home, room, game and debug (`/db`) pages |
| `website/sockets.py` | Socket.IO events for joining/leaving rooms, chat and poker actions |
| `website/functions.py` | Queue helpers that pass player input/output between the web layer and the game |
| `website/poker/` | The poker engine adapted for the web |
| `website/templates/`, `website/static/` | Jinja templates, CSS and JavaScript |

### Running

```bash
pip install flask flask-sqlalchemy flask-login flask-socketio pandas
cd web
python main.py
```

Then open `http://127.0.0.1:5000`. The SQLite database is created automatically in `instance/` on first run.

> **Note:** this is a learning project and is not meant for deployment. For example, the secret key is hard-coded in the source.

## History

The socket prototype (`Python-Sockets`) and the web version (`Flask`) were originally developed in separate repositories and merged in here with their commit histories preserved.
