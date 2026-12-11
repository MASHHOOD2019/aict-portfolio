# AICT Portfolio

Personal portfolio website of Mashhood Ali.

Author: Mashhood Ali

A single-page portfolio with a dark space theme: twinkling stars, a waving
alien, a floating astronaut and a small UFO drawn in SVG, around the name
"Mashhood Ali" and the line "Available for Freelance". Below the hero it
has sections for About, Skills, Education, Experience, Certifications,
Work (6 projects) and Contact. The contact form sends a message through
Web3Forms. There are no photos on the page: every visual is inline SVG or
CSS, including the project pictures, which are drawn as simple dashboard,
grid and browser-window illustrations.

Live site: https://MASHHOOD2019.github.io/aict-portfolio

## Screenshots

Real renders of the live site, captured 11 Dec 2026 in headless Chromium
on this VM. The live site returned HTTP 200. One capture quirk, not a
site flaw: the hero name "Ali." uses gradient text, and this headless
Chromium renders that gradient as a hollow blue outline with its black
shadow showing through. The same effect appeared on a minimal test page
with the same CSS in this browser, while a normal desktop browser renders
the gradient solid blue.

![Home page, desktop 1280px](screenshots/aict-portfolio/homepage-1280.png)

![Home page, phone 390px](screenshots/aict-portfolio/homepage-390.png)

## What is real, and what is not

Real: the page is one file, `index.html` (1,238 lines), with all of its
CSS in a `<style>` block in the same file and a small script at the end
that highlights the nav link for the section you are looking at. The
sections listed above are all in the file, with the exact content in the
tables below. The contact form is wired to Web3Forms: on submit it posts
the form to `https://api.web3forms.com/submit`, shows "Message Sent!" on
success, and shows an alert on failure.

Not real, in the sense of what the page claims versus what it proves: the
skill bars (Frontend 95%, Backend 90%, AI & LLMs 92%, Languages 85%,
Databases 88%, DevOps 80%) are numbers typed into the page, not measured
test results. The 6 project cards each link to the same generic GitHub
profile page, `https://github.com/MASHHOOD2019`, not to a repo for that
project, so "View on GitHub" does not take you to the project it sits
under. The contact email shown on the rendered page reads
mashhoodakisahito95@gmail.com, in the contact section and in both mailto
links (5 occurrences in `index.html`). That looks like a typo for
mashhoodalisahito95@gmail.com, so mail sent from the form's success
message and the footer link would go to the wrong address. The
certifications and roles are listed as text on the page; this
README does not verify them. The separate `style.css` file (531 lines) is
not linked from `index.html` - the page uses its own inline styles - so
changing `style.css` alone will not change the site. No performance claim
is made here: the site was run and screenshotted (see Screenshots), but
load time was not measured.

## Sections

| Section | What is on it |
|---|---|
| Home | "Mashhood Ali", "Available for Freelance", alien and astronaut SVG panels, UFO, buttons to View My Work and Get In Touch |
| /01 About | Short intro: builds modern web apps, explores AI tools, tinkers with local LLMs through Ollama; also gaming, photo editing and PC hardware |
| /02 Skills | 6 cards: Frontend, Backend, Databases, AI & LLMs, Languages, DevOps (see below) |
| /03 Education | Bachelor of Software Engineering (BSSE), 2026 - Present, Muhammad Ali Jinnah University (MAJU); courses listed include CS1410 Computer Programming and CS1260 Applications of ICT |
| /04 Experience | Software Engineering Intern, Decode Labs (2026); Software Development Intern, CodeAlpha (2026); AI Trainer / Writer, Mindrift (2026, contract) |
| /05 Certifications | Introduction to Modern AI, Cisco Networking Academy (April 2026); Software Engineering Internship, Decode Labs (2026); Software Development Internship, CodeAlpha (2026); AI Trainer / Writer Profile, Mindrift (2026) |
| /06 Work | 6 projects (see below) |
| /07 Contact | Contact form (name, email, subject, message) via Web3Forms, plus GitHub and LinkedIn links in the footer |

## Skills (as shown on the page)

The bars below are the values written in the page, not measured results.

| Skill | Listed as | Bar shown |
|---|---|---|
| Frontend | HTML5, CSS3, React.js, Next.js, TypeScript, Tailwind CSS | 95% |
| Backend | Node.js, Express.js, Django, FastAPI, REST APIs | 90% |
| Databases | MongoDB, PostgreSQL, MySQL | 88% |
| AI & LLMs | Prompt Engineering, LLM Integration, Ollama, Claude API | 92% |
| Languages | C, C++, Python, JavaScript, TypeScript, Rust | 85% |
| DevOps | Git/GitHub, Docker, Linux | 80% |

## Projects (as shown on the page)

| Project | What the page says it is | Tags on the card |
|---|---|---|
| MAS Elite Drive | Luxury automotive website concept, premium UI for high-end vehicles | Web, UI/UX, Automotive |
| AI PowerPoint Presentation Suite | Presentation-generation tool built with pptxgenjs | JavaScript, pptxgenjs, Automation |
| Snake Game (C++) | Classic Snake game, console-based, from CS1410 coursework | C++, Game Logic, CS1410 |
| GitHub Profile README | Polished GitHub profile README for personal branding | Markdown, GitHub, Branding |
| CS1260 Assignment Series | Assignments for the Applications of ICT course (CS1260) | ICT, CS1260, Coursework |
| Personal Portfolio Website | This very site, built with pure HTML & CSS | HTML/CSS, Portfolio, Design |

## How it works

The page is plain HTML and CSS with a little vanilla JavaScript. No
framework, no build step, no database.

- The star field is three fixed layers (`.stars`, `.stars2`, `.stars3`),
  each made of many small `radial-gradient` dots, twinkling on 4, 5 and
  6-second loops.
- The hero is a 3-column grid: the alien panel on the left, the name and
  intro in the middle, the astronaut panel and UFO on the right. The
  alien panel gently scales and tilts on a 3-second loop, the astronaut
  floats on an 8-second loop, and the UFO drifts on a 6-second loop. All
  three are inline SVG, drawn with strokes and fills, not image files.
- The nav bar is fixed at the top with a blurred dark background. A short
  script at the bottom of the page watches the scroll position and adds
  the `active` class to the nav link for the section in view.
- The About visual is a clipped panel with the initials "MA" in a blue
  gradient. The Skills cards show a bar whose width comes from a `--p`
  value set on each card. The Education and Experience sections are a
  vertical timeline with dated cards and tags.
- The contact form posts to Web3Forms with `fetch`. It disables the
  button and shows "SENDING..." while it waits, then replaces the form
  with "Message Sent!" if the reply says it worked, or restores the button
  and shows an alert if it did not.
- Fonts are Inter and JetBrains Mono, loaded from Google Fonts. The
  colours are near-black (`#050507`) with blue (`#3b82f6`) accents.

## Build and run

There is no build step. The live site was verified on this VM on
11 Dec 2026 (HTTP 200, see Screenshots). The local serve steps below
were not run here, because the live site was captured instead; they are
the repo's own instructions.

```bash
# Serve the folder (any static server works), then open index.html:
python3 -m http.server 8000
# then open http://localhost:8000/index.html
```

Or open `index.html` directly from the folder with a double-click. The
Google Fonts links need internet access; without it the page falls back
to the system sans-serif and monospace fonts. The contact form needs
internet access to reach Web3Forms.

## Requirements

- A modern browser. No JavaScript framework and no Node.js are needed to
  view the site; the only script is the small nav-highlight and
  contact-form code inside `index.html` itself.
- Internet access for Google Fonts and for the Web3Forms contact form.
