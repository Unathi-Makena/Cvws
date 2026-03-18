You are building a complete, production-ready graduation photography website   
called "Cosmic Visuals" — deployable on Netlify with zero additional   
infrastructure. Build this as a single self-contained project with a clear   
folder structure. Output the full file tree, then every file in full — no   
placeholder comments, no skipped sections.  
  
---  
  
## TECH STACK  
  
- Framework: Vanilla HTML/CSS/JS (single page, no build step required)  
- Auth: Client-side admin login. Password read from a Netlify environment   
  variable injected at deploy time, with a hardcoded fallback of   
  "cosmicadmin2025" for local dev.  
- Media Storage: localStorage with base64 encoding for MVP. Include a   
  clearly commented section in code explaining how to swap to   
  Netlify Blobs for production scale.  
- Styling: Pure CSS with custom properties. No Tailwind, no UI kits.  
- Fonts: Load from Google Fonts.   
  Use: "Cormorant Garamond" (weights 300, 400, 600) for headings   
  and "DM Sans" (weights 300, 400, 500) for body text.   
  This pairing should feel like a luxury editorial magazine.  
  
---  
  
## DESIGN LANGUAGE — LIQUID GLASS ON DARK CINEMA  
  
The overarching aesthetic: a cinematic dark photography portfolio where   
UI elements float as translucent Liquid Glass surfaces above rich,   
full-bleed photography backgrounds. Think Apple visionOS meets   
a premium graduation studio — dark, immersive, and premium.  
  
### Core Colour Palette (CSS variables)  
  --bg-deep:       #080808      /* near-black base */  
  --bg-surface:    #111111      /* card/section backgrounds */  
  --text-primary:  #F0EDE8      /* warm off-white */  
  --text-muted:    rgba(240,237,232,0.55)  
  --accent-gold:   #C9A96E      /* muted warm gold */  
  --accent-light:  rgba(201,169,110,0.15)  
  --glass-bg:      rgba(255,255,255,0.08)  
  --glass-border:  rgba(255,255,255,0.14)  
  --glass-blur:    blur(24px) saturate(180%)  
  
### Liquid Glass Implementation  
Apply the Liquid Glass effect to: the navigation bar, all cards (services,   
testimonials), modals (admin login, lightbox controls), floating admin bar,   
form fields, and CTA buttons.  
  
Liquid Glass CSS recipe to use throughout:  
  background: var(--glass-bg);  
  backdrop-filter: var(--glass-blur);  
  -webkit-backdrop-filter: var(--glass-blur);  
  border: 1px solid var(--glass-border);  
  border-radius: 20px; /* adjust per element */  
  box-shadow:   
    0 8px 32px rgba(0,0,0,0.4),  
    inset 0 1px 0 rgba(255,255,255,0.12),  /* top specular highlight */  
    inset 0 -1px 0 rgba(0,0,0,0.2);        /* bottom depth edge */  
  
For pill-shaped elements (nav links, buttons, tags):  
  border-radius: 999px;  
  
For interactive glass elements, add a hover state:  
  background: rgba(255,255,255,0.13);  
  box-shadow:   
    0 12px 40px rgba(0,0,0,0.5),  
    inset 0 1px 0 rgba(255,255,255,0.18);  
  transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);  
  
Legibility rule: Any text sitting on a glass surface must have sufficient   
contrast. Use var(--text-primary) for all headings/body on glass and   
add a subtle text-shadow: 0 1px 3px rgba(0,0,0,0.5) when needed.  
  
### Motion Principles (Apple-style)  
- All transitions: cubic-bezier(0.4, 0, 0.2, 1) — Apple's standard easing  
- Page load: staggered fade-up for each section (animation-delay increments)  
- Scroll-triggered reveals: use IntersectionObserver to add a   
  .visible class that triggers opacity 0→1 + translateY(30px→0)  
- NO bounce, NO elastic, NO over-the-top effects  
- Custom cursor on desktop: a small 8px circle with a 1px gold border   
  that follows the mouse with slight lag (CSS + JS lerp)  
  
---  
  
## SITE STRUCTURE  
  
### NAVIGATION  
- Fixed top, full width, Liquid Glass bar  
- Left: "Cosmic Visuals" wordmark in Cormorant Garamond 400, 18px  
- Centre: nav links — Home · Work · Services · Contact   
  (pill-shaped glass hover state on each)  
- Right: "Book Now" pill CTA button in accent gold border, glass fill  
- On mobile: hamburger → full-screen glass overlay menu   
  (slides down, blurs everything beneath)  
- Nav becomes slightly more opaque on scroll (JS scroll listener)  
  
### 1. HERO SECTION  
- 100vh, zero padding  
- Background: AUTO-PLAYING CAROUSEL of full-bleed images  
  - Transition: smooth crossfade (opacity), 5s per image  
  - Ken Burns effect: each image slowly scales from 1.0 to 1.08 over its   
    duration (CSS animation on .active class)  
  - Images pulled from the admin-managed hero-flagged media pool  
  - Dot indicators: Liquid Glass pill at the bottom centre;   
    active dot is accent gold  
