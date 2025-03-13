
# The Mind Game

A cooperative card game where players attempt to play cards in ascending order without communicating.

## Installation

You can install The Mind Game using pip:

```bash
pip install git+https://github.com/ocean-onion/the-mind-python-game.git
```

## Running the Game

After installation, you can run the game in two ways:

1. Using the command-line entry point:
   ```bash
   mind-game
   ```

2. Or by directly running the module:
   ```bash
   python -m mind_game
   ```

## Game Rules

1. Players are dealt cards from a deck numbered 1-70 (with some cards randomly removed)
2. Players must play their cards in ascending order
3. No communication allowed between players about their cards
4. If a card is played out of order, the game ends
5. If all cards are played in correct order, players win

## Features

- Real-time gameplay (any player can play at any time)
- Privacy mechanisms for viewing cards
- Card history tracking
- Color-coded messages (in styled version)
- Developer commands for testing and debugging
