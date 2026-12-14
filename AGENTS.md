# Brief: Camera Drawer landing page

Build the public website for **Camera Drawer**, an iPhone app that's about to launch on the App Store. It's a one-page marketing site plus the small pages App Store Connect needs. It's hosted on GitHub Pages from this repo.

## Hard rules

- **Plain static files.** HTML, CSS and a little vanilla JS. No framework, no build step, no package.json. GitHub Pages serves the repo root as-is (`.nojekyll` is already here).
- **No third-party requests.** No analytics, no trackers, no cookie banner, no font or script CDNs, no embeds. The privacy policy promises that nothing is collected, and the site has to keep that promise too. Self-host any fonts in `assets/fonts/`.
- **No testimonials, reviews, ratings, press quotes or user counts.** The app isn't out yet.
- **No third-party trademark names anywhere:** no camera brands, film brands, console or game brands, and no other apps. The only Apple terms allowed are the ones App Store marketing requires ("iPhone", "iOS", "App Store", "Apple Account"). Use Apple's official "Download on the App Store" badge only when there's a live link. Until then, show a plain "Coming soon to the App Store" line.
- **Only what exists.** Show the three shipped cameras. Wobble 3D is the single preview, clearly marked "Coming soon". Don't invent other cameras or features.
- Accessible and fast: semantic HTML, real alt text, visible focus states, AA contrast, `prefers-reduced-motion` respected, and a layout that works from 320 px wide to desktop. Aim for a total page weight under 1 MB.

## Design direction

The owner didn't like the first draft, which was a generic dark product page with feature cards. Don't reuse it. The app's own look:

- Each camera is drawn as a physical object with its own body, controls and film. The app is opinionated and tactile.
- The core idea is that you can't see your photos until you develop the roll. The site can play with that: anticipation, a darkroom, a contact sheet, film coming out of a drawer.
- Go for something distinctive and crafted, closer to a beautifully made object than to a SaaS template. Make a confident choice and commit to it.
- No app screenshots exist yet. Draw the cameras in CSS/SVG, or leave clearly named slots in `assets/screenshots/` with a TODO comment so real screenshots can drop in later.

## Product facts (use these, don't embellish)

**Tagline:** Film cameras for iPhone. "A drawer full of film cameras."

**Pitch:** Pick a camera, load a roll, and shoot. No preview, no retakes. Your photos wait in the camera until you develop the roll.

**How it works:**
1. Pick a camera from the drawer.
2. Shoot the roll. Each camera has a fixed number of exposures and there's no preview.
3. Develop: crank the rewind and the roll goes to the darkroom.
4. Keep the good ones: browse rolls as contact sheets, then save or share.

Switching cameras keeps every roll exactly where you left it.

**The cameras**

| Camera | Tier | Facts |
|---|---|---|
| HalfFrame | Free | Half-frame camera: two shots in every frame. 12 shots a roll, developed as six side-by-side pairs. High-contrast black-and-white film with grain. Pairs print on a black mat. Flash, rewind crank, darkroom. |
| RetroBoy | Pro | Pocket pixel camera that sees in four shades. Live dithered viewfinder at 128×112. D-pad for brightness and contrast, A to shoot, Start to print. Thermal-printer developing, an album, 5 palettes and swappable borders. 30 photos a cartridge. Exports at 8× so pixels stay crisp. |
| PanFrame | Pro | Panoramic camera. Wide 65×24 frames, shot with the phone held sideways. A lens dial that switches between the iPhone's real cameras (it only offers the ones the phone has). Two films: Pan Chrome 50 (colour) and Pan 400 (B&W). 21 exposures a roll. |

**Coming soon: Wobble 3D (preview only).** A four-lens 3D camera. One press, four points of view, and a print that rocks back and forth while the subject stays still. It comes in a free update and is included with Pro. A looping wobble animation would sell it well (CSS/SVG, no video needed). A reference concept lives in the app repo; ask the owner if you want it.

**Across every camera:** rolls and contact sheets. Instant prints (Pro): each shot prints as you take it. Hardcore Mode (Pro): no developing until the roll is finished.