- Foreground: vertically and horizontally centred text overlay  
  - "Cosmic Visuals" in Cormorant Garamond 600, large (clamp 48px–96px)  
  - Tagline below: "Your milestone. Remembered forever."   
    in DM Sans 300, spaced tracking, 16–20px  
  - Two pill CTA buttons in Liquid Glass:   
    "View Our Work" (gold border) and "Book a Session" (gold fill)  
  - Text has a subtle backdrop drop-shadow for legibility over bright photos  
- Thin animated scroll indicator arrow at bottom centre  
  
### 2. STATISTICS BAR (between hero and about)  
- Full-width horizontal strip in Liquid Glass  
- Four stats: "200+ Graduates" · "5★ Reviews" · "3 Years" · "Cape Town"  
- DM Sans 500 numbers in gold, labels in muted text  
- On mobile: 2x2 grid  
  
### 3. ABOUT SECTION  
- Split layout: text left (40%), full-bleed image right (60%) on desktop  
- Image: overflows its column slightly upward (negative margin-top)   
  for visual tension — borrowed from editorial photography sites  
- Text content:   
  Headline: "Crafting your story in light"  
  Body: short brand philosophy paragraph (placeholder text, 3 sentences)  
  A short "Why Cosmic Visuals" list with 3 points (icon + text)  
  A secondary CTA: "Meet the photographer →"  
- On mobile: image first (full width), text below  
  
### 4. PORTFOLIO / GALLERY SECTION  
- Section headline: "Selected Work" in Cormorant Garamond  
- CSS columns masonry layout (column-count: 3 on desktop, 2 on tablet,   
  1 on mobile; column-gap: 12px; images have margin-bottom: 12px)  
- Each image:  
  Hover: scale(1.02) + Liquid Glass overlay with a small expand icon   
  Click: opens LIGHTBOX  
- Lightbox:  
  Full-screen dark overlay (rgba(0,0,0,0.92))  
  Centred image with max-height: 90vh  
  Liquid Glass pill controls: ← · ✕ · →   
  Keyboard: ArrowLeft, ArrowRight, Escape  
  Click outside image to close  
- Images pulled from admin media pool  
  
### 5. SERVICES SECTION  
- Section headline: "What we offer"  
- Three Liquid Glass cards in a responsive 3-col / 1-col grid:  
  Card 1 — "Ceremony Coverage"  
    Icon: a simple SVG (mortarboard outline)  
    Description: placeholder text (2 sentences)  
    "From R2,500" in accent gold  
  Card 2 — "Graduate Portraits"    
    Icon: a simple SVG (camera outline)  
    Description: placeholder text (2 sentences)  
    "From R1,200" in accent gold  
  Card 3 — "Full Day Package"  
    Icon: a simple SVG (star/sparkle outline)  
    Description: placeholder text (2 sentences)  
    "From R4,500" in accent gold  
- Card hover: glass brightens, subtle upward lift (translateY(-6px))  
- Below cards: a prominent "Book Your Session" gold pill CTA   
  centered below the grid  
  
### 6. TESTIMONIALS SECTION  
- Dark background section, slightly lighter than base  
- Section headline: "What our graduates say"  
- Three Liquid Glass quote cards:  
  - Quote text in Cormorant Garamond italic  
  - Name in DM Sans 500  
  - University + graduation year in muted text  
  - A thin gold accent line on the left edge of each card  
- Layout: horizontal row on desktop, stacked on mobile  
  
### 7. CONTACT / BOOKING SECTION  
- Section headline: "Let's capture your moment"  
- Subheading: "Reach out and let's plan your graduation session"  
- Liquid Glass form fields (input, textarea):  
  background: rgba(255,255,255,0.05)  
  border: 1px solid var(--glass-border)  
  border-radius: 12px  
  color: var(--text-primary)  
  Focus state: border changes to accent gold, soft gold glow  
  Fields: Full Name · Email Address · Date of Graduation · Message  
- "Send Message" pill button in accent gold fill  
- On submit: replace form with a success state   
  ("Thank you — we'll be in touch within 24 hours ✦")   
  No backend needed  
- WhatsApp CTA below form:  
  A large Liquid Glass pill button with the WhatsApp green logo SVG icon:  
  "Chat on WhatsApp" → links to https://wa.me/27670497991  
  Include a note: "Usually responds within 1 hour"  
  
### 8. FOOTER  
- Dark, minimal  
- Left: "Cosmic Visuals" + tagline in muted text  
- Centre: nav links (inline, small)  
- Right: Instagram icon link (placeholder href) + WhatsApp icon link   
  linking to https://wa.me/27670497991  
