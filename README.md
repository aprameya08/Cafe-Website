# The Brew Theory ☕

**An interactive café website and sensory coffee experience**  
UPES · Designing a Café with AI · School of Computer Science · *The Café Website*

The Brew Theory is a fictional specialty café concept that combines a visual coffeehouse experience with hands-on brewing experiments, personalized coffee-and-pastry pairings, an artisan menu, ambient soundscapes, and a 3D café guide. The website is built as a front-end project for exploring how thoughtful design and AI-assisted development can work together.

## Explore the website

| Section | What visitors can do |
| --- | --- |
| **Home** | Discover the café concept through a cinematic, animated landing page. |
| **Pour-Over Lab** | Change bean origin, water temperature, and grind; run an interactive extraction simulation. |
| **Flavor Alchemy** | Move a 2D flavor selector or choose a mood preset to receive a coffee-and-pastry pairing. |
| **Ask the Barista** | Chat in plain language and get a menu-grounded drink-and-bake pairing, with one-tap add to tray. Uses a live LLM when the proxy is configured; otherwise a labelled offline keyword matcher. |
| **Artisan Menu** | Browse coffee, tea, and bakery items, filter/search offerings, inspect details, and add items to a tray. |
| **Atmosphere** | Explore themed café spaces and their seating presentation. |
| **Floating Sound Player** | Turn on rain, vinyl crackle, or a warm synthesized soundscape; adjust volume. |
| **3D Café Guide** | Meet a floating barista character and open section-specific guidance. |
| **Tasting Tray & Checkout** | Adjust selected items and explore a front-end checkout interface. |

## Technology

- **HTML5, CSS3, JavaScript** — site layout, styling, interactions, and client-side logic.
- **Three.js** — browser-based rendering of the textured `.glb` barista model (loaded from a CDN).
- **Web Audio API** — generated ambient audio layers.
- **GLB and WebP assets** — 3D character and menu imagery.
- **GitHub Pages** — static-site deployment option.

This is a static front-end application. It does not include a production backend, payment processor, or real-time seating database.

## Run locally

1. Download and extract the project ZIP.
2. Keep `index.html` beside the `assets/` folder.
3. Serve the folder using a local HTTP server. For example, with Python installed:

   ```bash
   python -m http.server 8000
   ```

4. Visit `http://localhost:8000/` in your browser.

A modern browser and internet connection are recommended. Three.js is loaded from jsDelivr; opening `index.html` using `file://` can prevent 3D assets or modules from loading properly.

## Publish on GitHub Pages

1. Create a public GitHub repository.
2. Upload **the contents** of this project folder, including `index.html` and the complete `assets/` directory, to the repository root.
3. Go to **Settings → Pages** and choose **Deploy from a branch**, `main`, `/ (root)`.
4. Wait for GitHub Pages to publish your site.

Expected structure:

```text
The_Brew_Theory_Final/
├── index.html
├── README.md
└── assets/
    ├── barista-3d.glb
    ├── menu/
    │   └── [bundled product images]
    └── [other visual assets]
```

## Enabling the live AI barista

The "Ask the Barista" chat needs a small proxy so no API key is exposed in the page.

1. Deploy `server/worker.js` as a Cloudflare Worker and add your key with `wrangler secret put ANTHROPIC_API_KEY`.
2. In `index.html`, add `<script>window.BREW_AI_ENDPOINT = "https://YOUR-WORKER-URL";</script>` just before the `ai-barista-js` script.
3. The chat header then shows **Live AI · connected**. Without this step it shows **Offline mode**, which is plain keyword matching and not AI, so do not present it as the AI feature.

## Important project notes

- **Concept data:** Menu prices, seat counts, café location, and operational claims are part of the fictional café concept; they are not verified live business data.
- **Checkout:** Payment-related screens are for interface demonstration only. No real UPI transfer or payment confirmation is performed. Do not enter actual financial credentials.
- **Recommendations:** The Flavor Matrix uses predefined menu data and client-side selection logic. It is not a live AI inference service.
- **AI requirement:** The live AI barista satisfies this only once the proxy above is deployed and tested. The course brief requires a working demonstration with a genuine AI function. AI-assisted development and AI-generated assets alone may not meet that criterion. A live AI-powered capability should be implemented and tested before presenting the project as fully meeting this requirement.
- **Visual assets:** Some menu visuals are AI-generated photorealistic illustrations, not photographs of real café products. The 3D barista is an AI-assisted asset.
- **Accessibility/performance:** Animations, audio, and WebGL can behave differently across browsers and devices; test on the machine used for the presentation.

## Testing checklist

- [ ] Home page loads with no missing images or empty sections.
- [ ] Navigation scrolls to the correct section.
- [ ] Pour-Over Lab controls update the simulation.
- [ ] Flavor Matrix updates its recommendation.
- [ ] Menu search, filters, and item cards work.
- [ ] Tasting Tray quantities and totals update.
- [ ] Checkout makes no real payment or misleading financial claim.
- [ ] Floating sound player opens, plays, pauses, and adjusts volume.
- [ ] 3D guide loads, changes position on scroll, and opens its panel.
- [ ] Mobile layout is usable and no controls overlap.
- [ ] Published GitHub Pages version loads its assets correctly.

## AI use and human decisions

AI was used as an assistant during ideation, visual generation, coding, and iteration. The website went through multiple revisions based on direct visual feedback, including replacing unrelated menu photos, reconsidering the cursor-following barista, and moving audio controls away from the Atmosphere section. These are examples of human-directed changes, not evidence that all features have been formally validated.

See [`AI_INTEGRITY_LOG.md`](AI_INTEGRITY_LOG.md) for the required course log template. Fill it in with actual tool use, dates, verification, and decisions before submission.

## Scope

This is a **university concept prototype**, not an operating café or commercial payment application. It is intended for a classroom demonstration of interface design, creative problem solving, and critical evaluation of AI-assisted work.