**Pricing:** no subscription, no ads, no accounts.
- Free, $0: the HalfFrame camera, two roll developments a day, rolls and contact sheets and prints, save and share.
- Camera Drawer Pro, **$4.99 one-time**: RetroBoy and PanFrame, Wobble 3D when it arrives, unlimited developing, instant prints and Hardcore Mode.
- Small print: "One-time in-app purchase. Price in US dollars; the App Store shows your local price before you buy. Restore a previous purchase from Settings in the app."

**Requirements:** iPhone, iOS 18 or later.

## Pages (App Store Connect needs these URLs)

- `/`: the one-pager. Sections: hero, how it works, the three cameras, extras, Wobble 3D preview, pricing, FAQ. Footer links to Support, Privacy and Terms.
- `/support/`: Support URL (required). Must show a contact email.
- `/privacy/`: Privacy Policy URL (required). Use the text below.
- `/terms/`: one line plus a link to Apple's Standard EULA: https://www.apple.com/legal/internet-services/itunes/dev/stdeula/
- A `404.html` that matches the site.
- Favicon, apple-touch-icon, Open Graph and Twitter meta with a 1200×630 share image, `<meta name="description">`, and a `robots.txt`.
- When the app is live, add `<meta name="apple-itunes-app" content="app-id=APP_ID">` to the head. Leave it commented out with a TODO for now.

Use the placeholder `SUPPORT_EMAIL` everywhere an email goes. The owner will replace it. Keep it in one obvious place if you can.

### FAQ

- **Why can't I see my photos right away?** That's the point. Like a film camera, your shots stay in the camera until you develop the roll. If you'd rather see each one as you go, Pro includes instant prints.
- **Where are my photos stored?** On your iPhone, inside the app. Nothing is uploaded. Photos only leave the app when you save them to your photo library or share them yourself.
- **What happens when I use up my free developments?** Keep shooting. The roll stays safe in the camera. Develop it the next day, or unlock Pro for unlimited developing.
- **Is Pro a subscription?** No. It's a single purchase that unlocks everything, including cameras added later.
- **How do I restore Pro on another iPhone?** Settings in the app → Restore Purchase, signed in with the same Apple Account.
- **Which iPhones are supported?** Any iPhone on iOS 18 or later. PanFrame's lens dial offers the cameras your iPhone actually has.

### Support page content

- Email `SUPPORT_EMAIL`. Ask people to include their iPhone model, iOS version and what happened. "We usually reply within two business days."
- Restore a purchase: Settings in the app → Restore Purchase, using the same Apple Account.
- Refunds are handled by Apple at https://reportaproblem.apple.com.

### Privacy policy (keep the substance exactly; wording can be polished)

Effective 14 December 2026. Camera Drawer does not collect, store or share any personal data.

- **What the app collects:** nothing. No accounts, analytics, advertising or tracking. The app makes no network requests of its own, and there are no servers that receive your data.
- **Camera:** used only to take photos while you're using the app. Images are processed on the iPhone.
- **Your photos:** stored on the iPhone inside the app's own storage, and deleted when you delete them in the app or remove the app. If you choose to save a photo, the app asks permission to *add* it to your photo library. It never reads your existing library.
- **Settings:** preferences (such as the selected camera and film) and the daily free-development count are stored on the iPhone only.
- **Purchases:** processed by Apple. We never see payment details. The app checks with the App Store whether Pro is unlocked, and Apple's privacy policy applies to that check.
- **Children:** no personal data is collected from anyone, including children.
- **Changes:** a new version will be posted here with a new effective date.
- **Contact:** SUPPORT_EMAIL.
- **This website:** no cookies, analytics or third-party requests. GitHub Pages hosts it, and GitHub may keep standard server logs.

## Done when

- `index.html`, `support/index.html`, `privacy/index.html`, `terms/index.html` and `404.html` exist, all sharing one stylesheet.
- The pages work when opened locally and when served from `https://<user>.github.io/<repo>/`. Use relative links only, never a leading `/`, because the site is served from a subpath.
- No network requests go to any host other than the site's own (check the browser's network tab).
- It looks deliberate at 375 px and 1440 px wide.