- Bottom bar: copyright line left, "Admin ↗" text link right   
  (very small, muted, opens admin login modal on click)  
- Subtle thin gold divider line above footer  
  
---  
  
## ADMIN SYSTEM  
  
### Login Modal  
- Triggered by "Admin" link in footer  
- Full-screen semi-dark overlay  
- Centred Liquid Glass modal card  
- Password input (type="password") + "Enter" pill button  
- Compare against password from env variable or fallback "cosmicadmin2025"  
- Store auth state in sessionStorage as "cv_admin_authed"  
- On success: close modal, activate admin mode  
- On failure: subtle shake animation on the card, "Incorrect password"   
  message in muted red  
  
### Admin Floating Bar  
Visible only in admin mode. Fixed to top, full width, above the nav.  
Liquid Glass, slightly gold-tinted:  
- Left: "◈ Admin Mode Active" label  
- Centre: "Upload Media" button + "Manage Hero" button  
- Right: "Logout" button  
  
### Upload Media  
- Input accepts jpg/png/webp, multiple files  
- Convert to base64 and store in localStorage under "cv_media" key   
  as a JSON array: [{id, base64, isHero, uploadedAt}]  
- After upload: gallery and carousel re-render immediately  
- Comment in code: "// TODO: Replace localStorage base64 with   
  Netlify Blobs or Cloudinary for production scale"  
  
### Remove Media  
- In admin mode: each gallery image shows a "✕" button (top-right corner,   
  Liquid Glass circle) on hover  
- Click removes item from localStorage array and re-renders gallery  
  
### Hero Carousel Management  
- In admin mode: each gallery image shows a "★" toggle button   
  (top-left corner, Liquid Glass circle) on hover  
- Active hero images show a filled gold star  
- Toggle sets/unsets isHero on the item in localStorage  
  
### Default/Initial Media  
The site must look complete with no uploads. Use these Unsplash URLs   
as pre-loaded defaults. Store them in a DEFAULT_MEDIA constant   
(NOT in localStorage — merge with localStorage media at render time):  
  
  const DEFAULT_MEDIA = [  
    {  
      id: "default-1",  
      src: "https://images.unsplash.com/photo-1627556704302-624286467c65?w=1600",  
      isHero: true  
    },  
    {  
      id: "default-2",  
      src: "https://images.unsplash.com/photo-1523050854058-8df90110c9f1?w=1600",  
      isHero: true  
    },  
    {  
      id: "default-3",  
      src: "https://images.unsplash.com/photo-1541339907198-e08756dedf3f?w=1600",  
      isHero: true  
    },  
    {  
      id: "default-4",  
      src: "https://images.unsplash.com/photo-1580582932707-520aed937b7b?w=1600",  
      isHero: false  
    },  
    {  
      id: "default-5",  
      src: "https://images.unsplash.com/photo-1564981797816-1043664bf78d?w=1600",  
      isHero: false  
    },  
    {  
      id: "default-6",  
      src: "https://images.unsplash.com/photo-1498243691581-b145c3f54a5a?w=1600",  
      isHero: false  
    }  
  ];  
  
Default items cannot be deleted (hide delete button for items with   
id starting with "default-").  
  
---  
  
## NETLIFY DEPLOY FILES  
  
- netlify.toml at root:  
  [build]  
    publish = "."  
  [[headers]]  
    for = "/*"  
    [headers.values]  
      X-Frame-Options = "DENY"  
      X-Content-Type-Options = "nosniff"  
  
- .env.example:  
  ADMIN_PASSWORD=your_secure_password_here  
  
- README.md including:  
  - How to run locally (just open index.html)  
  - How to set ADMIN_PASSWORD in Netlify dashboard  
  - How to upgrade localStorage media to Netlify Blobs  
  - Default admin password for local dev  
  
---  
  
## CODE QUALITY REQUIREMENTS  
  
- Single HTML file (index.html) + single CSS file (style.css) +   
  single JS file (main.js)  
- No inline styles except JS-driven dynamic ones  
- Semantic HTML: header, main, section, footer, nav  
- All interactive elements have aria-labels  
- Images: loading="lazy" on all except hero carousel  
- html { scroll-behavior: smooth }  
- Page title: "Cosmic Visuals | Graduation Photography Cape Town"  
- Favicon: inline SVG ✦ as a data URI in <link rel="icon">  
- CSS: well-commented, organised into clear blocks matching sections  
- JS: well-commented, no jQuery, no libraries except   
  vanilla IntersectionObserver and localStorage APIs  
  
---  
  
## DELIVERABLES  
  
Output in this exact order:  
1. Complete file tree  
2. index.html — full, complete, no omissions  
3. style.css — full, complete, no omissions    
4. main.js — full, complete, no omissions  
5. netlify.toml  
6. .env.example  
7. README.md  
  
Do not truncate. Do not use "// ... rest of code here".   
Every line of every file must be written out in full.  
