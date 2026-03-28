<p align="center">
  <img src="og-image.jpg" alt="Internship Cracker — AI in Business Edition" width="100%" />
</p>

<h1 align="center">Internship Cracker</h1>
<h3 align="center">AI in Business Edition &bull; Chapter 1</h3>

<p align="center">
  <strong>An interactive, gamified interview simulation that tests your AI &amp; business acumen through real-world scenarios.</strong>
</p>

<p align="center">
  <a href="https://internship-cracker-deploy.vercel.app">Live Demo</a> &bull;
  <a href="#architecture">Architecture</a> &bull;
  <a href="#game-mechanics">Game Mechanics</a> &bull;
  <a href="#tech-stack">Tech Stack</a>
</p>

---

## Problem Statement

Students and early-career professionals preparing for AI/data/business internships lack a practical, engaging way to test their knowledge under realistic conditions. Traditional flashcards and quizzes don't replicate the pressure, context, or decision-making of an actual interview.

**Internship Cracker** solves this by simulating a high-stakes interview experience — complete with scenario-based consulting rounds, timed knowledge assessments, and real-time scoring — all inside a cinematic, game-like interface.

---

## Game Mechanics

The game is structured as a multi-round interview simulation at a top-tier firm (McKinsey Digital, Deloitte AI, HSBC Innovation Lab, Amazon AWS, PwC Transformation, or Accenture iX — randomly assigned).

### Round 1 — Business Case Simulator (40 pts)
Players are presented with **4 real-world business scenarios** from clients like:
- **UrbanStyle Fashion** — Tackling a 35% return rate crisis with AI-powered product imaging
- **QuickBite Restaurant Chain** — Diagnosing a ratings freefall across 15 locations using sentiment analysis
- **NovaTech Startup** — Scaling content production on a $2K/month budget with AI automation pipelines
- **SwiftLend Finance** — Reducing 14-day loan processing to 36 hours with document AI

Each scenario has **2 decision steps** with 3 tool/strategy choices (best/ok/bad), scored 5/2/0 per step. Players see real-time metric dashboards (Revenue, Satisfaction, Efficiency) that shift based on their choices.

### Round 2 — MCQ Knowledge Test (60 pts)
**12 randomised questions** drawn from a bank of **36 across 6 categories**:
- AI Tools in Business
- Analytics Types & Methods
- ML Basics for Business
- Digital Transformation
- AI Intern Tasks
- Ethics & Bias

Each correct answer scores 5 points. Incorrect answers show the correct answer with an explanation.

### Round 3 — Match the Pairs (Bonus)
Timed drag-and-connect challenge matching AI concepts to their definitions. 30-second timer adds pressure.

### Scoring & Results
- **90-100** — Gold tier, confetti celebration, "AI Business Prodigy"
- **65-89** — Blue tier, strong performance, "Future AI Leader"
- **<65** — Encouragement to retry with specific improvement areas
- Share results via WhatsApp, LinkedIn, Twitter, or clipboard

---

## Architecture

```
internship-cracker/
  index.html          # Single-file application (~95KB)
  internship-cracker-logo.png
  og-image.jpg        # Open Graph social sharing image
```

### Design Decisions

| Decision | Rationale |
|----------|-----------|
| **Single HTML file** | Zero build step, instant deploy, no framework overhead. The entire game — markup, styles, logic, and data — ships as one file. |
| **No external JS dependencies** | Vanilla JavaScript with modern ES6+. No React, no bundler, no node_modules. Reduces attack surface and load time. |
| **CSS custom properties for theming** | All colours, gradients, and spacing use CSS variables (`--bg`, `--blue`, `--gold`, etc.) making the visual system trivially reconfigurable. |
| **Canvas particle system** | Custom-built particle animation layer for the background — performant, lightweight, and adds cinematic depth without a library. |
| **Responsive-first layout** | `clamp()` functions, viewport units, and media queries ensure the game works from 320px mobile to 4K displays. |
| **Typed text animation** | Custom character-by-character typing engine with HTML tag awareness — handles `<span>`, `<em>`, and nested tags without breaking markup. |
| **Randomised question pools** | 36-question bank shuffled per session means high replay value. Players rarely see the same 12 questions twice. |
| **Client-side state machine** | Game flow managed via a `gameState` object with screen transitions — no server roundtrips, no latency, instant feedback. |

### Performance

- **First Contentful Paint**: < 1s (no JS framework boot time)
- **Total Transfer Size**: ~95KB HTML + ~1.2MB logo + ~1.2MB OG image
- **Zero external API calls** during gameplay
- **Works offline** after initial load

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| **Markup** | Semantic HTML5 |
| **Styling** | CSS3 with Custom Properties, Flexbox, Grid, `clamp()`, Keyframe Animations |
| **Logic** | Vanilla ES6+ JavaScript |
| **Rendering** | HTML Canvas 2D (particle system) |
| **Typography** | Google Fonts (Bebas Neue, Rajdhani) |
| **Hosting** | Vercel (static deployment, global CDN) |
| **Social** | Open Graph + Twitter Card meta tags |

---

## Local Development

```bash
# Clone the repository
git clone https://github.com/amiradnanptcl-hue/Internship-Cracker.git

# No install needed — open directly in browser
open index.html

# Or serve locally
npx serve .
```

---

## Deployment

The project is deployed on [Vercel](https://vercel.com) as a static site with zero configuration:

```bash
npx vercel --prod
```

Every push to `main` triggers an automatic production deployment via Vercel's Git integration.

---

## Key Implementation Details

### Typed Text Engine
A custom typewriter function that parses HTML character-by-character while preserving tag integrity. Handles nested tags (`<span class="company">McKinsey</span>`) without rendering raw markup to the user.

### Business Case Simulator
Each scenario is a data-driven object containing client metadata, problem description, baseline metrics, and a decision tree with quantified outcomes. Metric deltas are applied cumulatively, and animated bar charts reflect the impact of each choice in real-time.

### Canvas Particle System
A performant particle animation running on `requestAnimationFrame` — particles are spawned with randomised velocity, size, and colour, creating a dynamic background that responds to viewport resizing without layout reflow.

### Scoring Engine
Composite scoring across three distinct assessment types (case simulation, MCQ, matching) with weighted totals, tier-based grading, and dynamic result card generation.

---

## Roadmap

- [ ] Chapter 2 — Data Science & Analytics Edition
- [ ] Chapter 3 — Product Management Edition
- [ ] Leaderboard with persistent scores
- [ ] Multiplayer mode (compete with friends in real-time)
- [ ] AI-powered adaptive difficulty

---

## License

MIT

---

<p align="center">
  <sub>Built with purpose. Designed to prepare the next generation of AI professionals.</sub>
</p>
