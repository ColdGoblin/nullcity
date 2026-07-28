# NULL/CITY — מפרט נכסים גרפיים (Assets)

איך זה עובד: מייצרים את התמונות (למשל עם GPT), מייצאים אותן ל־WebP ושומרים בתיקייה `assets/`
בשמות הקבצים המדויקים שלמטה. אובייקט `ART` בראש `index.html` כבר מחובר אליהן. אם קובץ חסר,
המשחק חוזר אוטומטית לציור המובנה.

---

## בלוק סגנון משותף (להדביק בתחילת כל פרומפט)

> **STYLE BLOCK — paste this before every prompt:**
>
> Premium cyberpunk visual novel art, cinematic lighting, dark near-black background (#050208),
> neon purple (#a855f7) and neon cyan (#22d3ee) as the only dominant accent colors, subtle pink (#f472b6)
> highlights, volumetric glow, light haze, clean modern AAA-game UI aesthetic, high detail, no text,
> no watermarks, no logos. Consistent art style across a series.

---

## א. אווטארים (פורטרטים) — 6 קבצים

**מפרט טכני:** ריבוע 1024×1024, מקור PNG ולאחר מכן ייצוא WebP איכות 86, הדמות מהחזה ומעלה,
מביטה קדימה או ¾ פרופיל, תאורת ניאון מהצד. הפורטרט מוצג במשחק בגודל קטן (96px) — פנים ברורות וקריאות.

### 1. `av_idan.webp` — עידן (השחקן)
> [STYLE BLOCK] + Portrait bust of an Israeli man in his late 30s, tech consultant, short dark hair
> under a purple-tinted hood, few days of stubble, tired-but-sharp ironic eyes, slight smirk,
> dark utility jacket with subtle cyan circuit lines, cyan neon rim light from the left,
> purple glow from the right. Grounded, likeable, "the only competent person in the room" energy.

### 2. `av_liza.webp` — L1ZA (ליזה)
> [STYLE BLOCK] + Portrait bust of a young woman systems operator, chin-length cyan/teal bob haircut,
> practical dark hoodie, gaming headset with glowing purple mic boom, energetic warm smile with
> exhausted eyes (awake for 30 hours and still winning), holding-it-all-together confidence,
> cyan neon key light, floating holographic alert windows reflected in her eyes.

### 3. `av_ariel.webp` — אריאל (הארכיטקט)
> [STYLE BLOCK] + Portrait bust of a calm man in his early 60s, silver-grey short hair and trimmed beard,
> thin rectangular smart-glasses with a faint cyan HUD reflection, grey high-collar coat,
> unreadable diplomatic quarter-smile, knows-more-than-he-says presence, soft purple back light,
> city bokeh lights behind him.

### 4. `av_moked.webp` — מוקד-7 (בוט התמיכה)
> [STYLE BLOCK] + Friendly-but-glitchy retro support robot head on a small screen-face, rounded square
> CRT-style monitor head with two glowing cyan circle eyes and a pink smile made of pixels,
> one antenna with a small cyan bulb, visible scanline glitches and slight chromatic aberration,
> purple chassis, endearing and slightly unsettling, like a helpdesk mascot that saw too much.

### 5. `av_dimitri.webp` — דימיטרי (ה-Black ICE)
> [STYLE BLOCK] + Abstract digital guardian entity made of black crystalline ice shards and code,
> tall angular obsidian-glass humanoid head, sharp geometric facets, two horizontal glowing
> ice-blue (#60a5fa) eye-slits, faint blue frost particles and data-fragments orbiting it,
> cold imposing sentinel presence, frozen authority, deep blue rim light on black. No face details
> beyond the glowing slits.

### 6. `av_sys.webp` — מערכת / אזהרה (אופציונלי)
> [STYLE BLOCK] + Minimal warning glyph: red neon triangle with exclamation mark, hazard-tape motif,
> floating holographic projection with glitch distortion, dark background.

---

## ב. רקעים (מסכים) — 9 קבצים

**מפרט טכני:** 1920×1080, מקור JPG/PNG ולאחר מכן ייצוא WebP איכות 80. הרקע מוצג בשקיפות ~35% מאחורי ממשק זכוכית — עדיף קומפוזיציה
רחבה ואפלה, בלי פרטים קטנים חשובים במרכז, בלי דמויות (הדמויות מגיעות מהפורטרטים).

### 1. `bg_title.webp` — מסך פתיחה
> [STYLE BLOCK] + Ultra-wide cyberpunk megacity skyline at night seen from a rooftop, Tel-Aviv-inspired
> coastal city with massive holographic billboards in purple and cyan, one giant glitching hologram
> of a human silhouette dissolving into pixels above the skyline, rain haze, lens flares, sea in the distance.

### 2. `bg_city.webp` — פרולוג / רובע 9
> [STYLE BLOCK] + Narrow neon street in a poor district at dawn, laundry lines between buildings mixed
> with fiber-optic cables, falafel stand with neon sign next to a broken identity-scan turnstile,
> citizens queuing at a glowing kiosk that displays a large red NULL glyph, wet asphalt reflections.

### 3. `bg_exchange.webp` — ה-Exchange (העמדה של ליזה)
> [STYLE BLOCK] + Underground server cathedral, endless rows of humming server racks with purple and cyan
> status LEDs, thick cable bundles hanging like vines, one messy operator desk with six mismatched
> monitors glowing in the distance, cold industrial fog at floor level, dramatic depth.

### 4. `bg_workshop.webp` — החדר האחורי (פאזל האיסוף)
> [STYLE BLOCK] + Cluttered back room of a server facility, shelves with labeled junk boxes, pile of dead
> UPS units, old maintenance jacket on a hook, workbench with soldering tools and tape rolls,
> one tall ancient mainframe cabinet standing dark and unpowered in the corner, single hanging bulb
> plus faint cyan emergency lighting.

### 5. `bg_node.webp` — צומת ה-LEGACY (פאזל הסיגילים)
> [STYLE BLOCK] + Extreme close-up of an ancient mainframe terminal awakening, CRT screen displaying a
> circular lock interface made of glowing geometric sigils (triangle, circle, diamond, hexagon) in
> different neon colors, dust particles in the screen glow, amber card-reader light blinking.

### 6. `bg_archive.webp` — ארכיון מרידיאן (חקירה + חידות דימיטרי)
> [STYLE BLOCK] + Vast dark digital archive visualized as an infinite library of glowing data monoliths,
> holographic file cabinets stretching into blackness, faint blue frost creeping over the nearest
> monoliths (the Black ICE presence), cold blue-purple palette, sense of being watched.

### 7. `bg_door.webp` — דלת השירות (מנעול הגליפים)
> [STYLE BLOCK] + Massive reinforced steel service door in an abandoned brutalist campus stairwell,
> door engraved with a glowing circular seal of four glyph slots, purple emergency lighting,
> peeling hazard stripes, eleven floors of dead escalators fading into darkness behind.

### 8. `bg_roof.webp` — הגג (אריאל)
> [STYLE BLOCK] + Windswept rooftop of an old brutalist building at night, rusted satellite dishes,
> grey-coated man silhouette (small, back to camera, optional) watching a glitching city skyline where
> entire districts flicker on and off, distant survey drone with a red scan beam, dramatic clouds.

### 9. `bg_boardroom.webp` — סיום ג'
> [STYLE BLOCK] + Corporate boardroom on the 90th floor at 4AM, long obsidian table reflecting city
> lights, floor-to-ceiling windows over the neon city, one chair turned toward the window,
> holographic financial charts collapsing in red, cold expensive emptiness.

---

## ג. טבלת חיבור מהירה

| קובץ | משתנה ב-ART | מופיע ב… |
|---|---|---|
| av_idan.webp | portraits.idan | פורטרט השחקן |
| av_liza.webp | portraits.liza | כל סצנות ליזה + הסדנה |
| av_ariel.webp | portraits.ariel | סצנות הגג |
| av_moked.webp | portraits.moked | פתיחה, הסקה, אפילוג |
| av_dimitri.webp | portraits.dimitri | סצנות הקרח + החידות |
| bg_title.webp | backgrounds.title | מסך פתיחה |
| bg_city.webp | backgrounds.city | פרולוג + אפילוג |
| bg_exchange.webp | backgrounds.exchange | סצנות ליזה |
| bg_workshop.webp | backgrounds.workshop | פאזל הסדנה |
| bg_node.webp | backgrounds.node | פאזל הסיגילים |
| bg_archive.webp | backgrounds.archive | חקירה + חידות |
| bg_door.webp | backgrounds.door | מנעול הגליפים |
| bg_roof.webp | backgrounds.roof | סצנות אריאל |

**טיפ לעקביות:** צרו קודם את אווטאר אחד שאתם מרוצים ממנו, ואז בכל פרומפט הבא הוסיפו
"same art style, same rendering technique, same lighting scheme as the previous portrait"
(או צרפו את התמונה כרפרנס אם הכלי תומך בזה).
