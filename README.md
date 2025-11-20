# Island Explorer: A Survival Adventure Game

A cooperative survival adventure game where players work together to escape a tropical island by solving puzzles and collecting raft materials. Perfect for English language learning!

## Features

- **Cooperative Gameplay**: 2-4 players work together to survive and escape
- **AI-Powered Puzzles**: Dynamic puzzle generation using Google's Gemini API (optional)
- **Voice Narration**: Pre-recorded voice-over files for immersive storytelling
- **Mobile-Friendly**: Fully responsive design with touch-optimized controls
- **Fog of War**: Explore the island tile by tile, revealing new locations
- **Custom Learning Content**: Add your own word lists or sentences for personalized puzzles

## Setup

### Basic Setup (No API Key Required)

1. Clone or download this repository
2. Ensure all audio files are in the `island_explorer_voiceovers/` folder
3. Open `index.html` in a web browser
4. The game works without an API key, but puzzles will be disabled

### With Puzzle Generation (API Key Required)

1. Get a free API key from [Google AI Studio](https://makersuite.google.com/app/apikey)
2. Open `index.html` in a web browser
3. Enter your API key in the setup screen before starting the game
4. Puzzles will now be generated dynamically based on your custom learning content

## File Structure

```
island-explorer/
├── index.html                          # Main game file
├── island_explorer_voiceovers/         # Audio files directory
│   ├── intro_game_start.wav
│   ├── beach_crash_site.wav
│   ├── beach_turtle_beach.wav
│   ├── beach_quicksand_pit.wav
│   ├── beach_calm_beach.wav
│   ├── plains_waterfall.wav
│   ├── plains_shipwreck.wav
│   ├── plains_raging_river.wav
│   ├── plains_grassy_plains.wav
│   ├── plains_cove.wav
│   └── plains_flower_field.wav
├── README.md                           # This file
└── .gitignore                          # Git ignore file
```

## How to Play

1. **Setup**: Choose the number of players (2-4) and customize player names and colors
2. **Start Game**: Click "Start Adventure" to begin
3. **Move**: Drag your player piece to highlighted green tiles, or tap on mobile devices
4. **Explore**: Each location reveals new areas and presents challenges
5. **Solve Puzzles**: Answer English puzzles to collect items or overcome obstacles
6. **Win**: Collect all 8 raft materials to build your escape raft!

## Mobile Support

The game is fully optimized for mobile devices:
- **Tap-to-Move**: Easier than dragging on small screens
- **Touch-Friendly**: All buttons meet minimum 44x44px tap target size
- **Responsive Layout**: Adapts to phone and tablet screen sizes
- **Touch Events**: Smooth drag-and-drop support on touch devices

## Customization

### Adding Custom Learning Content

1. Enter words or sentences in the "Custom Learning Content" field during setup
2. The AI will use these for puzzle generation
3. You can also upload a `.txt` file with your content

### Audio Files

Audio files follow the naming pattern: `{type}_{location_name_lowercase_with_underscores}.wav`

Example: "Calm Beach" (beach type) → `beach_calm_beach.wav`

## Requirements

- Modern web browser (Chrome, Firefox, Safari, Edge)
- Internet connection (for puzzle generation, if using API key)
- Audio files in `island_explorer_voiceovers/` folder

## Browser Compatibility

- Chrome/Edge: Full support
- Firefox: Full support
- Safari: Full support (iOS 12+)
- Mobile browsers: Full support with touch optimization

## Troubleshooting

### Puzzles Not Working
- Ensure you've entered a valid Gemini API key in the setup screen
- Check your internet connection
- Verify the API key is correct at [Google AI Studio](https://makersuite.google.com/app/apikey)

### Audio Not Playing
- Check that audio files are in the `island_explorer_voiceovers/` folder
- Ensure file names match the expected pattern
- Check browser console for error messages

### Mobile Issues
- Try using tap-to-move instead of dragging
- Ensure you're using a modern mobile browser
- Clear browser cache if experiencing issues

## License

This project is open source and available for educational use.

## Credits

- Game design and development
- Voice-over narration
- Puzzle generation powered by Google Gemini API

## Contributing

Feel free to submit issues or pull requests to improve the game!

