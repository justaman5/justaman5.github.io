---
title: Pol
layout: hextra-home
---

<style>
  .home { display: flex; justify-content: center; align-items: center; gap: 4rem; width: 100%; }
  .links { display: flex; flex-direction: column; gap: 1rem; width: 260px; }
  .links a { border: 1px solid #8884; border-radius: 12px; padding: 1rem; }
  .links a:hover { border-color: #3b82f6; }
  .intro { display: flex; flex-direction: column; align-items: center; text-align: center; }
  .intro h1 { font-size: 3rem; font-weight: 800; line-height: 1.2; margin: 1rem 0; }
  .photo { width: 260px; height: 260px; border-radius: 50%; overflow: hidden; }
  .photo img {
    width: 100%;
    height: 100%;
    object-fit: cover;               /* fills the circle without stretching */
    object-position: 50% 90%;        /* horizontal, vertical: 100% = bottom */
    transform: scale(1);             /* zoom: try 1.3 or 1.6 */
    transform-origin: 50% 90%;       /* zoom towards this point */
  }
  .section { width: 100%; text-align: center; margin-top: 3rem; }
  .section h2 { font-size: 1.5rem; font-weight: 700; margin-bottom: 1rem; }
  .tags { display: flex; flex-wrap: wrap; justify-content: center; gap: .5rem; }
  .tags span { border: 1px solid #8884; border-radius: 999px; padding: .3rem 1rem; }
  @media (max-width: 700px) {        /* phones: photo on top */
    .home { flex-direction: column-reverse; gap: 2rem; }
  }
</style>

<div class="home">
  <div class="links">
    <a href="about/"><b>About me</b><br>Who I am</a>
    <a href="projects/"><b>Projects</b><br>What I build</a>
    <a href="contact/"><b>Contact</b><br>Where to find me</a>
  </div>
  <div class="intro">
    <div class="photo"><img src="/images/me.jpeg" alt="Photo of Pol"></div>
    <h1>Hi, I'm Pol 👋</h1>
    <p>Learning to be a future backend and low-level developer.</p>
  </div>
</div>

<div class="section">
  <h2>Some skills</h2>
  <div class="tags">
    <span>C</span> <span>C++</span> <span>Lua/Luau</span> <span>Linux</span> <span>Neovim</span>
  </div>
</div>
