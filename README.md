<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset=".github/assets/banner-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset=".github/assets/banner-light.svg">
    <img src=".github/assets/banner-dark.svg" width="100%" alt="Portfolio Film: a film strip with one frame per chapter, Start to Contact.">
  </picture>
</p>

A one-page portfolio for Shaik Nayeem Basha, a Java backend engineer in Hyderabad. It plays like a short film: six chapters, each over its own clip of drone footage of the city. It is plain HTML, CSS and JavaScript, with no build step.

[![Live](https://img.shields.io/badge/live-nayeemshaik29.github.io%2Fportfolio--film-FF6B4A?labelColor=1A1530)](https://nayeemshaik29.github.io/portfolio-film)
![HTML](https://img.shields.io/badge/HTML5-1A1530?logo=html5&logoColor=FF6B4A)
![CSS](https://img.shields.io/badge/CSS3-1A1530?logo=css3&logoColor=FFC857)
![JavaScript](https://img.shields.io/badge/JavaScript-1A1530?logo=javascript&logoColor=FFC857)

![Opening chapter: Charminar footage with the name title and intro card](docs/home.jpg)

## How it works

The page is one `index.html`. A small script plays the chapters in order and moves the text with them.

- Six chapters: Start, About, Experience, Projects, Skills, Contact. Each runs 9 to 10 seconds, about 58 seconds in all.
- A clip is fetched only when it is about to be shown, so a visitor does not download all six at once.
- The chapter pauses while someone is reading its card, and the clip keeps looping until they move away.
- If the visitor prefers reduced motion or has data saver on, playback starts paused and shows the poster frame.

```mermaid
flowchart LR
    T["Timer: chapter length"] --> S["show(chapter)"]
    S --> L["Load this clip,<br/>preload the next at 45%"]
    S --> C["Swap the chapter card and title"]
    L --> V["Cross-fade video"]
    R["Reading the card?"] -->|yes| H["Hold the chapter, keep looping"]
    H -.-> T
    R -->|no| T
```

### Controls

| Input | Action |
|---|---|
| Left and right arrow keys | Previous and next chapter |
| Space | Pause or play |
| Escape | Close the chapter menu |
| `?t=25` in the URL | Open the chapter that starts at 25 seconds in |
| `?pause` in the URL | Start paused |

## Footage

Footage is used under the [Pexels license](https://www.pexels.com/license/), trimmed and compressed (8.6 MB for all six clips and posters).

| Chapter | Clip | Creator |
|---|---|---|
| Start | [Charminar](https://www.pexels.com/video/29719767/) | Santhosh Peddi |
| About | [Hussain Sagar](https://www.pexels.com/video/32964644/) | Santhosh Peddi |
| Experience | [Financial District](https://www.pexels.com/video/15612409/) | Kashif Khan |
| Projects | [City traffic at night](https://www.pexels.com/video/30739577/) | Lenskachakkar |
| Skills | [Ambedkar Statue](https://www.pexels.com/video/28721413/) | H K |
| Contact | [Old City and Charminar](https://www.pexels.com/video/29719765/) | Santhosh Peddi |

## Run it locally

```bash
git clone https://github.com/Nayeemshaik29/portfolio-film.git
cd portfolio-film
npx serve .      # or open index.html directly
```

## Project structure

```
index.html        page, styles and script in one file
footage/web/      six .mp4 clips and their poster .jpg files
og.jpg            link preview image
avatar.jpg        profile photo
docs/home.jpg     screenshot used in this README
.nojekyll         tells GitHub Pages to serve the files as they are
```

It is deployed on GitHub Pages. The regular site, built with Astro, is in [portfolio](https://github.com/Nayeemshaik29/portfolio).

## Author

**Shaik Nayeem Basha**, Associate Software Engineer.
[GitHub](https://github.com/Nayeemshaik29) · [LinkedIn](https://www.linkedin.com/in/nayeem-shaik29/)
