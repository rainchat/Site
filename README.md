# 🐍 Snake Game Server

A modern web-based Snake game built with Node.js, Express, and vanilla JavaScript. Features a sleek UI, smooth gameplay, and persistent high score tracking.

## Features

- 🎮 Classic snake game mechanics
- 🎨 Modern, responsive UI design
- 📊 Score tracking with persistent high scores
- ⌨️ Multiple control schemes (Arrow keys or WASD)
- ⏸️ Pause/Resume functionality
- 🔄 Easy restart and new game options
- 📱 Responsive design for different screen sizes
- 💾 High score persistence using localStorage

## Prerequisites

- Node.js (v12 or higher)
- npm (comes with Node.js)

## Installation

1. Clone the repository or download the source code
2. Navigate to the project directory
3. Install dependencies:

```bash
npm install
```

## Running the Server

Start the server with:

```bash
npm start
```

The server will start on port 3000 by default. You'll see:

```
🎮 Snake Game Server is running on http://localhost:3000
Open your browser and navigate to http://localhost:3000 to play!
```

## How to Play

1. Open your browser and navigate to `http://localhost:3000`
2. Click "Start Game" or press any movement key to begin
3. Control the snake using:
   - **Arrow Keys** (↑ ↓ ← →)
   - **WASD Keys** (W, A, S, D)
4. Press **Space** to pause/resume the game
5. Eat the red food to grow and increase your score
6. Avoid hitting the walls or yourself!

## Game Controls

| Key | Action |
|-----|--------|
| Arrow Keys / WASD | Move the snake |
| Space | Pause/Resume |
| Start Game Button | Begin a new game |
| Pause Button | Pause/Resume the game |
| New Game Button | Restart during gameplay |

## Project Structure

```
snake-game-server/
├── server.js           # Express server configuration
├── package.json        # Node.js dependencies and scripts
├── README.md          # Project documentation
└── public/            # Static files served by Express
    ├── index.html     # Main HTML file
    ├── styles.css     # Game styling
    └── game.js        # Snake game logic
```

## Configuration

To change the server port, set the `PORT` environment variable:

```bash
PORT=8080 npm start
```

## Technologies Used

- **Backend**: Node.js with Express.js
- **Frontend**: HTML5, CSS3, JavaScript (ES6+)
- **Graphics**: HTML5 Canvas API
- **Storage**: localStorage for high score persistence

## Game Features

### Gameplay
- Smooth 60 FPS gameplay
- Grid-based movement system
- Collision detection for walls and self
- Random food spawning
- Snake growth mechanics

### UI/UX
- Clean, modern interface
- Gradient background
- Responsive design
- Game state screens (Start, Playing, Game Over)
- Real-time score display
- High score persistence across sessions

## Browser Compatibility

The game works on all modern browsers that support:
- HTML5 Canvas
- ES6 JavaScript
- localStorage API

Tested on:
- Chrome 90+
- Firefox 88+
- Safari 14+
- Edge 90+

## License

ISC

## Contributing

Feel free to submit issues and enhancement requests!

## Troubleshooting

**Issue**: Server won't start
- **Solution**: Make sure port 3000 is not already in use, or set a different port using the PORT environment variable

**Issue**: Game doesn't load
- **Solution**: Ensure all files are in the correct directories and that you've run `npm install`

**Issue**: Controls not responding
- **Solution**: Make sure the browser window has focus and the game has started

## Future Enhancements

Potential features for future versions:
- Difficulty levels (speed variations)
- Multiple game modes
- Sound effects and background music
- Leaderboard system
- Multiplayer support
- Mobile touch controls
- Power-ups and special items
