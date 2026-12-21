<!--
  DESIGN DIRECTION (merged from design.md, so one README plus the assets folder is enough).
  Sources: three reference images from the owner (dark mode cards, glassmorphism, bold block cards).
  Dial: ENERGY 3 / RHYTHM 3 / MOTION 1.

  Palette (owner chose the multicolor look): black #0B0B0B base, lime #C5F040, orange #FF7A3D,
  pink #FF6FAE, lavender #B9A8FF, blue #2A2AFF. Text on every colored block is black or white
  (contrast >7:1). Colors are used as blocks, not gradients or glow.

  Identity motif: the owner's chosen portrait redrawn as code characters (lime and white on black, Anonymous style),
  with no frame or background so it blends into the hero (assets/hero.svg). The art is text inside the SVG,
  so hero.svg is the only file to replace if the picture changes.

  Decisions:
  - The title and the three section titles are images with alt text (inside h1/h2), so the page
    structure and screen readers still work. All other text stays plain Markdown.
  - GitHub does not render CSS, so the colored blocks are SVG files in the assets folder.
  - Stats cards use live data from the GitHub stats service, recolored to match. No numbers are typed in by hand.
  - Not copied from the reference: its exact shapes, sparkle icon, and any text or names.

  To change a title, edit the text inside the matching .svg file and the alt attribute here.
-->

<h1><img src="assets/hero.svg" width="1000" height="320" alt="Hi, I'm Murphy"></h1>


<div align="center">

[Email](mailto:fahmisatyaa@gmail.com) · [LinkedIn](https://www.linkedin.com/in/fahmi-satya-haqqi) · [Portfolio](https://portfoliofahmii.netlify.app/) · [Repositories](https://github.com/Fahmistack?tab=repositories)

</div>

<h2><img src="assets/sec-tech.svg" width="1000" height="84" alt="Tech Stack"></h2>

<div align="center">

<img src="https://skillicons.dev/icons?i=js,py,c,cpp,php,rust,html,css,react,tailwind,nodejs,laravel,git,docker,vscode,linux&perline=8&theme=dark" width="454" height="106" alt="Icons for JavaScript, Python, C, C++, PHP, Rust, HTML, CSS, React, Tailwind CSS, Node.js, Laravel, Git, Docker, VS Code, and Linux">

⠀

<!--
  Official ROS 2 Jazzy Jalisco release logo from the ROS 2 documentation repository (Open Robotics).
  If the image does not show up, download the logo, save it in the assets folder as ros2-jazzy.png,
  then replace the src with assets/ros2-jazzy.png.
-->
<img src="https://raw.githubusercontent.com/ros2/ros2_documentation/rolling/source/Releases/jazzy-small.png" height="64" alt="Official ROS 2 Jazzy Jalisco logo">


</div>

<h2><img src="assets/sec-activity.svg" width="1000" height="84" alt="GitHub Activity"></h2>

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=Fahmistack&show_icons=true&hide_border=true&bg_color=C5F040&title_color=000000&icon_color=000000&text_color=000000&border_radius=28&card_width=380&custom_title=Fahmi%27s%20GitHub%20Stats" width="380" alt="GitHub stats for Fahmistack: commits, pull requests, issues, and stars">
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=Fahmistack&layout=compact&langs_count=6&hide_border=true&bg_color=B9A8FF&title_color=000000&text_color=000000&border_radius=28&card_width=380" width="380" alt="Most used languages across Fahmistack's repositories">
</p>

<!--
  Animated snake that eats the contribution graph (real data from the owner's account).
  It is made by .github/workflows/snake.yml and stored on the "output" branch.
  It will not show until that workflow has run once (Actions tab > Generate Snake > Run workflow).
-->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Fahmistack/Fahmistack/output/github-contribution-grid-snake-dark.svg">
    <img src="https://raw.githubusercontent.com/Fahmistack/Fahmistack/output/github-contribution-grid-snake.svg" width="780" alt="Animated snake eating the contribution graph of Fahmistack">
  </picture>
</p>

<h2><img src="assets/sec-contact.svg" width="1000" height="84" alt="Contact"></h2>

- Email: [fahmisatyaa@gmail.com](mailto:fahmisatyaa@gmail.com)
- LinkedIn: [linkedin.com/in/fahmi-satya-haqqi](https://www.linkedin.com/in/fahmi-satya-haqqi)
- Portfolio: [portfoliofahmii.netlify.app](https://portfoliofahmii.netlify.app/)
- Location: Yogyakarta, Indonesia
