
# Project Structure

The Mind Game project is organized as follows:

```
TheMind/
├── Docs/                    # Documentation
│   ├── INSTALL.md           # Installation instructions
│   ├── LICENSE              # License
│   └── structure.md         # Project Structure
│
├── games/                   # Game implementations
│   ├── plaingame.py         # Plain text version
│   ├── styledgame.py        # Styled version with colors
│   └── testfunc.py          # Testing functions
│
│
├── utils/                   # Utility functions
│   ├── utilities.py         # Shared utility functions
│   └── dev.py               # Developer commands
│
│
└── main.py                  # Entry point
```

## Key Files:

- **main.py**: Entry point for the application allowing choice between styled and plain versions
- **games/plaingame.py**: Implementation with plain text (no styling)
- **games/styledgame.py**: Implementation with styled text (colors and effects)
- **utils/utilities.py**: Shared utility functions used by both implementations
  - Text styling (colors, formatting)
  - Timing controls (countdown, typing effects)
  - Screen clearing
- **utils/dev.py**: Developer commands for testing and debugging
- **games/testfunc.py**: Testing utilities for individual functions

## Documentation:

- **docs/cs_doc.md**: Computer Science documentation with project plan, features, and timeline