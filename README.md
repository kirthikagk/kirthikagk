<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Kirthika G – Full Stack Developer</title>
<meta name="claude:search" content="Personal portfolio of Kirthika G, a computer science student in Chennai who builds full stack web apps. Sections for intro, skills, projects (stock management, YouTube clone, cookbook), journey and contact links. Soft, clean professional look with a code-card hero and light and dark themes. Similar to a developer portfolio or resume website.">
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@600;700;800&family=DM+Sans:wght@400;500;700&display=swap">
<style>
:root{--bg:#f6f7fb;--card:#fff;--ink:#1e2433;--muted:#5b6475;--ac:#4f46e5;--ac2:#0d9488;--soft:#eef0ff;--line:#e3e6f0;--sh:0 8px 30px rgba(30,36,51,.07);
--d:'Plus Jakarta Sans','Segoe UI',system-ui,sans-serif;--b:'DM Sans',system-ui,-apple-system,'Segoe UI',sans-serif;
box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
@media (prefers-color-scheme:dark){:root:not([data-theme="light"]){--bg:#0f1320;--card:#171c2e;--ink:#e8ecf6;--muted:#a3adc4;--ac:#818cf8;--ac2:#2dd4bf;--soft:#1f2542;--line:#262c42;--sh:0 8px 30px rgba(0,0,0,.35)}}
:root[data-theme="dark"]{--bg:#0f1320;--card:#171c2e;--ink:#e8ecf6;--muted:#a3adc4;--ac:#818cf8;--ac2:#2dd4bf;--soft:#1f2542;--line:#262c42;--sh:0 8px 30px rgba(0,0,0,.35)}
html{scroll-padding-top:calc(env(safe-area-inset-top,0px) + 80px);scroll-behavior:smooth}
*,*::before,*::after{box-sizing:border-box}
body{margin:0;background:var(--bg);color:var(--ink);font:400 17px/1.65 var(--b);overflow-x:hidden}
a{color:inherit}
:focus-visible{outline:3px solid var(--ac);outline-offset:3px}
.wrap{max-width:1040px;margin:0 auto;padding:0 22px}
nav{position:sticky;top:env(safe-area-inset-top,0px);z-index:5;padding:12px 0;background:var(--bg);border-bottom:1px solid var(--line)}
nav .wrap{display:flex;align-items:center;gap:14px;justify-content:space-between}
.logo{font:700 20px var(--d);text-decoration:none;letter-spacing:-.01em}
nav ul{display:flex;gap:4px;list-style:none;margin:0;padding:0;overflow-x:auto}
nav li a{display:block;padding:6px 14px;border-radius:99px;text-decoration:none;font-weight:500;font-size:15px;color:var(--muted);white-space:nowrap}
nav li a:hover{background:var(--soft);color:var(--ac)}
.tg{font:500 14px var(--b);border:1px solid var(--line);background:var(--card);color:var(--ink);border-radius:99px;padding:6px 14px;cursor:pointer}
.tg:hover{border-color:var(--ac)}
.hero{padding:72px 0 40px;display:grid;grid-template-columns:1.3fr 1fr;gap:48px;align-items:center}
.hero h1{font:800 clamp(34px,5.4vw,58px)/1.1 var(--d);letter-spacing:-.025em;margin:0 0 18px}
.hero p{max-width:50ch;color:var(--muted);font-size:19px;margin:0 0 28px}
.role{display:inline-flex;align-items:center;gap:8px;background:var(--soft);color:var(--ac);border-radius:99px;padding:5px 14px;font-weight:500;font-size:15px;margin-bottom:20px}
.role::before{content:"";width:8px;height:8px;border-radius:50%;background:var(--ac2)}
.btns{display:flex;flex-wrap:wrap;gap:12px}
.btn{display:inline-flex;align-items:center;gap:8px;padding:11px 22px;border:1px solid var(--line);border-radius:12px;font-weight:500;text-decoration:none;background:var(--card);color:var(--ink);transition:background .15s,border-color .15s,transform .15s;cursor:pointer;font-family:var(--b);font-size:16px}
.btn:hover{border-color:var(--ac);transform:translateY(-1px)}
.btn.pri{background:var(--ac);border-color:var(--ac);color:#fff}
.btn.pri:hover{filter:brightness(1.08)}
.photo{justify-self:center;width:min(100%,300px)}
.photo img{display:block;width:100%;aspect-ratio:4/5;object-fit:cover;border-radius:28px;box-shadow:var(--sh);border:6px solid var(--card);outline:1px solid var(--line)}
section{padding:72px 0 8px}
h2{font:700 clamp(26px,4vw,36px)/1.2 var(--d);letter-spacing:-.02em;margin:0 0 28px}
.about{display:grid;grid-template-columns:1fr 1fr;gap:20px}
.card{background:var(--card);border:1px solid var(--line);border-radius:18px;padding:26px;box-shadow:var(--sh)}
.card h3{font:700 19px var(--d);margin:0 0 10px}
.card p{margin:0;color:var(--muted)}
.skills{display:grid;grid-template-columns:repeat(auto-fit,minmax(230px,1fr));gap:20px}
.chips{display:flex;flex-wrap:wrap;gap:8px;margin-top:12px}
.chip{border-radius:8px;padding:3px 12px;font-weight:500;font-size:14.5px;background:var(--soft);color:var(--ac)}
.c2{color:var(--ac2)}
.projs{display:grid;grid-template-columns:repeat(auto-fit,minmax(290px,1fr));gap:22px}
.proj{display:flex;flex-direction:column;gap:12px}
.proj .top{height:4px;width:48px;border-radius:99px;background:var(--ac)}
.proj p{flex:1}
.proj .btn{padding:8px 16px;font-size:15px}
.tl{list-style:none;margin:0;padding:0 0 0 28px;border-left:2px solid var(--line)}
.tl li{position:relative;margin-bottom:24px}
.tl li::before{content:"";position:absolute;left:-37px;top:7px;width:14px;height:14px;border-radius:50%;background:var(--ac);border:3px solid var(--bg)}
.tl b{font:700 18px var(--d);display:block}
.tl small{color:var(--muted);font-size:15px}
.contact{text-align:center;color:#fff;background:linear-gradient(135deg,#312e81,#4f46e5);border-radius:24px;padding:56px 20px}
.contact h2{margin-bottom:10px}
.contact p{margin:0 auto 26px;max-width:46ch;color:#e0e3ff}
.contact .btns{justify-content:center}
.contact .btn{background:rgba(255,255,255,.12);border-color:rgba(255,255,255,.35);color:#fff}
.contact .btn:hover{background:rgba(255,255,255,.22)}
.contact .btn.pri{background:#fff;color:#312e81;border-color:#fff}
footer{padding:40px 0 48px;text-align:center;color:var(--muted);font-size:15px}
[hidden]{display:none!important}
@media (max-width:760px){.hero{grid-template-columns:1fr;padding-top:36px;gap:28px}.photo{order:-1;width:min(66%,240px)}.about{grid-template-columns:1fr}nav ul{display:none}}
@media (prefers-reduced-motion:reduce){html{scroll-behavior:auto}.btn{transition:none}}

.hero{position:relative;padding:84px 0 48px}
.hero::before{content:"";position:absolute;z-index:-1;inset:-40px -10vw auto -10vw;height:420px;background:radial-gradient(520px 260px at 20% 30%,rgba(79,70,229,.16),transparent 70%),radial-gradient(420px 240px at 85% 20%,rgba(13,148,136,.14),transparent 70%)}
.code{justify-self:center;width:100%;max-width:400px;background:#0f1320;color:#dbe1f5;border-radius:18px;border:1px solid #2a3150;box-shadow:0 20px 50px rgba(30,36,51,.25);overflow:hidden}
.code .dots{display:flex;align-items:center;gap:7px;padding:12px 16px;border-bottom:1px solid #2a3150;background:#151a2e}
.code .dots i{width:11px;height:11px;border-radius:50%;background:#ff6b6b}
.code .dots i:nth-child(2){background:#ffd166}.code .dots i:nth-child(3){background:#4ade80}
.code .dots span{margin-left:8px;font:13px ui-monospace,SFMono-Regular,Menlo,Consolas,monospace;color:#8b95b8}
.code pre{margin:0;padding:18px 18px 22px;overflow-x:auto;font:14px/1.75 ui-monospace,SFMono-Regular,Menlo,Consolas,monospace}
.code b{font-weight:400}.code .k{color:#c4b5fd}.code .f{color:#5eead4}.code .s{color:#fcd34d}
.card{transition:transform .2s,border-color .2s,box-shadow .2s}
.card:hover{transform:translateY(-3px);border-color:var(--ac)}
.chip{transition:background .15s,color .15s}
.chip:hover{background:var(--ac);color:#fff}
section h2::after{content:"";display:block;width:44px;height:4px;border-radius:99px;margin-top:12px;background:linear-gradient(90deg,var(--ac),var(--ac2))}
.contact h2::after{margin-left:auto;margin-right:auto;background:#fff}
.btn.pri{box-shadow:0 8px 20px rgba(79,70,229,.3)}
@media (max-width:760px){.hero{padding-top:44px}.code{max-width:none}.code pre{font-size:13px}}
@media (prefers-reduced-motion:reduce){.card,.chip{transition:none}.card:hover{transform:none}}
</style>
</head>
<body>
<nav><div class="wrap"><a class="logo" href="#top">Kirthika G</a>
<ul><li><a href="#about">About</a></li><li><a href="#skills">Skills</a></li><li><a href="#projects">Projects</a></li><li><a href="#journey">Journey</a></li><li><a href="#contact">Contact</a></li></ul>
<button class="tg" id="tg" type="button" aria-label="Switch light or dark theme">Theme</button></div></nav>

<main id="top">
<div class="wrap hero">
<div>
<span class="role" id="role">Full stack developer · Chennai</span>
<h1>Hi, I’m Kirthika. I build clean, reliable web apps.</h1>
<p>I’m a Computer Science student in Chennai who turns ideas into working websites, from the screen you see to the database behind it.</p>
<div class="btns">
<a class="btn pri" href="#projects">See my projects</a>
<a class="btn" href="mailto:kithikagokul5@gmail.com">Email me</a>
<a class="btn" data-link="github" target="_blank" rel="noopener noreferrer" hidden>GitHub</a>
</div></div>
<div class="code" aria-label="Short profile written as code"><div class="dots"><i></i><i></i><i></i><span>kirthika.js</span></div>
<pre><b class="k">const</b> <b class="f">kirthika</b> = {
  role: <b class="s">"Full stack developer"</b>,
  city: <b class="s">"Chennai"</b>,
  studying: <b class="s">"B.Sc. Computer Science"</b>,
  stack: [<b class="s">"React"</b>, <b class="s">"Node.js"</b>,
          <b class="s">"MongoDB"</b>],
  lookingFor: <b class="s">"a developer role"</b>
};</pre></div>
</div>
</main>


<div class="wrap">
<section id="about"><h2>A little about me</h2>
<div class="about">
<div class="card"><h3>What I do</h3><p>I design and code full stack websites with HTML, CSS, JavaScript and React on the front, and Node.js, Express and MongoDB behind them. I like clean, easy-to-use screens that work on any device.</p></div>
<div class="card"><h3>Where I’m headed</h3><p>I’m looking for a role in a reputed organization where I can use my technical skills, keep learning, and help the team grow while building my career in Computer Science.</p></div>
</div></section>

<section id="skills"><h2>What I work with</h2>
<div class="skills">
<div class="card"><h3>Front-end</h3><div class="chips"><span class="chip">HTML</span><span class="chip">CSS</span><span class="chip">JavaScript</span><span class="chip">React JS</span></div></div>
<div class="card"><h3>Back-end</h3><div class="chips"><span class="chip c2">Node.js</span><span class="chip c2">Express.js</span><span class="chip c2">Django</span></div></div>
<div class="card"><h3>Databases</h3><div class="chips"><span class="chip">MySQL</span><span class="chip">MongoDB</span></div></div>
<div class="card"><h3>Tools</h3><div class="chips"><span class="chip">VS Code</span><span class="chip">Antigravity</span></div></div>
</div></section>

<section id="projects"><h2>Things I’ve built</h2>
<div class="projs">
<article class="card proj"><div class="top"></div><h3>YouTube Clone</h3>
<p>A full stack video platform with uploads, sign-in, browsing, search, likes and comments, all stored in MongoDB.</p>
<div class="chips"><span class="chip">JavaScript</span><span class="chip">Node.js</span><span class="chip">Express.js</span><span class="chip">MongoDB</span></div>
<div class="btns"><a class="btn" data-link="youtube" target="_blank" rel="noopener noreferrer" hidden>View code</a></div></article>
<article class="card proj"><div class="top"></div><h3>Stock Management System</h3>
<p>Built during my internship. A responsive tool to manage products, stock quantities and inventory updates in one clean screen.</p>
<div class="chips"><span class="chip">HTML</span><span class="chip">CSS</span><span class="chip">JavaScript</span></div>
<div class="btns"><a class="btn" data-link="stock" target="_blank" rel="noopener noreferrer" hidden>View code</a></div></article>
<article class="card proj"><div class="top"></div><h3>Cookbook</h3>
<p>A responsive front-end recipe site where you can browse and search recipes, then follow the ingredients and cooking steps.</p>
<div class="chips"><span class="chip">HTML</span><span class="chip">CSS</span><span class="chip">JavaScript</span></div>
<div class="btns"><a class="btn" data-link="cookbook" target="_blank" rel="noopener noreferrer" hidden>View code</a></div></article>
</div></section>

<section id="journey"><h2>My journey so far</h2>
<ul class="tl">
<li><b>B.Sc. Computer Science</b><small>Valliammal College for Women, University of Madras · 2027 (pursuing) · 80.58% so far</small></li>
<li><b>Internship: Artificial Intelligence and Practical Applications</b><small>Conqueror Private Limited</small></li>
<li><b>Full Stack Development (HDFD)</b><small>CSC</small></li>
<li><b>Higher Secondary (H.S.C)</b><small>Government Higher Secondary School · 2024</small></li>
</ul></section>

<section id="contact"><div class="contact"><h2>Let’s work together</h2>
<p>Hiring, collaborating or just saying hi? Send me an email and I’ll reply soon.</p>
<div class="btns">
<a class="btn pri" href="mailto:kithikagokul5@gmail.com">Email me</a>
<button class="btn" id="cp" type="button">Copy email</button>
<a class="btn" data-link="github" target="_blank" rel="noopener noreferrer" hidden>GitHub</a>
<a class="btn" data-link="linkedin" target="_blank" rel="noopener noreferrer" hidden>LinkedIn</a>
</div></div></section>
</div>
<footer>© <span id="yr">2026</span> Kirthika G · Chennai, India</footer>

<script>
// Add your profile links here. Empty ones stay hidden.
var LINKS={github:"",linkedin:"",youtube:"",stock:"",cookbook:""};
document.querySelectorAll("[data-link]").forEach(function(a){var u=LINKS[a.dataset.link];if(u){a.href=u;a.hidden=false}});
var r=document.documentElement;
document.getElementById("tg").onclick=function(){var dark=r.dataset.theme?r.dataset.theme==="dark":matchMedia("(prefers-color-scheme: dark)").matches;r.dataset.theme=dark?"light":"dark"};
document.getElementById("cp").onclick=function(){var b=this,m="kithikagokul5@gmail.com";
function ok(){b.textContent="Copied";setTimeout(function(){b.textContent="Copy email"},1800)}
try{navigator.clipboard.writeText(m).then(ok,function(){b.textContent=m})}catch(e){b.textContent=m}};
document.getElementById("yr").textContent=new Date().getFullYear();
</script>
</body>
</html>
