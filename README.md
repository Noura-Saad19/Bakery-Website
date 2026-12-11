# Bakery-Website

**Live:** https://noura-saad19.github.io/Bakery-Website/

A static landing page for a bakery, built from the Engage Bakery theme.

**Stack:** HTML, CSS, Font Awesome (4.7 and 5.15.3), and the Alegreya font from Google Fonts. No JavaScript of its own and no build step.

**What is on the page:**
- `index.html` in the root is only a redirect into `HTML/index.html`, so the repository address opens the site instead of a folder listing.
- Hero with the name "Family Bakery" and a scroll hint.
- `#About` who we are, our location with an embedded map, and our baking story.
- `#Gallery` three baking cards: Superior Breads, Bagels, Cookies.
- Contact information block with address, phone, email and opening hours.
- `#contact` footer with the same details and social icons.

**Files:**

```
index.html                redirect into HTML/
HTML/index.html           the page itself
CSS/all.min.css           Font Awesome 5
CSS/font-awesome.min.css  Font Awesome 4.7
CSS/style.css             the site's own styles
images/                   photos and logos
webfonts/                 the icon font files
```

**Run it locally:**
1. `git clone https://github.com/Noura-Saad19/Bakery-Website.git`
2. `cd Bakery-Website`
3. Start a static server: `python3 -m http.server 8000` (on Windows use `py -m http.server 8000`).
4. Open http://localhost:8000, which redirects to `/HTML/index.html`.
5. Stop the server with Ctrl+C when you are done.

Double-clicking the root `index.html` opens the site too, because the redirect is a relative one. Two parts come from outside: the Alegreya font from Google Fonts and the map iframe, which is loaded over plain `http`, so it shows on `http://localhost` and browsers block it on the `https` live link. Offline, the page still renders, with a fallback font and an empty map box.
