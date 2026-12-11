# Bakery-Website

**Live:** https://noura-saad19.github.io/Bakery-Website/

A static landing page for a bakery, built from the Engage Bakery theme.

The page has a hero, an about section, an offer, a gallery, a blog teaser and a contact block, with a fixed navigation that scrolls between them.

**Stack:** HTML, CSS, Font Awesome. No JavaScript framework and no build step.

**Run it locally:**

```bash
cd Bakery-Website
python3 -m http.server 8000
```

Then open http://localhost:8000. The root `index.html` redirects into `HTML/index.html`, which is where the page actually lives; the redirect exists so the repository URL opens the site instead of a directory listing.
