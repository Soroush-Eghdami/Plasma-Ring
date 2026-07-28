# Electric Plasma Ring

A mesmerizing animated plasma ring built with Pygame. Glowing particles orbit a pulsating center, connected by energetic light streaks that shift and flow in real time.

![Plasma Ring Screenshot](screenshot.png) *(replace with an actual screenshot)*

## Features

- 180 animated particles forming a dynamic, breathing ring
- 40 glowing connecting lines creating an electric "plasma" effect
- Pulsating cyan core
- Highlighted trailing dot for extra motion
- Smooth 60 FPS animation

## Requirements

- Python 3.6+
- [Pygame](https://www.pygame.org/)

## Installation

1. Clone this repository or download the script.
2. Install Pygame:

```bash
pip install pygame
```

## Usage

Run the script:

```bash
python plasma_ring.py
```

A window will open with the animation. Close the window or press the **X** button to exit.

## Code Structure

- `plasma_ring.py` – the main (and only) script.
- The animation runs inside a `while` loop, updating particle positions and colors each frame using trigonometric functions.
- All rendering is done with `pygame.draw.circle` and `pygame.draw.line`.

## Customization

You can tweak the animation by modifying these values in the script:

- `angle += 0.02` – change speed of rotation
- `r = 170 + 12 * math.sin(...)` – ring radius and wobble
- `pulse = 55 + 8 * math.sin(...)` – center pulse size
- Colors are defined as RGB tuples, e.g. `(0, 255, 255)` – adjust for different palettes

## License

This project is free to use, modify, and share. No warranty provided.

---

*Enjoy the plasma!*
