<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/hero-dark.svg">
  <img src="docs/hero-light.svg" alt="Portfolio: My earlier personal portfolio site, with a 3D scene, dark mode and a working contact form." width="100%">
</picture>

<p align="center">
  <a href="https://my-portfolio-zalbo-gj.vercel.app"><img src="https://img.shields.io/badge/▶_Open_live_demo-8b7cf6?style=for-the-badge" alt="Open live demo"></a>
  <a href="#-quick-start"><img src="https://img.shields.io/badge/Quick_start-30363d?style=for-the-badge" alt="Quick start"></a>
  <br>
  <img src="https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB" alt="React"> <img src="https://img.shields.io/badge/Three.js-000000?style=flat-square&logo=threedotjs&logoColor=white" alt="Three.js"> <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black" alt="JavaScript">
</p>

<table>
  <tr>
    <td width="50%" valign="top">🧱&nbsp; Hero section with intro and social links</td>
    <td width="50%" valign="top">🎠&nbsp; Services, projects and testimonials sections (Swiper carousel)</td>
  </tr>
  <tr>
    <td width="50%" valign="top">🧊&nbsp; 3D elements with React Three Fiber and Drei</td>
    <td width="50%" valign="top">🌗&nbsp; Light and dark mode toggle</td>
  </tr>
  <tr>
    <td width="50%" valign="top">✉️&nbsp; Contact form that sends e-mail with EmailJS and shows toast messages</td>
    <td width="50%" valign="top">🧱&nbsp; Smooth scrolling between sections</td>
  </tr>
</table>

<h3 align="center">📸 Screens</h3>

<table>
  <tr>
    <td width="50%" align="center" valign="top"><a href="docs/screens/01-intro.jpg"><img src="docs/screens/01-intro.jpg" alt="Intro: Hero with social links"></a><br><b>Intro</b><br><sub>Hero with social links</sub></td>
    <td width="50%" align="center" valign="top"><a href="docs/screens/02-services.jpg"><img src="docs/screens/02-services.jpg" alt="Services: Front-end, back-end and mobile"></a><br><b>Services</b><br><sub>Front-end, back-end and mobile</sub></td>
  </tr>
  <tr>
    <td width="50%" align="center" valign="top"><a href="docs/screens/03-projects.jpg"><img src="docs/screens/03-projects.jpg" alt="Projects: Recent work with write-ups"></a><br><b>Projects</b><br><sub>Recent work with write-ups</sub></td>
    <td width="50%" align="center" valign="top"><a href="docs/screens/04-testimonials-and-contact.jpg"><img src="docs/screens/04-testimonials-and-contact.jpg" alt="Testimonials and contact: Carousel and EmailJS form"></a><br><b>Testimonials and contact</b><br><sub>Carousel and EmailJS form</sub></td>
  </tr>
</table>

<details>
<summary><b>🧭 How it works</b></summary>

```mermaid
flowchart LR
  V([Visitor]) --> R[React SPA]
  R --> T[Three.js scene<br/>React Three Fiber]
  R -->|contact form| E[EmailJS]
```

</details>

<a id="-quick-start"></a>

<details>
<summary><b>🚀 Quick start</b></summary>

```bash
git clone https://github.com/Zalbo-GJ/My-Portfolio.git
cd My-Portfolio
npm install
npm start
```

</details>

<details>
<summary><b>🧰 Tech stack</b></summary>

| Layer | Tools |
| --- | --- |
| UI | React 18, React Router, React Icons |
| 3D | Three.js, React Three Fiber, Drei |
| Extras | EmailJS, React Toastify, Swiper, React Scroll |

</details>

<p align="right"><sub>Made by <a href="https://github.com/Zalbo-GJ">Zalbo</a> · more projects on my profile</sub></p>
