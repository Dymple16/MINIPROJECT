# MINIPROJECT
Personal Portfolio Website
A personal portfolio built with plain HTML and CSS only — no frameworks, no JavaScript.

Files
File	What it is
index.html	All the markup: Home, About, Skills, Projects, Achievements, Contact
styles.css	All the styling in one stylesheet
profile-photo.jpg	The portrait shown in the hero
Run it
Just open index.html in a browser. That's it.

CSS concepts used
Flexbox — navigation bar, buttons, skill chips, achievement cards, social pills
Grid — hero layout, skill cards, project cards, contact cards, footer
Positioning — sticky header, timeline dots, the badge on the photo
Hover styling — underline that grows on nav links, cards lifting on hover
Background images & gradients — hero glow, project art panels, gradient text
Typography — Fraunces for headings, Inter for body text (Google Fonts)
Media queries — layout changes at 900px, 820px and 640px
Custom properties — all colours and fonts as variables in :root
The phone menu opens with a CSS-only checkbox trick, so the page needs no JavaScript at all.

Push this to GitHub
git init
git add index.html styles.css profile-photo.jpg README.md
git commit -m "Add personal portfolio website"
git branch -M main
git remote add origin https://github.com/<your-username>/<repo-name>.git
git push -u origin main
