# NEURAL TERMINAL v4.7.2

A cinematic, high-end interactive cyberpunk terminal built with pure HTML, CSS, and Vanilla JavaScript. Features a full-screen animated Matrix rain effect, living animated hacking logs, and a fully functional fake command prompt with realistic responses.

![Terminal Preview](https://raw.githubusercontent.com/akhilsgdrive-debug/neural-terminal/main/preview.png)  
*(Add a screenshot of your running terminal for best presentation)*

## ✨ Features

### Visual Design
- **Dark cyberpunk aesthetic** with deep blacks, neon green/cyan/magenta accents
- **Soft neon glows** and elegant typography (JetBrains Mono + Space Grotesk)
- **CRT scanlines**, vignette, and subtle screen flicker effects
- **Premium terminal window** with traffic-light indicators and status bar

### Matrix Rain (HTML5 Canvas)
- Full-screen animated digital rain with Katakana, numbers, symbols & binary
- Varying fall speeds + beautiful trailing/fading effect
- Controllable intensity via `matrix` command (`off`, `low`, `med`, `high`)
- Subtle enough not to overpower the terminal content

### Animated Hacking Log
- Continuously updating system logs every ~10 seconds
- Realistic phrases: quantum encryption, neural traffic, satellite links, etc.
- Boot sequence animation on load

### Interactive Fake Terminal
- Real command prompt: `root@neural-net:~$`
- **Command history** with ↑ / ↓ arrow keys
- Click anywhere on the terminal to focus input
- 12+ impressive fake commands with styled output

### Available Commands

| Command              | Description                                      |
|----------------------|--------------------------------------------------|
| `help`               | Show all available commands                      |
| `ls` / `dir`         | List fake filesystem contents                    |
| `whoami`             | Display operator profile                         |
| `status`             | Show beautiful system telemetry (with bars)      |
| `scan`               | Animated network reconnaissance                  |
| `hack [target]`      | Multi-step breach sequence with delays           |
| `deploy [payload]`   | Deploy payload with progress messages            |
| `matrix [level]`     | Change Matrix rain intensity                     |
| `neural-link`        | Establish direct neural interface                |
| `clear`              | Clear terminal output                            |
| `wake up neo`        | **Easter egg** — triggers visual glitch + quotes |
| `version` / `about`  | Show build information                           |
| `glitch`             | Force a visual glitch effect                     |

## 🚀 Getting Started

### Local Development
Simply open `index.html` in any modern browser (Chrome, Firefox, Edge, Safari).

No build step, no dependencies (except Tailwind Play CDN which loads once).

### Deploy to GitHub Pages (Recommended)

1. Push this repository to GitHub
2. Go to **Settings → Pages**
3. Set **Source** to `Deploy from a branch`
4. Select branch `main` and folder `/ (root)`
5. Save — your terminal will be live at:
   `https://akhilsgdrive-debug.github.io/neural-terminal/`

## 🛠 Technical Highlights

- **100% self-contained** single HTML file
- Pure **Vanilla JavaScript** (no frameworks)
- HTML5 Canvas Matrix rain with performance-conscious implementation
- Smooth staggered animations for hacking sequences
- Responsive design that works beautifully on desktop
- Subtle but satisfying micro-interactions and polish

## 🎨 Customization Ideas

- Change the prompt from `root@neural-net` to your own handle
- Add more commands or extend the hack/deploy sequences
- Tweak Matrix colors or add a second canvas layer
- Connect real WebSocket or fake more advanced behaviors

## 📜 License

Built for creative exploration and cinematic demos. Feel free to fork, modify, and use in your own projects.

---

**Crafted with care by Akhil** — Designed to feel like it came straight out of a high-budget sci-fi film.

Enjoy the terminal. And remember...

> Wake up, Neo... the Matrix has you.