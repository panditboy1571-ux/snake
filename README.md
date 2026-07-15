# 🐍 Snake Game

A fun and interactive Snake game built with HTML5, CSS3, and JavaScript. Play it live at: **https://panditboy1571-ux.github.io/**

## Features

✨ **Game Features:**
- Classic Snake gameplay with smooth controls
- Collision detection (walls and self-collision)
- Score tracking system
- Pause/Resume functionality
- Game Over detection
- Responsive design
- Beautiful gradient UI

🎮 **Controls:**
- **Arrow Keys** - Move the snake (↑ ↓ ← →)
- **START GAME** - Begin playing
- **PAUSE** - Pause the game
- **RESET** - Start over

## How to Play

1. Click **START GAME** to begin
2. Use arrow keys to control the snake
3. Eat the red food to grow and increase your score
4. Avoid hitting walls and yourself
5. Try to get the highest score!

## Sharing

Share the game with friends:
- 📋 **Copy Link** - Copy the game URL
- 🐦 **Twitter** - Share on Twitter
- 📘 **Facebook** - Share on Facebook  
- 💬 **WhatsApp** - Share via WhatsApp

## Installation (Local)

1. Clone the repository:
```bash
git clone https://github.com/panditboy1571-ux/snake.github.io.git
```

2. Open `index.html` in your browser

3. Start playing! 🎮

## Code Structure

### HTML
- Canvas element for game rendering
- Score and status displays
- Game control buttons
- Share section with social links

### CSS
- Gradient background design
- Responsive layout
- Smooth animations
- Button styling and hover effects

### JavaScript
- Game loop (100ms tick rate)
- Direction control with arrow keys
- Collision detection:
  - Wall collision
  - Self-collision
- Food spawning
- Snake growth mechanics
- Game state management (playing, paused, game over)

## Game Logic

### Snake Movement
- Snake moves in a grid (20x20 pixels per cell)
- Direction cannot reverse directly
- Head updates position based on current direction

### Collision Detection
```javascript
function checkCollisions(head) {
    // Wall collision
    if (head.x < 0 || head.x >= CANVAS_WIDTH || 
        head.y < 0 || head.y >= CANVAS_HEIGHT) {
        return true;
    }
    
    // Self collision
    for (let i = 0; i < snake.length; i++) {
        if (head.x === snake[i].x && head.y === snake[i].y) {
            return true;
        }
    }
    return false;
}
```

### Food Mechanics
- Food spawns at random grid positions
- When snake eats food: snake grows, score increases by 10
- When snake doesn't eat: tail is removed (constant length)

## Technical Details

- **Canvas:** 400x400 pixels
- **Grid Size:** 20x20 pixels
- **Game Tick Rate:** 100ms
- **Score Increment:** +10 per food

## Browser Compatibility

Works on all modern browsers:
- Chrome ✓
- Firefox ✓
- Safari ✓
- Edge ✓

## Author

Created by [panditboy1571-ux](https://github.com/panditboy1571-ux)

## License

This project is open source and available under the MIT License.

---

**Play Now:** 🎮 https://panditboy1571-ux.github.io/