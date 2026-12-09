# Felix Nicholas portfolio (v2)

A single-file portfolio site: `index.html` holds all the HTML, CSS and JavaScript. It has no build step and needs no server code.

## What's in it

- **Particle swarm:** a fixed WebGL canvas of about 6,500 marigold and white particles (2,600 on phones). As you scroll, it rebuilds itself into each chapter: Saturn with its ring system (C, B and A rings, Cassini Division, F ring, two moons) in the hero, a galaxy behind the intro, then a modern two-storey villa on a blueprint grid with a pool, solar roof, listing pin and a gold scan line (SuperHouseCom), a payment card inside a renewal ring (billing), a phone (attendance app), stacked websites (templates), `</>` (terminal), an atom (stack) and the glowing elix logo (contact). Particles scatter away from your mouse.
- **Motion:** a loader with a counter, the name rising letter by letter, a scrambled role line, headings that rise word by word, an intro paragraph whose words light up as you scroll, and a tech marquee that speeds up and skews with scroll speed. The process section is pinned and scrolls sideways on desktop.
- **Interaction:** a custom cursor with labels, magnetic buttons, spotlight tiles on the stack, service rows that fill orange and pre-select the matching option in the enquiry form, a live terminal (`help`, `projects`, `open <name>`, `sudo hire felix`; Tab completes), a command menu (Ctrl K / ⌘K or `/`), and a case-study switcher at the bottom of the screen.
- **Fallbacks:** if WebGL or the libraries don't load, the case studies show drawn mock-ups instead and all content stays visible. With "reduce motion" switched on, the loader, cursor, smooth scrolling and animations are all turned off.

## Your photo

`felix.webp` is your portrait, already cropped to a circle. It must stay in the same folder as `index.html`. To swap it, replace the file with another square image of the same name.

## Libraries (loaded from CDNs)

- three.js r128 (cdnjs)
- GSAP 3.12.5 + ScrollTrigger (cdnjs)
- Lenis 1.1.13 smooth scrolling (jsDelivr)
- Fonts: Archivo (expanded), Geist and Geist Mono (Google Fonts)

## Add your email

Find this line near the top of the main `<script>` at the bottom of `index.html`:

```js
const EMAIL='';
```

Put your public email address between the quotes. That one change turns on the email row in Contact, the "Send by email" button, the `email` terminal command and "Copy email address" in the command menu.

## Host it

Any static host works. Upload `index.html` as the site's root page:

- **Netlify**: drag the folder onto app.netlify.com/drop.
- **GitHub Pages**: push the folder to a repo (for example `elix-pixel.github.io`) and turn on Pages for the main branch.
- **Render**: create a Static Site, set no build command, and set the publish directory to `.`.

To preview locally, use **Go Live** in VS Code or run `python3 -m http.server 8000`. You don't need a venv.
