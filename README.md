<!doctype html>

<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Urooj Faiz — Portfolio</title>
  <meta name="description" content="Urooj Faiz — BS IT student, Web Developer. HTML/CSS/JS, Tailwind, Bootstrap, MySQL, Java, C" />  <!-- Tailwind CDN for quick styling (safe for a simple static page) -->  <script src="https://cdn.tailwindcss.com"></script>  <!-- Devicon for skill icons -->  <link rel="stylesheet" href="https://cdn.jsdelivr.net/gh/devicons/devicon@master/devicon.min.css">  <style>
    :root{
      --glass: rgba(255,255,255,0.06);
      --accent1: #7c3aed;
      --accent2: #06b6d4;
    }

    body{
      font-family: Inter, ui-sans-serif, system-ui, -apple-system, 'Segoe UI', Roboto, 'Helvetica Neue', Arial;
      background: linear-gradient(135deg, #0f172a 0%, #071133 50%, #0b1220 100%);
      color: #e6eef8;
      -webkit-font-smoothing:antialiased;
      -moz-osx-font-smoothing:grayscale;
    }

    .frost{
      background: linear-gradient(135deg, rgba(255,255,255,0.03), rgba(255,255,255,0.01));
      border: 1px solid rgba(255,255,255,0.05);
      backdrop-filter: blur(6px);
    }

    .blob{
      position: absolute; inset: 0; transform: translateZ(0);
      filter: blur(60px) saturate(110%);
      opacity: 0.6; z-index:0;
    }

    .blob.one{background: radial-gradient(circle at 30% 30%, rgba(124,58,237,0.38), transparent 25%);}
    .blob.two{background: radial-gradient(circle at 75% 70%, rgba(6,182,212,0.30), transparent 25%);}

    /* simple float animation */
    @keyframes floaty {0%{transform: translateY(0)}50%{transform: translateY(-12px)}100%{transform: translateY(0)}}
    .floaty{animation: floaty 4s ease-in-out infinite}

    /* animated underline */
    .fancy-underline{background:linear-gradient(90deg,var(--accent1),var(--accent2)); -webkit-background-clip:text; background-clip:text; color:transparent}

    /* social badges smaller */
    .badge{height:28px}

    /* card shadow */
    .card{box-shadow: 0 6px 30px rgba(2,6,23,0.6)}

    /* code block look */
    pre{background:#041024;padding:12px;border-radius:8px;overflow:auto}

    /* responsive icons */
    .skill-icon{width:36px;height:36px}

    /* pulse button */
    .pulse{position:relative}
    .pulse:after{content:'';position:absolute;left:-6px;right:-6px;top:-6px;bottom:-6px;border-radius:12px;opacity:0;background:linear-gradient(90deg,var(--accent1),var(--accent2));animation: pulse 2.5s infinite}
    @keyframes pulse{0%{opacity:0}50%{opacity:0.08}100%{opacity:0}}

  </style></head>
<body>
  <div class="blob one"></div>
  <div class="blob two"></div>  <main class="min-h-screen flex items-center justify-center p-6 relative">
    <div class="max-w-4xl w-full grid grid-cols-1 md:grid-cols-3 gap-6 z-20"><!-- Left column: card with gif + social badges -->
  <section class="md:col-span-1 frosted-card p-6 rounded-2xl frost card relative overflow-hidden">
    <div class="flex flex-col items-center text-center">
      <img src="https://media.giphy.com/media/M9gbBd9nbDrOTu1Mqx/giphy.gif" alt="hello gif" class="w-36 h-36 rounded-xl floaty mb-4" />

      <h1 class="text-2xl font-semibold">Urooj Faiz</h1>
      <p class="text-sm mt-1 text-slate-300">BS IT Student — Web Developer</p>

      <div class="mt-4 flex gap-2">
        <a href="https://github.com/uroojfaiz" target="_blank" class="inline-block"><img src="https://img.shields.io/static/v1?message=GitHub&logo=github&label=&color=181717&style=for-the-badge" class="badge" alt="github"/></a>
        <a href="https://www.linkedin.com/in/uroojfaiz" target="_blank"><img src="https://img.shields.io/static/v1?message=LinkedIn&logo=linkedin&label=&color=0077B5&style=for-the-badge" class="badge" alt="linkedin"/></a>
      </div>

      <div class="mt-5 w-full">
        <div class="bg-[#051028] rounded-xl p-3 text-left">
          <p class="text-xs text-slate-300">Learning at <strong>Saylani</strong> • Studying at <strong>SMIU</strong></p>
          <p class="mt-2 text-sm text-sky-100">Skills: <span class="font-medium">HTML, CSS, JavaScript, Tailwind, Bootstrap, C, MySQL, Java</span></p>
        </div>
      </div>

      <div class="mt-4 w-full">
        <a href="#projects" class="block w-full text-center py-2 rounded-xl pulse bg-gradient-to-r from-violet-600 to-cyan-500 text-white font-medium">See Projects</a>
      </div>
    </div>
  </section>

  <!-- Middle: About & animated stats -->
  <section class="md:col-span-2 p-6 rounded-2xl frost card">
    <div class="flex items-start gap-6">
      <div class="flex-1">
        <h2 class="text-2xl font-semibold"><span class="fancy-underline">سلام</span> — Hi, I'm <span class="text-white">Urooj Faiz</span></h2>
        <p class="mt-2 text-slate-300">I study <strong>BS IT</strong> at <strong>Sindh Madressatul Islam University</strong> and learn web development at <strong>Saylani</strong>. I build responsive pages and small web projects. I also do photo & video editing.</p>

        <div class="mt-4 grid grid-cols-2 gap-3">
          <div class="rounded-lg p-3 bg-[#07132b]">
            <h3 class="text-xs text-slate-300">Current Focus</h3>
            <p class="text-sm mt-1">HTML, CSS, JavaScript, Tailwind, Bootstrap</p>
          </div>
          <div class="rounded-lg p-3 bg-[#07132b]">
            <h3 class="text-xs text-slate-300">Also Learning</h3>
            <p class="text-sm mt-1">C, Java, MySQL, Photo/Video Editing</p>
          </div>
        </div>

        <div class="mt-5">
          <h4 class="text-sm text-slate-300">Animated Stats</h4>
          <div class="mt-3 flex items-center gap-4">
            <img src="https://github-readme-streak-stats.herokuapp.com/?user=uroojfaiz&theme=dark&hide_border=true&border_radius=8" alt="streak" class="rounded-lg" />
            <img src="https://github-readme-stats.vercel.app/api?username=uroojfaiz&show_icons=true&theme=dark&border_radius=8" alt="gh-stats" class="rounded-lg" />
          </div>
        </div>

        <div class="mt-5">
          <h4 class="text-sm text-slate-300">Skills</h4>
          <div class="mt-3 flex flex-wrap gap-3 items-center">
            <i class="devicon-html5-plain colored skill-icon" title="HTML"></i>
            <i class="devicon-css3-plain colored skill-icon" title="CSS"></i>
            <i class="devicon-javascript-plain colored skill-icon" title="JavaScript"></i>
            <i class="devicon-tailwindcss-plain skill-icon" title="Tailwind"></i>
            <i class="devicon-bootstrap-plain skill-icon" title="Bootstrap"></i>
            <i class="devicon-mysql-plain skill-icon" title="MySQL"></i>
            <i class="devicon-java-plain skill-icon" title="Java"></i>
            <i class="devicon-c-plain skill-icon" title="C"></i>
          </div>
        </div>

        <div class="mt-6">
          <a href="https://github.com/uroojfaiz" target="_blank" class="inline-block px-4 py-2 bg-white/8 rounded-lg hover:bg-white/12">Visit my GitHub</a>
        </div>

      </div>
    </div>

    <!-- Projects list -->
    <div id="projects" class="mt-6">
      <h3 class="text-lg font-semibold">Featured Projects</h3>
      <div class="mt-3 grid md:grid-cols-2 gap-4">
        <div class="p-4 rounded-lg bg-[#041a2b]">
          <h4 class="font-medium">Bootstrap-Assignment</h4>
          <p class="text-sm text-slate-300 mt-1">Responsive pages using Bootstrap. <a href="https://github.com/uroojfaiz/Bootstrap-Assignment" target="_blank" class="text-cyan-300 underline">Open repo</a></p>
        </div>
        <div class="p-4 rounded-lg bg-[#041a2b]">
          <h4 class="font-medium">Jadoo</h4>
          <p class="text-sm text-slate-300 mt-1">HTML/CSS practice project. <a href="https://github.com/uroojfaiz/Jadoo" target="_blank" class="text-cyan-300 underline">Open repo</a></p>
        </div>
      </div>
    </div>

    <!-- How to use / instructions -->
    <div class="mt-6 p-4 rounded-lg bg-[#021123]">
      <h4 class="text-sm text-slate-300">How to use this page</h4>
      <pre class="mt-2 text-xs text-slate-200">1) Save this file as <strong>index.html</strong>

2. Add to a new GitHub repo (or GitHub Pages) and push


3. Or paste the HTML inside GitHub Pages (gh-pages) to host



Commands:

git init git add index.html git commit -m "Add portfolio" git branch -M main git remote add origin https://github.com/uroojfaiz/<repo>.git git push -u origin main </pre> </div>

</section>

</div>

  </main>  <footer class="text-center text-xs text-slate-400 p-6 z-30">
    Made with ❤ by Urooj • Replace placeholder links with your real socials
  </footer>  <script>
    // small interactive snippet: show toast when 'Visit my GitHub' clicked
    document.querySelectorAll('a[target="_blank"]').forEach(a => {
      a.addEventListener('click', () => console.log('Opening: ' + a.href));
    });
  </script></body>
</html>
