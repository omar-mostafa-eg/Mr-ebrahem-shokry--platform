<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
    <img src="assets/header-light.svg" width="100%" alt="Mr. Ibrahim Shokry — the teaching platform, built by Omar Mostafa">
  </picture>
</p>

<div align="center">

# الأستاذ إبراهيم شكري — المنصة التعليمية

**A three-page Arabic course site for Mr. Ibrahim Shokry's biology and integrated-science classes.**

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white&labelColor=08080B)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white&labelColor=08080B)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=08080B&labelColor=08080B)
![Arabic · RTL](https://img.shields.io/badge/Arabic-RTL-00B894?style=flat-square&labelColor=08080B)
![no build step](https://img.shields.io/badge/build-none-C8F751?style=flat-square&labelColor=08080B)
![GitHub Pages](https://img.shields.io/badge/hosted%20on-GitHub%20Pages-181717?style=flat-square&logo=github&logoColor=white&labelColor=08080B)

**[Open the live site →](https://omar-mostafa-eg.github.io/Mr-ebrahem-shokry--platform/)**

</div>

## What this is

A static site for Mr. Ibrahim Shokry's teaching platform. One landing page introduces the platform and sends students to a course page; two course pages carry the lessons, the materials and the instructor panel.

Every page is a single self-contained HTML file: the CSS and the JavaScript sit inline in the file, so there is no framework, no bundler and nothing to install.

## The pages

| Page | What is on it |
| --- | --- |
| `index.html` | Landing page: hero, "اختر مرحلتك الدراسية" cards for the two courses, "مميزات المنصة" feature grid, contact block |
| `biology-course.html` | Biology course: course header, lesson list, materials tab, instructor tab |
| `science-course.html` | Integrated science course: same layout, its own lesson list, instructor tab |

Both course pages link back to `index.html`.

## Site map

![Site map: index.html links to biology-course.html and science-course.html](assets/site-map.svg)

## Run it locally

No build step. Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.

## File structure

```
.
├── index.html            landing page
├── biology-course.html   biology course page
├── science-course.html   integrated science course page
├── teacher.jpg           hero and instructor photo
├── mr.ebrahem.jpg        lesson and instructor photo
└── assets/
    └── site-map.svg      the diagram above
```

## Notes

- Layout is right-to-left (`lang="ar"`, `dir="rtl"`).
- Fonts (Cairo) load from Google Fonts and icons (Font Awesome 6.4.0) from cdnjs, so the pages need a network connection to look as designed.
- Published with GitHub Pages from the `main` branch.
