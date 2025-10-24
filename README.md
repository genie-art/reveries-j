# Rêveries

An interactive WebGL generative art project that creates mesmerizing depth-based displacement effects on images. Rêveries transforms static images into flowing, dreamlike visual experiences using real-time shader effects.

![Rêveries Demo](demo.gif)

## Features

- **Real-time WebGL Effects**: GPU-accelerated shader-based rendering
- **Depth Map Displacement**: Uses depth maps to create 3D-like parallax and flow effects
- **Interactive Controls**: Comprehensive parameter tweaking via Tweakpane UI
- **Multiple Presets**: 14 carefully crafted visual presets (Soft Dream, Sharp Flow, Nebula, etc.)
- **Custom Image Upload**: Load your own source images and depth maps
- **Mouse Interaction**: Interactive cursor effects that respond to movement
- **Export Functionality**: Save your creations as PNG files
- **Randomization**: Generate unexpected variations with random parameters

## Demo

[Live Demo](#) <!-- Add your GitHub Pages or demo URL here -->

## Installation

### Local Setup

1. Clone the repository:
```bash
git clone https://github.com/yourusername/reveries.git
cd reveries
```

2. Serve the files using any static file server:
```bash
# Using Python 3
python3 -m http.server 8080

# Or using Node.js
npx http-server

# Or using PHP
php -S localhost:8080
```

3. Open your browser and navigate to `http://localhost:8080`

### Requirements

- A modern web browser with WebGL support (Chrome, Firefox, Safari, Edge)
- No build process or dependencies required - pure vanilla JavaScript!

## Usage

### Basic Controls

The interface provides intuitive controls for all effect parameters:

- **IMAGE SOFTNESS**: Blur amount applied to the source image
- **TEXTURE DENSITY**: Scale of the displacement texture
- **DEPTH INTENSITY**: Strength of depth-based displacement
- **COLOR STRENGTH**: Intensity of color-based effects
- **EDGE SHARPNESS/DEFINITION**: Controls for hard-edge masking
- **MASK CONTROLS**: Fine-tune masking behavior

### Keyboard Shortcuts

- `d` - Download current frame as PNG
- `p` - Pause/Play animation
- `o` - Reveal original source image
- `f` - Toggle between fit and fill display modes
- `+` - Increase canvas resolution
- `-` - Decrease canvas resolution

### Loading Custom Images

1. Click **UPLOAD SOURCE** to load your image
2. Click **UPLOAD DEPTH** to load a corresponding depth map
3. Adjust parameters to achieve desired effect

**Note**: For best results, use:
- Source images: 2048x2048 pixels
- Depth maps: Grayscale images where white = far, black = near

### Creating Depth Maps

If you don't have depth maps, you can create them using:
- [MiDaS](https://github.com/isl-org/MiDaS) - AI-based depth estimation
- [DepthMapper](https://github.com/prideout/depth-mapper) - Online tool
- Manual creation in Photoshop/GIMP using grayscale gradients

## Project Structure

```
reveries/
├── index.html          # Main HTML file
├── main.js             # Core application logic and controls
├── shaders.js          # WebGL shader programs
├── twgl.min.js         # TWGL library for WebGL helpers
├── tex/                # Sample textures (source + depth pairs)
└── README.md           # This file
```

## Technical Details

### Shader Pipeline

1. **Blit Shader**: Basic texture copying and fitting
2. **Blur Shader**: Gaussian blur implementation
3. **Map Shader**: Generates displacement maps using Simplex noise
4. **Displace Shader**: Applies displacement to create final effect

### Technologies Used

- **WebGL 1.0**: For GPU-accelerated rendering
- **TWGL**: Simplified WebGL utilities
- **Tweakpane**: Parameter control UI
- **Simplex Noise**: Procedural noise generation in shaders

## Browser Compatibility

- Chrome/Edge: ✅ Full support
- Firefox: ✅ Full support
- Safari: ✅ Full support
- Mobile browsers: ⚠️ May have performance limitations

## Performance Notes

- Default resolution: 1024x1024
- Target framerate: 60 FPS
- GPU memory usage: ~50-100MB depending on settings
- For better performance on slower devices, reduce resolution with `-` key

## Presets

The project includes 14 artistic presets:

- **Default**: Balanced, general-purpose settings
- **Soft Dream**: Gentle, ethereal movements
- **Sharp Flow**: High-contrast, defined edges
- **Noisy Warp**: Chaotic, textured displacement
- **Gentle Drift**: Slow, smooth transitions
- **Deep Field**: Strong depth perception
- **Chromatic Veil**: Color-emphasized effects
- **Glass Melt**: Liquid-like distortions
- **Pulse Wave**: Rhythmic, wave-like patterns
- **Nebula**: Cosmic, diffuse appearance
- **Ink Flow**: Fluid, organic movements
- **Granite**: Textured, stone-like quality
- **Silk Motion**: Smooth, fabric-like flow
- **Vivid Storm**: Dynamic, high-energy effects

## Contributing

Contributions are welcome! Please see [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Credits

Created by [Your Name]

### Dependencies

- [TWGL](https://twgljs.org/) - WebGL helper library
- [Tweakpane](https://cocopon.github.io/tweakpane/) - Parameter control UI

## Acknowledgments

- Simplex noise implementation adapted from Stefan Gustavson's work
- Gaussian blur technique based on common shader practices

## Support

If you encounter any issues or have questions:
- Open an issue on [GitHub Issues](https://github.com/yourusername/reveries/issues)
- Check existing issues for solutions

---

Made with ❤️ using WebGL and creative coding
