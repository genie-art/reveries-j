# Contributing to Rêveries

Thank you for your interest in contributing to Rêveries! This document provides guidelines and instructions for contributing to the project.

## Table of Contents

- [Code of Conduct](#code-of-conduct)
- [How Can I Contribute?](#how-can-i-contribute)
- [Development Setup](#development-setup)
- [Coding Standards](#coding-standards)
- [Submitting Changes](#submitting-changes)

## Code of Conduct

This project follows a simple code of conduct:

- Be respectful and inclusive
- Provide constructive feedback
- Focus on what's best for the community
- Show empathy towards others

## How Can I Contribute?

### Reporting Bugs

Before creating bug reports, please check existing issues to avoid duplicates. When creating a bug report, include:

- A clear, descriptive title
- Steps to reproduce the issue
- Expected vs actual behavior
- Screenshots/recordings if applicable
- Browser and OS information
- WebGL renderer info (visible in console)

**Example:**
```
Title: "Blur shader artifacts on Firefox 120"

Steps to reproduce:
1. Open the app in Firefox 120
2. Set IMAGE SOFTNESS to maximum (32)
3. Observe visual artifacts near edges

Expected: Smooth blur like in Chrome
Actual: Banding artifacts appear

Browser: Firefox 120.0
OS: macOS 14.0
GPU: AMD Radeon Pro 5500M
```

### Suggesting Enhancements

Enhancement suggestions are welcome! Please include:

- Clear description of the feature
- Why it would be useful
- Example use cases
- Potential implementation approach (optional)

### Adding New Presets

To contribute new visual presets:

1. Create your preset by adjusting parameters in the UI
2. Note down all parameter values
3. Give it a descriptive, evocative name
4. Submit a PR with the preset added to the `presets` object in [main.js](main.js)

**Example:**
```javascript
"Aurora Borealis": {
    image_blur: 15.0,
    uv_scale: 1.8,
    depth_scale: 2.2,
    rgb_scale: 1.9,
    rgb_mix: 0.85,
    // ... etc
}
```

### Improving Shaders

If you want to modify or improve shaders:

- Test performance on low-end devices
- Ensure WebGL 1.0 compatibility
- Document any new uniforms
- Include before/after comparisons

## Development Setup

### Prerequisites

- A modern web browser with WebGL support
- A local web server (Python, Node.js, PHP, etc.)
- Text editor or IDE

### Getting Started

1. Fork the repository
2. Clone your fork:
   ```bash
   git clone https://github.com/yourusername/reveries.git
   cd reveries
   ```

3. Start a local server:
   ```bash
   python3 -m http.server 8080
   ```

4. Open http://localhost:8080 in your browser

5. Make your changes

6. Test thoroughly across browsers

### Project Structure

```
reveries/
├── index.html       # Main HTML, UI structure
├── main.js          # Application logic, controls, rendering loop
├── shaders.js       # WebGL shaders (vertex, fragment)
├── twgl.min.js      # WebGL helper library (external)
├── tex/             # Sample textures (not tracked in git)
├── README.md        # Project documentation
├── CONTRIBUTING.md  # This file
└── LICENSE          # MIT License
```

### Key Concepts

**Rendering Pipeline:**
1. `map_shader` generates displacement maps from noise
2. `displace_shader` applies displacement to the image
3. `blit_shader` copies final result to screen
4. Feedback loop: output becomes input for next frame

**Framebuffers:**
- `fbos.source` - Original source image
- `fbos.depth` - Depth map
- `fbos.image` - Working buffer (feedback)
- `fbos.map` - Displacement map
- `fbos.displace` - Final displaced result

## Coding Standards

### JavaScript

- Use `const` and `let`, avoid `var`
- Descriptive variable names (not single letters except in loops)
- Comment complex algorithms
- Keep functions focused and small
- Use JSDoc comments for public functions

**Good:**
```javascript
/**
 * Applies gaussian blur to a texture
 * @param {WebGLTexture} texture - Input texture
 * @param {number} blurRadius - Blur radius in pixels
 */
function applyBlur(texture, blurRadius) {
    // Implementation
}
```

**Avoid:**
```javascript
function b(t, r) {  // Unclear names
    // No comments
}
```

### GLSL Shaders

- Use descriptive variable names
- Comment complex math operations
- Optimize for performance (avoid conditionals in inner loops)
- Maintain WebGL 1.0 compatibility

**Good:**
```glsl
// Calculate radial distance for circular gradient
float distance = length(uv - center);
float gradient = smoothstep(innerRadius, outerRadius, distance);
```

### Git Commits

- Use present tense ("Add feature" not "Added feature")
- First line: concise summary (50 chars or less)
- Body: explain what and why, not how
- Reference issues/PRs when applicable

**Example:**
```
Add chromatic aberration preset

Creates a new preset that separates RGB channels using
directional displacement for a glitch-art aesthetic.

Closes #42
```

## Submitting Changes

### Pull Request Process

1. Create a new branch for your changes:
   ```bash
   git checkout -b feature/my-new-feature
   ```

2. Make your changes and commit:
   ```bash
   git add .
   git commit -m "Add my new feature"
   ```

3. Push to your fork:
   ```bash
   git push origin feature/my-new-feature
   ```

4. Open a Pull Request with:
   - Clear title describing the change
   - Description of what changed and why
   - Screenshots/videos for visual changes
   - Test results across browsers

5. Wait for review and address feedback

### Review Criteria

PRs are reviewed for:

- **Functionality**: Does it work as intended?
- **Performance**: No significant performance regression
- **Code Quality**: Readable, maintainable code
- **Compatibility**: Works across major browsers
- **Documentation**: Code is properly commented

## Testing

Before submitting, please test:

- [ ] Chrome/Edge (latest)
- [ ] Firefox (latest)
- [ ] Safari (if possible)
- [ ] Different resolutions (1024x1024, 2048x2048, etc.)
- [ ] All presets still work
- [ ] Upload custom images works
- [ ] Export functionality works
- [ ] Keyboard shortcuts work
- [ ] No console errors

## Questions?

Feel free to:

- Open an issue for discussion
- Ask questions in PR comments
- Check existing issues for similar questions

## Recognition

Contributors will be acknowledged in the README. Significant contributions may be highlighted specifically.

---

Thank you for contributing to Rêveries! Your efforts help make this project better for everyone.
