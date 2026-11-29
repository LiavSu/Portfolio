# Liav Sulimani — Portfolio

A single-page personal site for Liav Sulimani. It is bilingual, Hebrew and English, and presents automation work for a student role in automation, AI, or product.

The site is live: <https://portfolio-eight-eta-mb6gm0vtxd.vercel.app/>

## What it is

One static page, with no build step and no dependencies. A language toggle switches the text between Hebrew and English. In Hebrew, the page direction is right to left.

## What it shows

- **Hero.** An opening line about automation tools for operations, naming a 12-camera laser-tag highlights system and the Bowling 7 shift-scheduling tool. From the hero you can go to the work, download the CV as a PDF, or open the public GitHub profile.
- **About.** The build times listed on the page, and team management. The counts on the page: 3 systems in use, 3 personal tools, 1 in development, about 3,000 players a month at the venue (about 250 groups), and a team of 20.
- **Work.**
  - **Systems in use:** automated laser-tag highlights, shift scheduling for Bowling 7, and SMS arrival confirmation for Laser City in Beer Sheva.
  - **Personal tools:** StockTalk, VoicePlan, and Chad Trading.
  - **In development, pending approval:** Pivotly.
- **Skills.** Tools and languages, with a GitHub link beside them.
- **Contact.** A line about looking for a student role, the CV download, and a GitHub link. The download link is also in the footer.

## How it is built

The repository is a static site:

- HTML, CSS, and JavaScript live in `index.html`. There is no framework and no package manager.
- Images, videos, and the CV file are in `assets`.
- The site is published on Vercel. The repository has no separate deploy config file.

## View it

[Open the site](https://portfolio-eight-eta-mb6gm0vtxd.vercel.app/)

## Run locally

Clone the repository, then either:

1. Open `index.html` in a browser.
2. From the repository folder, run a static server, for example `python3 -m http.server`, and open `http://localhost:8000`.

The local server is the easier way to load videos and files from relative paths.

## File structure

```text
index.html                   the whole site: markup, styles, and script
assets/Liav_Sulimani_CV.pdf  CV download
assets/                      images and videos for the work
README.md                    this file
```
