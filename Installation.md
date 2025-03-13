# In Sync Game Installation Guide

This guide will help you install and run **In Sync Game**, a cooperative card game where players must play cards in ascending order without communication.

## Prerequisites

- Python 3.11 or newer
- `pip` (Python package manager)

## Installation Steps

### 1. Clone the repository

First, clone the repository to your local machine using `git`:

```
git clone https://github.com/ocean-onion/In-Sync-OM-Public.git
cd In-Sync-OM-Public
```

### 2. Install the required dependencies

Run the following command to install the dependencies:

```
pip3 install -r requirements.txt
```

### 3. Install the game package

Install the In Sync Game package using `pip`:

```bash
pip3 install .
```

> **Note**: If you encounter any errors with `pip3`, make sure Python 3 and pip are correctly installed and available in your environment.

## Running the Game

After installation, you can run the game in one of two ways:

### 1. Using the command-line entry point:
```bash
insync-game
```

> **Note**: If you receive a `command not found` error, you can try running the game directly by executing:
```bash
python3 main.py
```

### 2. Or by directly running the module:
```bash
python3 -m main
```

You can choose between:
- **S**: Styled game with colors
- **P**: Plain text game
- **T**: Test functions