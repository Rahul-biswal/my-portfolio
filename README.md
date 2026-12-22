# Rahul Kumar Biswal — Frontend Developer Portfolio

A terminal-inspired personal portfolio with an interactive Three.js scene, a live CLI shell, and a synthesized sound engine. Built with plain HTML, CSS, and JavaScript — no framework overhead.

**🔗 Live site:** [rahul-biswal.github.io/my-portfolio](https://rahul-biswal.github.io/my-portfolio/)

---

## ✨ Features

- **Boot-sequence intro** — a retro system-boot loader before the page mounts
- **Interactive Three.js hero** — a wireframe 3D object you can tilt and click to pulse, with controls for geometry, wireframe, speed, and colour palette
- **Interactive dev shell** — a working terminal where visitors can type commands (`help` to get started)
- **Contact form** — sends messages straight to my inbox via EmailJS
- **Web Audio SFX** — synthesized UI sounds with an on/off toggle
- **Light/dark mode** toggle, with preferences saved in `localStorage`
- **Responsive and accessible** — semantic markup, keyboard-friendly navigation, fluid layout
- **Sections:** About · Skills (Matrix) · Projects (Archive) · Socials · Terminal/Contact

## 🛠️ Tech Stack

| Area | Tools |
| --- | --- |
| Markup & styling | HTML5, CSS3 (custom design tokens) |
| Logic | JavaScript (ES6+) |
| 3D / Graphics | Three.js, WebGL |
| Audio | Web Audio API |
| Contact form | EmailJS |
| Hosting | GitHub Pages |

## 📁 Project Structure

```
my-portfolio/
├── index.html      # markup, SEO & Open Graph metadata
├── styles.css      # design tokens, layout, dark mode, loader & animations
├── script.js       # Three.js hero, terminal CLI, SFX & contact form
├── og-image.png    # social share preview (1200×630)
├── assets/         # local project preview graphics
└── README.md
```

## 🚀 Getting Started

```bash
# Clone the repository
git clone https://github.com/Rahul-biswal/my-portfolio.git

# Move into the project
cd my-portfolio

# Open index.html in your browser, or serve it locally:
npx serve .
```

No build step or dependencies required.

### EmailJS setup (optional)

To make the contact form work in your own fork, create an [EmailJS](https://www.emailjs.com/) account and replace the placeholder public key, service ID, and template ID in the contact script with your own.

## 📂 Featured Projects

1. **[ProspectMiner AI](https://github.com/Rahul-biswal/ProspectMiner-AI)** ([Live Demo](https://prospect-miner-ai-ashy.vercel.app)) — full-stack prospecting workflow web app built with JavaScript, Tailwind CSS, Node.js/Express, and Python, deployed via Vercel, Render, and Docker
2. **[OpsMind Assistant](https://github.com/Rahul-biswal/InfotactSolution-Group-05)** — policy RAG chatbot built with Next.js App Router, TypeScript, MongoDB Atlas Vector Search, and OpenAI (Infotact Solution internship project)
3. **[This Portfolio](https://github.com/Rahul-biswal/my-portfolio)** — interactive Three.js, Web Audio, and live terminal CLI portfolio hosted on GitHub Pages

## 📬 Contact

- **Email:** rahulbiswal196@gmail.com
- **GitHub:** [@Rahul-biswal](https://github.com/Rahul-biswal)
- **LinkedIn:** [in/rahulkumarbiswal](https://www.linkedin.com/in/rahulkumarbiswal)
- **X / Twitter:** [@Rahulku89844866](https://x.com/Rahulku89844866)
- **Resume:** [View PDF](https://drive.google.com/file/d/1n7d59a4CFpltR-WWjDoX4-RBCaL2yfVU/view?usp=sharing)

Currently open to entry-level frontend roles and internships.

## 📄 License

© Rahul Kumar Biswal. All rights reserved. Feel free to take inspiration, but please don't copy the design or content as-is.
