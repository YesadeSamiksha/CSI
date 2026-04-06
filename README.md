# AccessAI - Accessible Shopping Experience

A futuristic web application focused on accessibility for color blind users and users with motor disabilities. Features an interactive 3D Ballpit background and comprehensive accessibility tools.

![AccessAI](https://img.shields.io/badge/Accessibility-First-00d4ff)
![Voice Control](https://img.shields.io/badge/Voice-Control-b347ff)
![AI Powered](https://img.shields.io/badge/AI-Powered-ff47b3)
![Three.js](https://img.shields.io/badge/Three.js-Ballpit-47ff8a)

## 🌟 Features

### 🎨 Color Blind Accessibility
- **Deuteranopia Mode** - Optimized for red-green color blindness
- **Protanopia Mode** - Adjusted for red color blindness  
- **Tritanopia Mode** - Enhanced for blue-yellow color blindness
- **High Contrast Mode** - Increased visibility for all users

### 🎤 Voice Navigation
Control the entire site hands-free using voice commands:
- "Scroll up" / "Scroll down"
- "Go to home" / "Go to shop" / "Go to features"
- "Open cart" / "Open assistant"
- "Find blue shirts" / "Show me dresses"

### 🤖 AI Assistant
- Type or speak questions
- Find products by color or category
- Get accessibility feature explanations
- Navigate with intelligent suggestions

### 🛍️ Shopping Features
- **Color Identification** - Each product displays its exact color name
- **Audio Descriptions** - Click speaker icon to hear color descriptions
- **Pattern Information** - Products show solid, striped, floral, etc.
- **High Contrast Labels** - Color names are always readable

### ♿ Motor Accessibility
- Large touch targets (48px minimum)
- Keyboard navigation support
- Voice-activated controls
- Smart element highlighting

### ✨ 3D Ballpit Background
- Interactive Three.js animated background
- Colorful floating spheres with physics
- Mouse/touch responsive
- Automatically disabled for users who prefer reduced motion

### 🔊 Screen Reader Support
- Full ARIA labeling throughout
- Live region announcements
- Section change notifications
- Skip to content link
- Keyboard shortcuts (Alt+H for help)

## 🚀 Getting Started

Simply open `index.html` in a modern web browser (Chrome recommended for best voice support).

```bash
# Clone the repository
git clone https://github.com/YesadeSamiksha/CSI.git

# Open in browser
start index.html
```

## ⌨️ Keyboard Shortcuts

| Shortcut | Action |
|----------|--------|
| `Alt + H` | Hear keyboard shortcuts help |
| `Alt + V` | Toggle voice recognition |
| `Alt + A` | Open accessibility panel |
| `Tab` | Navigate between elements |
| `Enter` | Activate focused element |
| `Escape` | Close open panels |

## 🎯 Voice Commands Reference

| Command | Action |
|---------|--------|
| "Scroll up/down" | Scrolls the page |
| "Go to [section]" | Navigates to home, shop, features, or about |
| "Open cart" | Shows cart contents |
| "Open assistant" | Opens AI chat |
| "Find [color] items" | Searches products by color |
| "Show me [category]" | Filters by shirts, pants, dresses, jackets |
| "What color is this" | Gets color identification help |

## 🛠️ Tech Stack

- **HTML5** - Semantic markup with ARIA labels
- **Tailwind CSS** - Via CDN for styling
- **JavaScript** - Vanilla JS for all functionality
- **Three.js** - 3D Ballpit background animation
- **Web Speech API** - Voice recognition and synthesis
- **SVG Filters** - Color blindness simulation

## 📱 Browser Support

- Chrome (Recommended) - Full voice support
- Firefox - Limited voice support
- Safari - Basic support
- Edge - Full support

## ♿ Accessibility Standards

This project follows:
- WCAG 2.1 Guidelines (Level AA)
- WAI-ARIA Best Practices
- Focus visible states
- Screen reader compatibility
- Reduced motion preferences respected
- Skip navigation links
- Live region announcements

## 🎨 Color Identification System

Each product includes:
1. **Visual color swatch** with hex code
2. **Color name label** with contrast-safe text
3. **Detailed description** comparing to familiar objects
4. **Audio playback** of color information

## 🌐 Accessibility Features for Blind Users

- **Screen Reader Announcements**: All interactions are announced
- **Section Navigation**: Automatic announcements when scrolling to new sections
- **Product Descriptions**: Full audio descriptions of colors and products
- **AI Assistant**: Conversational interface for finding products
- **Welcome Message**: Orientation message on page load
- **Semantic HTML**: Proper heading hierarchy and landmarks

## 📄 License

MIT License - Feel free to use and modify!

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

---

Built with ❤️ for accessibility