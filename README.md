# Portfolio Film 🎬

<p align="center"><img src="docs/banner.svg" width="100%" alt="Portfolio Film banner"/></p>

> A cinematic one-page portfolio for **Shaik Nayeem Basha**, Java backend engineer, told chapter by chapter over drone footage of Hyderabad.

[![Live](https://img.shields.io/badge/live-nayeemshaik29.github.io%2Fportfolio--film-F28C28)](https://nayeemshaik29.github.io/portfolio-film)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![No build](https://img.shields.io/badge/build%20step-none-success)

Plain HTML, CSS and JavaScript. No framework, no bundler: scroll through six chapters, each with its own full-screen clip.

## 📸 Preview

<p align="center"><img src="docs/home.jpg" width="100%" alt="Portfolio Film opening chapter: Charminar drone footage with the name title and intro card"/></p>
<p align="center"><sub>Opening chapter. Scroll or use the menu to move through About, Experience, Projects, Skills and Contact.</sub></p>

## 🎞️ Chapters and footage

Footage is used under the [Pexels license](https://www.pexels.com/license/), trimmed and compressed.

| Chapter | Clip | Creator |
|---|---|---|
| Opening | [Charminar](https://www.pexels.com/video/29719767/) | Santhosh Peddi |
| About | [Hussain Sagar](https://www.pexels.com/video/32964644/) | Santhosh Peddi |
| Experience | [Financial District](https://www.pexels.com/video/15612409/) | Kashif Khan |
| Projects | [City traffic at night](https://www.pexels.com/video/30739577/) | Lenskachakkar |
| Skills | [Ambedkar Statue](https://www.pexels.com/video/28721413/) | H K |
| Contact | [Old City and Charminar](https://www.pexels.com/video/29719765/) | Santhosh Peddi |

## 🏗️ How it works

```mermaid
flowchart LR
    S["Scroll position"] --> CH["Active chapter"]
    CH --> V["Swap background video<br/>footage/web/*.mp4"]
    CH --> T["Reveal chapter text"]
    V --> P["Poster .jpg shown while loading"]
```

## 🚀 Run

```bash
git clone https://github.com/Nayeemshaik29/portfolio-film.git
cd portfolio-film && npx serve .      # or open index.html
```

Deployed on GitHub Pages. See also the regular site: [portfolio](https://github.com/Nayeemshaik29/portfolio).

---

<p align="center">Built by <a href="https://github.com/Nayeemshaik29"><b>Shaik Nayeem Basha</b></a> · <a href="https://nayeem-shaik.vercel.app">Portfolio</a></p>
