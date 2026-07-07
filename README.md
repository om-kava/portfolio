# Premium Dark Glassmorphic Developer Portfolio

A premium, interactive, single-page portfolio website designed and developed for **Om Kava** (AI & Software Developer). Featuring state-of-the-art visual aesthetics, fluid motion mechanics, and full mobile responsiveness.

Live Demo & Codebase: [GitHub Repository](https://github.com/om-kava/portfolio)

---

## 🚀 Key Visual & Technical Features

### 🌌 Glassmorphic UI System
- Semi-transparent container card layers (`rgba(255, 255, 255, 0.03)`) built with high-blur backdrop filters (`backdrop-filter: blur(16px)`).
- Crisp thin visual borders and top-level accent strip reveals (`::before`) animated on cards hover.

### 🎮 Fluid 3D Tilt Interaction
- Custom mouse-tracking JavaScript algorithm calculates cursor angle offsets relative to card dimensions.
- Smoothly tilts project, skill, education, experience, and contact forms on the Y and X axes.

### 🔦 Spotlight Cursor Glow Tracker
- A soft radial gradient mask follows cursor coordinates across the global viewport.
- Dampened spring physics easing keeps spotlight tracking smooth.

### 🏎️ Infinite Skill Marquee Strip
- Horizontal looping ribbon showcasing core languages and technologies with zero-gap CSS translation loops.

### 📱 Responsive Adaptations
- Fully collapsed layout configurations for tablets and mobile devices.
- Centered grid structures, reduced element padding, and automatic email text breaks prevent horizontal scrolling.

### ✉️ Functional Email Forwarding
- Integrated directly with the **EmailJS Browser SDK** to route messages from the contact form directly to the developer's inbox.
- Stateful loading transitions on the submit button (`Sending...` $\rightarrow$ `✓ Message sent!` / `✗ Send failed!`).

---

## 🛠️ Technology Stack & Libraries

- **Markup & Layout**: HTML5 (Semantic Structure)
- **Styling & Theme**: CSS3 (Vanilla Variables, Flexbox Grid, Webkit Prefixes)
- **Scripting & Motion**: Pure Vanilla JavaScript (IntersectionObserver, Parallax, Cursor Tracking)
- **Integrations**: EmailJS SDK (Mail Transport API)
- **Fonts**: Google Fonts (Outfit, Playfair Display)

---

## 📂 Project Structure

```bash
├── index.html     # Main portfolio single-page application
├── profile.png    # High-resolution, upscaled 4K profile portrait
└── README.md      # Documentation details
```

---

## 🔧 Local Customization & Running

1. **Clone the Repository**:
   ```bash
   git clone https://github.com/om-kava/portfolio.git
   cd portfolio
   ```

2. **Run Locally**:
   Simply open the `index.html` file in any standard web browser (Chrome, Firefox, Safari, Edge).

3. **Configure Contact Mail**:
   Open `index.html` and edit the EmailJS initialization parameters:
   - Line 15 (Public Key): Initialize `emailjs.init("YOUR_PUBLIC_KEY")`
   - Line 4453 (Service & Template IDs): Edit `emailjs.sendForm("YOUR_SERVICE_ID", "YOUR_TEMPLATE_ID", this)`

---

## 👤 About the Developer

**Om Kava** is an aspiring AI and software developer actively pursuing a Master of Computer Applications (MCA) at GLS University, Ahmedabad (CGPA: 8.81). 

- **GitHub**: [github.com/om-kava](https://github.com/om-kava)
- **LinkedIn**: [linkedin.com/in/omkava](https://linkedin.com/in/omkava)
- **Email**: [omkava805@gmail.com](mailto:omkava805@gmail.com)
