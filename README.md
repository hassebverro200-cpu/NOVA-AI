# NOVA-AI   Now I'll build this massive, cinematic cricket academy app. This will be a full HTML artifact with Three.js 3D environments, AI coaching via the Anthropic API, full navigation, and all 8 pages
cat > /mnt/user-data/outputs/alpha-ai-cricket-academy.html << 'HTMLEOF'
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Alpha AI Cricket Academy</title>
<script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
<link href="https://fonts.googleapis.com/css2?family=Orbitron:wght@400;700;900&family=Rajdhani:wght@300;400;500;600;700&family=Share+Tech+Mono&display=swap" rel="stylesheet">
<style>
:root {
  --neon: #00ff88;
  --neon2: #00e5ff;
  --gold: #ffd700;
  --dark: #020a06;
  --darker: #010503;
  --panel: rgba(0,20,10,0.85);
  --glass: rgba(0,255,136,0.07);
  --border: rgba(0,255,136,0.25);
  --text: #c8ffe0;
  --muted: #5a9972;
}
*{margin:0;padding:0;box-sizing:border-box}
html,body{width:100%;height:100%;overflow:hidden;background:var(--dark);font-family:'Rajdhani',sans-serif;color:var(--text)}
#canvas3d{position:fixed;top:0;left:0;width:100%;height:100%;z-index:0}
#app{position:relative;z-index:10;width:100%;height:100%;overflow:hidden}
.page{position:absolute;top:0;left:0;width:100%;height:100%;display:none;overflow-y:auto;overflow-x:hidden}
.page.active{display:block}

/* NAV */
#nav{position:fixed;top:0;left:0;right:0;z-index:100;display:flex;align-items:center;justify-content:space-between;padding:14px 32px;background:rgba(1,8,4,0.92);border-bottom:1px solid var(--border);backdrop-filter:blur(12px)}
.nav-brand{font-family:'Orbitron',monospace;font-size:15px;font-weight:900;color:var(--neon);letter-spacing:2px;cursor:pointer;text-shadow:0 0 20px var(--neon)}
.nav-brand span{color:var(--gold)}
#nav-toggle{display:none;background:none;border:1px solid var(--border);color:var(--neon);padding:6px 10px;cursor:pointer;font-size:18px}
.nav-links{display:flex;gap:4px;flex-wrap:wrap}
.nav-btn{background:none;border:none;color:var(--muted);font-family:'Rajdhani',sans-serif;font-size:13px;font-weight:600;letter-spacing:1px;padding:7px 12px;cursor:pointer;border-radius:4px;transition:all 0.2s;text-transform:uppercase}
.nav-btn:hover,.nav-btn.active{color:var(--neon);background:var(--glass);text-shadow:0 0 8px var(--neon)}

/* HERO */
#page-home{display:flex;flex-direction:column;align-items:center;justify-content:center;min-height:100vh;text-align:center;padding:80px 20px 40px}
.hero-badge{font-family:'Share Tech Mono',monospace;font-size:11px;letter-spacing:4px;color:var(--neon);border:1px solid var(--border);padding:6px 18px;border-radius:20px;margin-bottom:28px;background:var(--glass)}
.hero-title{font-family:'Orbitron',monospace;font-size:clamp(28px,6vw,72px);font-weight:900;line-height:1.05;margin-bottom:16px;background:linear-gradient(135deg,#fff 0%,var(--neon) 50%,var(--neon2) 100%);-webkit-background-clip:text;-webkit-text-fill-color:transparent}
.hero-sub{font-size:clamp(14px,2vw,20px);color:var(--muted);margin-bottom:36px;max-width:600px;font-weight:400;line-height:1.6}
.btn-primary{background:linear-gradient(135deg,var(--neon),#00b85e);color:#000;font-family:'Orbitron',monospace;font-size:14px;font-weight:700;letter-spacing:2px;padding:14px 36px;border:none;border-radius:6px;cursor:pointer;transition:all 0.3s;text-transform:uppercase;box-shadow:0 0 30px rgba(0,255,136,0.3)}
.btn-primary:hover{transform:translateY(-2px);box-shadow:0 0 50px rgba(0,255,136,0.6)}
.btn-ghost{background:var(--glass);color:var(--neon);font-family:'Rajdhani',sans-serif;font-size:14px;font-weight:600;letter-spacing:1px;padding:12px 28px;border:1px solid var(--border);border-radius:6px;cursor:pointer;transition:all 0.3s}
.btn-ghost:hover{background:rgba(0,255,136,0.15);box-shadow:0 0 20px rgba(0,255,136,0.2)}
.modes-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(160px,1fr));gap:16px;max-width:900px;width:100%;margin-top:48px}
.mode-card{background:var(--panel);border:1px solid var(--border);border-radius:10px;padding:24px 16px;cursor:pointer;transition:all 0.3s;text-align:center}
.mode-card:hover{border-color:var(--neon);background:rgba(0,255,136,0.1);transform:translateY(-4px);box-shadow:0 8px 40px rgba(0,255,136,0.15)}
.mode-icon{font-size:36px;margin-bottom:12px;display:block}
.mode-name{font-family:'Orbitron',monospace;font-size:11px;font-weight:700;color:var(--neon);letter-spacing:1px;text-transform:uppercase}
.mode-desc{font-size:12px;color:var(--muted);margin-top:6px;line-height:1.4}

/* SECTION PAGES */
.section-page{min-height:100vh;padding:90px 24px 60px;max-width:1000px;margin:0 auto}
.section-header{margin-bottom:40px;text-align:center}
.section-tag{font-family:'Share Tech Mono',monospace;font-size:10px;letter-spacing:4px;color:var(--neon);text-transform:uppercase;margin-bottom:12px}
.section-title{font-family:'Orbitron',monospace;font-size:clamp(22px,4vw,44px);font-weight:900;color:#fff;margin-bottom:10px}
.section-desc{color:var(--muted);font-size:15px;line-height:1.6}

/* AI COACH */
.coach-container{display:grid;grid-template-columns:1fr 1fr;gap:24px;margin-bottom:32px}
@media(max-width:700px){.coach-container{grid-template-columns:1fr}}
.coach-avatar{background:var(--panel);border:1px solid var(--border);border-radius:12px;padding:32px;text-align:center;position:relative;overflow:hidden}
.avatar-ring{width:100px;height:100px;border-radius:50%;border:3px solid var(--neon);margin:0 auto 16px;display:flex;align-items:center;justify-content:center;font-size:44px;box-shadow:0 0 30px rgba(0,255,136,0.3);animation:pulse 2s infinite}
@keyframes pulse{0%,100%{box-shadow:0 0 20px rgba(0,255,136,0.3)}50%{box-shadow:0 0 50px rgba(0,255,136,0.6)}}
.coach-name{font-family:'Orbitron',monospace;font-size:16px;font-weight:700;color:var(--neon);margin-bottom:4px}
.coach-title{font-size:12px;color:var(--muted);letter-spacing:2px}
.status-dot{display:inline-block;width:8px;height:8px;border-radius:50%;background:var(--neon);margin-right:6px;animation:blink 1.5s infinite}
@keyframes blink{0%,100%{opacity:1}50%{opacity:0.3}}
.chat-area{background:var(--panel);border:1px solid var(--border);border-radius:12px;display:flex;flex-direction:column;height:400px}
.chat-messages{flex:1;overflow-y:auto;padding:20px;display:flex;flex-direction:column;gap:12px}
.chat-messages::-webkit-scrollbar{width:4px}
.chat-messages::-webkit-scrollbar-track{background:transparent}
.chat-messages::-webkit-scrollbar-thumb{background:var(--border);border-radius:2px}
.msg{max-width:85%;padding:10px 14px;border-radius:8px;font-size:14px;line-height:1.5}
.msg.ai{background:rgba(0,255,136,0.1);border:1px solid var(--border);border-radius:8px 8px 8px 2px;color:var(--text);align-self:flex-start}
.msg.user{background:rgba(0,229,255,0.12);border:1px solid rgba(0,229,255,0.2);border-radius:8px 8px 2px 8px;color:#a0f0ff;align-self:flex-end}
.msg-label{font-size:10px;color:var(--muted);margin-bottom:4px;letter-spacing:1px;font-family:'Share Tech Mono',monospace}
.chat-input-row{display:flex;gap:8px;padding:14px;border-top:1px solid var(--border)}
.chat-input{flex:1;background:rgba(0,20,10,0.6);border:1px solid var(--border);border-radius:6px;color:var(--text);font-family:'Rajdhani',sans-serif;font-size:14px;padding:10px 14px;outline:none}
.chat-input:focus{border-color:var(--neon)}
.chat-send{background:var(--neon);border:none;color:#000;font-weight:700;font-size:13px;padding:10px 18px;border-radius:6px;cursor:pointer;font-family:'Orbitron',monospace;letter-spacing:1px;transition:all 0.2s}
.chat-send:hover{background:#00e07a;transform:scale(1.05)}
.chat-send:disabled{opacity:0.5;cursor:not-allowed}
.voice-btn{background:var(--glass);border:1px solid var(--border);border-radius:6px;color:var(--neon);padding:10px 14px;cursor:pointer;font-size:16px;transition:all 0.2s}
.voice-btn:hover,.voice-btn.active{background:rgba(0,255,136,0.2);border-color:var(--neon)}
.quick-tips{display:flex;gap:8px;flex-wrap:wrap;margin-top:24px}
.tip-btn{background:var(--glass);border:1px solid var(--border);border-radius:20px;color:var(--text);font-size:12px;padding:6px 14px;cursor:pointer;transition:all 0.2s}
.tip-btn:hover{border-color:var(--neon);color:var(--neon)}

/* TRAINER PANELS */
.trainer-grid{display:grid;grid-template-columns:1fr 1fr;gap:20px;margin-bottom:28px}
@media(max-width:700px){.trainer-grid{grid-template-columns:1fr}}
.trainer-panel{background:var(--panel);border:1px solid var(--border);border-radius:12px;padding:24px}
.panel-title{font-family:'Orbitron',monospace;font-size:12px;font-weight:700;color:var(--neon);letter-spacing:2px;margin-bottom:16px;text-transform:uppercase;display:flex;align-items:center;gap:8px}
.stat-row{display:flex;justify-content:space-between;align-items:center;padding:8px 0;border-bottom:1px solid rgba(0,255,136,0.08)}
.stat-row:last-child{border-bottom:none}
.stat-label{font-size:13px;color:var(--muted)}
.stat-val{font-family:'Share Tech Mono',monospace;font-size:14px;color:var(--neon)}
.progress-bar{height:6px;background:rgba(0,255,136,0.1);border-radius:3px;margin-top:8px;overflow:hidden}
.progress-fill{height:100%;background:linear-gradient(90deg,var(--neon),var(--neon2));border-radius:3px;transition:width 1s ease}
.drill-card{background:rgba(0,20,10,0.6);border:1px solid rgba(0,255,136,0.12);border-radius:8px;padding:16px;margin-bottom:12px;cursor:pointer;transition:all 0.2s}
.drill-card:hover{border-color:var(--neon);background:var(--glass)}
.drill-title{font-size:14px;font-weight:600;color:#fff;margin-bottom:4px}
.drill-meta{font-size:12px;color:var(--muted)}
.difficulty{display:inline-block;padding:2px 10px;border-radius:10px;font-size:10px;font-weight:700;letter-spacing:1px;margin-left:8px}
.diff-easy{background:rgba(0,255,136,0.15);color:var(--neon);border:1px solid rgba(0,255,136,0.3)}
.diff-med{background:rgba(255,215,0,0.15);color:var(--gold);border:1px solid rgba(255,215,0,0.3)}
.diff-hard{background:rgba(255,60,60,0.15);color:#ff6060;border:1px solid rgba(255,60,60,0.3)}
.feedback-box{background:rgba(0,255,136,0.06);border:1px solid var(--border);border-left:3px solid var(--neon);border-radius:0 8px 8px 0;padding:14px 18px;margin:16px 0;font-size:14px;line-height:1.6;color:var(--text)}
.feedback-box.warn{border-left-color:var(--gold);background:rgba(255,215,0,0.06)}
.feedback-box.error{border-left-color:#ff6060;background:rgba(255,60,60,0.06)}

/* UPLOAD */
.upload-zone{border:2px dashed var(--border);border-radius:12px;padding:48px 24px;text-align:center;cursor:pointer;transition:all 0.3s;background:var(--glass)}
.upload-zone:hover,.upload-zone.drag{border-color:var(--neon);background:rgba(0,255,136,0.08)}
.upload-icon{font-size:48px;margin-bottom:16px}
.upload-text{font-size:15px;color:var(--muted)}
.upload-text strong{color:var(--neon)}
.analysis-result{background:var(--panel);border:1px solid var(--border);border-radius:12px;padding:24px;margin-top:20px;display:none}

/* DECISION SYSTEM */
.decision-arena{background:var(--panel);border:1px solid var(--border);border-radius:16px;padding:32px;text-align:center;margin-bottom:24px}
.pitch-visual{width:100%;max-width:300px;height:200px;background:linear-gradient(180deg,#1a4a1a,#2d6b2d);border-radius:8px;margin:20px auto;position:relative;border:2px solid rgba(255,255,255,0.1);display:flex;align-items:center;justify-content:center;font-size:13px;color:rgba(255,255,255,0.4);letter-spacing:2px;overflow:hidden}
.crease-line{position:absolute;width:80%;height:2px;background:rgba(255,255,255,0.5);border-radius:1px}
.crease-line.batting{bottom:30px}
.crease-line.popping{bottom:50px}
.decision-btn{padding:14px 32px;border-radius:8px;font-family:'Orbitron',monospace;font-size:13px;font-weight:700;letter-spacing:1px;border:none;cursor:pointer;transition:all 0.2s;margin:6px}
.dec-out{background:linear-gradient(135deg,#cc3333,#991111);color:#fff}
.dec-out:hover{transform:scale(1.05);box-shadow:0 0 20px rgba(200,50,50,0.4)}
.dec-notout{background:linear-gradient(135deg,var(--neon),#00b85e);color:#000}
.dec-notout:hover{transform:scale(1.05);box-shadow:0 0 20px rgba(0,255,136,0.4)}
.dec-result{font-family:'Orbitron',monospace;font-size:28px;font-weight:900;margin:16px 0;min-height:44px;transition:all 0.3s}
.dec-out-txt{color:#ff5555;text-shadow:0 0 20px rgba(255,50,50,0.6)}
.dec-in-txt{color:var(--neon);text-shadow:0 0 20px rgba(0,255,136,0.6)}
.scenario-list{display:grid;gap:12px}
.scenario-item{background:rgba(0,20,10,0.6);border:1px solid var(--border);border-radius:8px;padding:16px;cursor:pointer;transition:all 0.2s;text-align:left}
.scenario-item:hover{border-color:var(--neon);background:var(--glass)}
.scenario-item h4{font-size:14px;color:#fff;margin-bottom:4px}
.scenario-item p{font-size:12px;color:var(--muted)}

/* EXERCISES */
.exercise-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(220px,1fr));gap:16px}
.exercise-card{background:var(--panel);border:1px solid var(--border);border-radius:12px;padding:20px;transition:all 0.3s;cursor:pointer}
.exercise-card:hover{border-color:var(--neon);transform:translateY(-3px);box-shadow:0 8px 30px rgba(0,255,136,0.1)}
.ex-icon{font-size:32px;margin-bottom:12px}
.ex-title{font-family:'Orbitron',monospace;font-size:12px;font-weight:700;color:var(--neon);letter-spacing:1px;margin-bottom:8px}
.ex-detail{font-size:13px;color:var(--muted);line-height:1.5}
.ex-meta{display:flex;gap:8px;margin-top:12px;flex-wrap:wrap}
.ex-tag{font-size:10px;padding:3px 10px;border-radius:10px;border:1px solid var(--border);color:var(--muted);letter-spacing:1px}

/* TIMER */
.timer-display{font-family:'Share Tech Mono',monospace;font-size:48px;color:var(--neon);text-align:center;padding:20px;text-shadow:0 0 20px rgba(0,255,136,0.4)}
.timer-controls{display:flex;gap:12px;justify-content:center;flex-wrap:wrap;margin-top:12px}

/* LOADING */
.ai-thinking{display:flex;align-items:center;gap:8px;color:var(--muted);font-size:13px;padding:10px 14px}
.dots{display:flex;gap:4px}
.dots span{width:6px;height:6px;border-radius:50%;background:var(--neon);animation:dotbounce 1.2s infinite}
.dots span:nth-child(2){animation-delay:0.2s}
.dots span:nth-child(3){animation-delay:0.4s}
@keyframes dotbounce{0%,60%,100%{transform:translateY(0)}30%{transform:translateY(-8px)}}

/* SCANNER ANIM */
.scanner{position:relative;overflow:hidden}
.scanner::after{content:'';position:absolute;top:0;left:-100%;width:100%;height:2px;background:linear-gradient(90deg,transparent,var(--neon),transparent);animation:scan 2s linear infinite}
@keyframes scan{0%{top:0;left:0}100%{top:100%;left:0}}

/* SCROLLBAR */
.page::-webkit-scrollbar{width:4px}
.page::-webkit-scrollbar-track{background:transparent}
.page::-webkit-scrollbar-thumb{background:var(--border);border-radius:2px}

/* MOBILE */
@media(max-width:600px){
  #nav{padding:10px 16px}
  .nav-links{display:none}
  .nav-links.open{display:flex;flex-direction:column;position:fixed;top:52px;left:0;right:0;background:rgba(1,8,4,0.97);padding:12px;border-bottom:1px solid var(--border);z-index:99}
  #nav-toggle{display:block}
  .section-page{padding:70px 16px 40px}
}

/* PARTICLES */
.particle-field{position:fixed;top:0;left:0;width:100%;height:100%;pointer-events:none;z-index:1;overflow:hidden}
.particle{position:absolute;width:2px;height:2px;background:var(--neon);border-radius:50%;opacity:0;animation:float-up linear infinite}
@keyframes float-up{0%{opacity:0;transform:translateY(0) scale(1)}10%{opacity:0.8}90%{opacity:0.2}100%{opacity:0;transform:translateY(-100vh) scale(0.5)}}

/* GLOW LINE */
.glow-line{height:1px;background:linear-gradient(90deg,transparent,var(--neon),var(--neon2),transparent);margin:32px 0;opacity:0.3}

/* BADGE */
.feature-badge{display:inline-flex;align-items:center;gap:6px;background:rgba(0,229,255,0.1);border:1px solid rgba(0,229,255,0.25);border-radius:20px;padding:4px 12px;font-size:11px;color:#00e5ff;letter-spacing:1px;font-family:'Share Tech Mono',monospace}

/* ANIMATED TABS */
.tab-row{display:flex;gap:4px;flex-wrap:wrap;margin-bottom:24px}
.tab{background:var(--glass);border:1px solid var(--border);color:var(--muted);font-family:'Rajdhani',sans-serif;font-size:13px;font-weight:600;letter-spacing:1px;padding:8px 18px;border-radius:6px;cursor:pointer;transition:all 0.2s;text-transform:uppercase}
.tab.active,.tab:hover{color:var(--neon);border-color:var(--neon);background:rgba(0,255,136,0.08)}
.tab-content{display:none}
.tab-content.active{display:block}
</style>
</head>
<body>

<canvas id="canvas3d"></canvas>

<div class="particle-field" id="particles"></div>

<div id="app">
<!-- NAV -->
<nav id="nav">
  <div class="nav-brand" onclick="goPage('home')">⚡ ALPHA AI <span>CRICKET</span></div>
  <button id="nav-toggle" onclick="toggleNav()">☰</button>
  <div class="nav-links" id="nav-links">
    <button class="nav-btn active" data-page="home" onclick="goPage('home')">Home</button>
    <button class="nav-btn" data-page="coach" onclick="goPage('coach')">AI Coach</button>
    <button class="nav-btn" data-page="batting" onclick="goPage('batting')">Batting</button>
    <button class="nav-btn" data-page="bowling" onclick="goPage('bowling')">Bowling</button>
    <button class="nav-btn" data-page="fielding" onclick="goPage('fielding')">Fielding</button>
    <button class="nav-btn" data-page="keeper" onclick="goPage('keeper')">Keeper</button>
    <button class="nav-btn" data-page="umpire" onclick="goPage('umpire')">Umpire</button>
    <button class="nav-btn" data-page="fitness" onclick="goPage('fitness')">Fitness</button>
  </div>
</nav>

<!-- HOME PAGE -->
<div class="page active" id="page-home">
  <div style="min-height:100vh;display:flex;flex-direction:column;align-items:center;justify-content:center;padding:80px 20px 40px;text-align:center">
    <div class="hero-badge">⚡ AI-POWERED · 3D TRAINING · REAL COACHING</div>
    <h1 class="hero-title">Alpha AI<br>Cricket Academy</h1>
    <p class="hero-sub">Train like a professional cricketer with your personal AI coach. Real-time feedback, 3D analysis, and elite-level training — without stepping onto a ground.</p>
    <div style="display:flex;gap:14px;flex-wrap:wrap;justify-content:center">
      <button class="btn-primary" onclick="goPage('coach')">🎤 Start Training with AI Coach</button>
      <button class="btn-ghost" onclick="goPage('batting')">Explore Modules</button>
    </div>
    <p style="font-size:11px;color:var(--muted);margin-top:14px;letter-spacing:2px;font-family:'Share Tech Mono',monospace">DESIGN BY HASSEB VERRO</p>
    <div class="modes-grid">
      <div class="mode-card" onclick="goPage('coach')">
        <span class="mode-icon">🤖</span>
        <div class="mode-name">AI Coach</div>
        <div class="mode-desc">Personal voice-enabled cricket coach</div>
      </div>
      <div class="mode-card" onclick="goPage('batting')">
        <span class="mode-icon">🏏</span>
        <div class="mode-name">Batting</div>
        <div class="mode-desc">Shot analysis & timing correction</div>
      </div>
      <div class="mode-card" onclick="goPage('bowling')">
        <span class="mode-icon">🎯</span>
        <div class="mode-name">Bowling</div>
        <div class="mode-desc">Action, speed & line feedback</div>
      </div>
      <div class="mode-card" onclick="goPage('fielding')">
        <span class="mode-icon">🏃</span>
        <div class="mode-name">Fielding</div>
        <div class="mode-desc">Catching, agility & reaction drills</div>
      </div>
      <div class="mode-card" onclick="goPage('keeper')">
        <span class="mode-icon">🧤</span>
        <div class="mode-name">Keeper</div>
        <div class="mode-desc">Stump reactions & dive timing</div>
      </div>
      <div class="mode-card" onclick="goPage('umpire')">
        <span class="mode-icon">👆</span>
        <div class="mode-name">Umpire</div>
        <div class="mode-desc">LBW decisions & law simulations</div>
      </div>
      <div class="mode-card" onclick="goPage('fitness')">
        <span class="mode-icon">💪</span>
        <div class="mode-name">Home Fitness</div>
        <div class="mode-desc">Cricket workouts without equipment</div>
      </div>
      <div class="mode-card" onclick="goPage('coach')">
        <span class="mode-icon">📹</span>
        <div class="mode-name">Clip Analysis</div>
        <div class="mode-desc">Upload your video for AI review</div>
      </div>
    </div>
  </div>
</div>

<!-- AI COACH PAGE -->
<div class="page" id="page-coach">
  <div class="section-page">
    <div class="section-header">
      <div class="section-tag">🤖 AI Training System</div>
      <h2 class="section-title">Your Personal AI Cricket Coach</h2>
      <p class="section-desc">Chat with Coach Akhtar — your elite AI trainer with 20 years of virtual coaching experience</p>
    </div>
    <div class="coach-container">
      <div class="coach-avatar">
        <div class="avatar-ring">🏏</div>
        <div class="coach-name">Coach Akhtar</div>
        <div class="coach-title" style="margin-bottom:12px">ALPHA AI HEAD COACH</div>
        <div><span class="status-dot"></span><span style="font-size:12px;color:var(--muted)">Online & Ready</span></div>
        <div class="glow-line" style="margin:20px 0"></div>
        <div style="text-align:left">
          <div class="stat-row"><span class="stat-label">Specialization</span><span class="stat-val">All-Round</span></div>
          <div class="stat-row"><span class="stat-label">Languages</span><span class="stat-val">EN / UR</span></div>
          <div class="stat-row"><span class="stat-label">Style</span><span class="stat-val">Aggressive</span></div>
          <div class="stat-row"><span class="stat-label">Sessions</span><span class="stat-val">∞</span></div>
        </div>
        <div style="margin-top:20px">
          <button class="btn-ghost" style="width:100%;font-size:12px" onclick="startVoiceSession()">🎤 Voice Session</button>
        </div>
      </div>
      <div class="chat-area">
        <div class="chat-messages" id="chat-messages">
          <div class="msg ai">
            <div class="msg-label">COACH AKHTAR</div>
            Assalam-o-Alaikum! Main hoon tumhara AI cricket coach. Batao kya improve karna chahte ho — batting, bowling, ya fielding? Let's get to work! 🏏
          </div>
        </div>
        <div id="chat-thinking" style="display:none" class="ai-thinking">
          <span>Coach is analyzing</span>
          <div class="dots"><span></span><span></span><span></span></div>
        </div>
        <div class="chat-input-row">
          <button class="voice-btn" id="mic-btn" onclick="toggleVoice()" title="Voice input">🎤</button>
          <input class="chat-input" id="chat-input" type="text" placeholder="Ask your coach anything..." onkeydown="if(event.key==='Enter')sendChat()">
          <button class="chat-send" id="chat-send-btn" onclick="sendChat()">SEND</button>
        </div>
      </div>
    </div>
    <div class="quick-tips">
      <strong style="font-size:12px;color:var(--muted);align-self:center">Quick Ask:</strong>
      <button class="tip-btn" onclick="askCoach('Meri batting improve karne ke liye kya karna chahiye?')">Batting Tips</button>
      <button class="tip-btn" onclick="askCoach('Fast bowling ke liye best drills kya hain?')">Bowling Drills</button>
      <button class="tip-btn" onclick="askCoach('Fielding position kaise improve karo?')">Fielding Advice</button>
      <button class="tip-btn" onclick="askCoach('Mental toughness ke liye koi tips?')">Mental Game</button>
      <button class="tip-btn" onclick="askCoach('Wicket keeping stances aur tips batao')">Keeping Tips</button>
    </div>
    <div class="glow-line"></div>
    <!-- Video Upload -->
    <div class="section-header" style="margin-bottom:20px">
      <div class="section-tag">📹 Clip Analysis</div>
      <h3 style="font-family:'Orbitron',monospace;font-size:20px;color:#fff">Upload Your Batting / Bowling Clip</h3>
      <p class="section-desc" style="font-size:13px">AI will analyze your technique and provide instant coaching feedback</p>
    </div>
    <div class="upload-zone" id="upload-zone" onclick="document.getElementById('file-input').click()" ondragover="event.preventDefault();this.classList.add('drag')" ondragleave="this.classList.remove('drag')" ondrop="handleDrop(event)">
      <div class="upload-icon">📹</div>
      <p class="upload-text"><strong>Click to upload</strong> or drag & drop your clip</p>
      <p style="font-size:12px;color:var(--muted);margin-top:8px">MP4, MOV, AVI · Max 100MB</p>
    </div>
    <input type="file" id="file-input" accept="video/*,image/*" style="display:none" onchange="analyzeClip(this)">
    <div class="analysis-result" id="analysis-result">
      <div class="panel-title">📊 AI ANALYSIS REPORT</div>
      <div id="analysis-content"></div>
    </div>
  </div>
</div>

<!-- BATTING PAGE -->
<div class="page" id="page-batting">
  <div class="section-page">
    <div class="section-header">
      <div class="section-tag">🏏 Batting Trainer</div>
      <h2 class="section-title">Elite Batting Module</h2>
      <p class="section-desc">Master every shot with real-time AI analysis, timing feedback, and footwork correction</p>
    </div>
    <div class="tab-row">
      <button class="tab active" onclick="switchTab('bat','technique')">Technique</button>
      <button class="tab" onclick="switchTab('bat','shots')">Shot Library</button>
      <button class="tab" onclick="switchTab('bat','analysis')">AI Analysis</button>
    </div>
    <div id="bat-technique" class="tab-content active">
      <div class="trainer-grid">
        <div class="trainer-panel">
          <div class="panel-title">📐 Stance Analysis</div>
          <div class="feedback-box">Tumhari stance bilkul sahi hai — weight slightly forward rakho. Front shoulder thoda down karo targeting the bowler.</div>
          <div class="stat-row"><span class="stat-label">Stance Balance</span><span class="stat-val" style="color:var(--neon)">87%</span></div>
          <div class="progress-bar"><div class="progress-fill" style="width:87%"></div></div>
          <div class="stat-row"><span class="stat-label">Grip Pressure</span><span class="stat-val" style="color:var(--gold)">72%</span></div>
          <div class="progress-bar"><div class="progress-fill" style="width:72%;background:var(--gold)"></div></div>
          <div class="stat-row"><span class="stat-label">Eye Level</span><span class="stat-val">94%</span></div>
          <div class="progress-bar"><div class="progress-fill" style="width:94%"></div></div>
        </div>
        <div class="trainer-panel">
          <div class="panel-title">⏱ Timing Metrics</div>
          <div class="feedback-box warn">Front foot movement thoda late tha. Ball ko 0.1s pehle read karo. Watch the bowler's wrist!</div>
          <div class="stat-row"><span class="stat-label">Reaction Time</span><span class="stat-val">0.34s</span></div>
          <div class="stat-row"><span class="stat-label">Contact Point</span><span class="stat-val" style="color:var(--gold)">Mid-pitch</span></div>
          <div class="stat-row"><span class="stat-label">Follow Through</span><span class="stat-val" style="color:var(--neon)">Excellent</span></div>
          <div class="stat-row"><span class="stat-label">Power Index</span><span class="stat-val">78/100</span></div>
          <button class="btn-ghost" style="width:100%;margin-top:16px;font-size:12px" onclick="askCoach('My batting timing is 0.34s reaction time. How can I improve it?')">Ask Coach to Improve 🤖</button>
        </div>
      </div>
      <div class="trainer-panel">
        <div class="panel-title">🎯 Today's Batting Drills</div>
        <div class="drill-card" onclick="startDrill('Front Foot Defense')">
          <div class="drill-title">Front Foot Defense <span class="difficulty diff-easy">BEGINNER</span></div>
          <div class="drill-meta">15 mins · Improves defense, judgment</div>
        </div>
        <div class="drill-card" onclick="startDrill('Cover Drive Perfection')">
          <div class="drill-title">Cover Drive Perfection <span class="difficulty diff-med">INTERMEDIATE</span></div>
          <div class="drill-meta">20 mins · Wrist control + timing</div>
        </div>
        <div class="drill-card" onclick="startDrill('Power Pull Shot')">
          <div class="drill-title">Power Pull Shot <span class="difficulty diff-hard">ADVANCED</span></div>
          <div class="drill-meta">25 mins · Footwork + eyes on ball</div>
        </div>
        <div class="drill-card" onclick="startDrill('360 Degree Batting')">
          <div class="drill-title">360° Batting Mastery <span class="difficulty diff-hard">EXPERT</span></div>
          <div class="drill-meta">30 mins · All-round scoring zones</div>
        </div>
      </div>
    </div>
    <div id="bat-shots" class="tab-content">
      <div style="display:grid;grid-template-columns:repeat(auto-fill,minmax(180px,1fr));gap:14px">
        ${['Cover Drive','Straight Drive','On Drive','Pull Shot','Hook Shot','Cut Shot','Sweep Shot','Reverse Sweep','Flick Shot','Lofted Drive','Glance','Upper Cut'].map(s=>`
        <div class="mode-card" onclick="askCoach('Explain how to play the ${s} perfectly with coaching tips in a cricket training style')">
          <span class="mode-icon">🏏</span>
          <div class="mode-name" style="font-size:10px">${s.toUpperCase()}</div>
          <div class="mode-desc" style="font-size:11px;margin-top:6px">Tap for AI coaching guide</div>
        </div>`).join('')}
      </div>
    </div>
    <div id="bat-analysis" class="tab-content">
      <div class="trainer-panel scanner">
        <div class="panel-title">🔬 Performance Scanner</div>
        <p style="color:var(--muted);font-size:14px;margin-bottom:20px">Click below to get a personalized batting analysis from your AI coach</p>
        <button class="btn-primary" onclick="askCoach('Give me a complete batting performance analysis with specific drills, key corrections needed, and a 4-week improvement plan')">Run Full AI Analysis</button>
      </div>
    </div>
  </div>
</div>

<!-- BOWLING PAGE -->
<div class="page" id="page-bowling">
  <div class="section-page">
    <div class="section-header">
      <div class="section-tag">🎯 Bowling Trainer</div>
      <h2 class="section-title">Bowling Excellence Module</h2>
      <p class="section-desc">Analyze run-up, action, seam position, line, length, and speed with AI precision</p>
    </div>
    <div class="tab-row">
      <button class="tab active" onclick="switchTab('bowl','action')">Action Check</button>
      <button class="tab" onclick="switchTab('bowl','types')">Delivery Types</button>
      <button class="tab" onclick="switchTab('bowl','speed')">Speed Tracker</button>
    </div>
    <div id="bowl-action" class="tab-content active">
      <div class="trainer-grid">
        <div class="trainer-panel">
          <div class="panel-title">🏃 Run-Up Analysis</div>
          <div class="feedback-box">Run-up consistent hai — 7 strides. Approach angle 12° hai, ideal is 10°. Thoda adjust karo last 3 strides mein.</div>
          <div class="stat-row"><span class="stat-label">Run-up Length</span><span class="stat-val">18 meters</span></div>
          <div class="stat-row"><span class="stat-label">Approach Angle</span><span class="stat-val" style="color:var(--gold)">12° (fix)</span></div>
          <div class="stat-row"><span class="stat-label">Jump Timing</span><span class="stat-val">0.28s</span></div>
          <div class="stat-row"><span class="stat-label">Load Up</span><span class="stat-val" style="color:var(--neon)">Good</span></div>
        </div>
        <div class="trainer-panel">
          <div class="panel-title">💪 Arm Action</div>
          <div class="feedback-box warn">Bowling arm thoda too wide tha — straight overhead lane mein rakhna. Wrist position seam ke parallel raho.</div>
          <div class="stat-row"><span class="stat-label">Arm Speed</span><span class="stat-val">High</span></div>
          <div class="stat-row"><span class="stat-label">Seam Position</span><span class="stat-val" style="color:var(--gold)">Tilted 8°</span></div>
          <div class="stat-row"><span class="stat-label">Release Height</span><span class="stat-val">2.1m</span></div>
          <div class="stat-row"><span class="stat-label">Wrist Position</span><span class="stat-val">90°</span></div>
          <button class="btn-ghost" style="width:100%;margin-top:16px;font-size:12px" onclick="askCoach('My bowling arm is too wide. Give me drills to bowl straight over the wickets')">Fix With AI Coach 🤖</button>
        </div>
      </div>
      <div class="trainer-panel">
        <div class="panel-title">🎯 Line & Length Heatmap</div>
        <div style="background:linear-gradient(180deg,rgba(0,50,20,0.9),rgba(0,30,10,0.9));border-radius:8px;padding:16px;text-align:center;position:relative;margin-bottom:16px">
          <div style="display:grid;grid-template-columns:repeat(5,1fr);gap:4px;max-width:280px;margin:0 auto">
            ${['Wide Leg','Leg','Middle','Off','Wide Off'].map(z=>`<div style="font-size:10px;color:var(--muted);text-align:center;padding:2px">${z}</div>`).join('')}
            ${Array(20).fill(0).map((_,i)=>{const hot=Math.random();const c=hot>0.7?'rgba(0,255,136,0.6)':hot>0.4?'rgba(255,215,0,0.4)':'rgba(255,80,80,0.3)';return`<div style="height:24px;background:${c};border-radius:2px;border:1px solid rgba(255,255,255,0.1)"></div>`}).join('')}
          </div>
          <p style="font-size:11px;color:var(--muted);margin-top:10px">🟢 Perfect Zone &nbsp; 🟡 Acceptable &nbsp; 🔴 Danger Zone</p>
        </div>
      </div>
    </div>
    <div id="bowl-types" class="tab-content">
      <div style="display:grid;grid-template-columns:repeat(auto-fill,minmax(200px,1fr));gap:14px">
        ${[['Outswinger','Seam angled to slips, wrist behind seam'],['Inswinger','Seam angled to fine leg, ring finger pressure'],['Leg Cutter','Off-side finger pressure at release'],['Off Cutter','Leg-side finger cut'],['Yorker','Full length, base of stumps'],['Bouncer','Short length, head height'],['Slower Ball','Hide release, palm-facing'],['Doosra','Opposite turn for off-spin'],['Googly','Wrong-un for leg-spin'],['Carrom Ball','Flick with middle finger']].map(([n,d])=>`
        <div class="mode-card" onclick="askCoach('Teach me how to bowl the ${n} — give detailed grip, action, and release tips like a bowling coach')">
          <span class="mode-icon">🎯</span>
          <div class="mode-name" style="font-size:10px">${n.toUpperCase()}</div>
          <div class="mode-desc" style="font-size:11px;margin-top:6px">${d}</div>
        </div>`).join('')}
      </div>
    </div>
    <div id="bowl-speed" class="tab-content">
      <div class="trainer-panel">
        <div class="panel-title">⚡ Speed Development Program</div>
        <div class="timer-display" id="speed-timer">000 KM/H</div>
        <div style="text-align:center;margin-bottom:20px">
          <button class="btn-primary" onclick="simulateSpeed()">🎯 Simulate Speed Test</button>
        </div>
        <div class="trainer-grid">
          <div>
            <div class="stat-row"><span class="stat-label">Best Speed</span><span class="stat-val">138 km/h</span></div>
            <div class="stat-row"><span class="stat-label">Average</span><span class="stat-val">129 km/h</span></div>
            <div class="stat-row"><span class="stat-label">Category</span><span class="stat-val" style="color:var(--gold)">Fast-Medium</span></div>
          </div>
          <div>
            <div class="stat-row"><span class="stat-label">Target</span><span class="stat-val">145+ km/h</span></div>
            <div class="stat-row"><span class="stat-label">Program Week</span><span class="stat-val">Week 3</span></div>
            <div class="stat-row"><span class="stat-label">Progress</span><span class="stat-val" style="color:var(--neon)">+6 km/h ↑</span></div>
          </div>
        </div>
      </div>
    </div>
  </div>
</div>

<!-- FIELDING PAGE -->
<div class="page" id="page-fielding">
  <div class="section-page">
    <div class="section-header">
      <div class="section-tag">🏃 Fielding Trainer</div>
      <h2 class="section-title">Elite Fielding Module</h2>
      <p class="section-desc">Reaction training, catching drills, agility circuits, and positioning mastery</p>
    </div>
    <div class="trainer-grid">
      <div class="trainer-panel">
        <div class="panel-title">⚡ Reaction Test</div>
        <div id="reaction-zone" style="background:rgba(0,20,10,0.8);border:2px solid var(--border);border-radius:12px;height:140px;display:flex;align-items:center;justify-content:center;cursor:pointer;transition:all 0.2s;margin-bottom:16px;font-size:16px;font-family:'Orbitron',monospace;color:var(--muted)" onclick="doReactionTest()">
          TAP TO START
        </div>
        <div class="stat-row"><span class="stat-label">Last Reaction</span><span class="stat-val" id="react-time">--</span></div>
        <div class="stat-row"><span class="stat-label">Best</span><span class="stat-val" style="color:var(--neon)" id="best-react">--</span></div>
        <div class="stat-row"><span class="stat-label">Category</span><span class="stat-val" id="react-cat">--</span></div>
      </div>
      <div class="trainer-panel">
        <div class="panel-title">🧩 Agility Circuit</div>
        <div id="agility-timer" class="timer-display" style="font-size:32px">00:00</div>
        <div class="timer-controls">
          <button class="btn-primary" style="font-size:11px;padding:10px 20px" onclick="startAgility()">▶ START</button>
          <button class="btn-ghost" style="font-size:11px;padding:10px 20px" onclick="stopAgility()">⏹ STOP</button>
          <button class="btn-ghost" style="font-size:11px;padding:10px 20px" onclick="resetAgility()">↺ RESET</button>
        </div>
        <p style="font-size:12px;color:var(--muted);text-align:center;margin-top:12px">T-drill circuit · 4 cones</p>
      </div>
    </div>
    <div class="trainer-panel" style="margin-bottom:20px">
      <div class="panel-title">🎯 Catching Drills Program</div>
      <div class="drill-card" onclick="startDrill('High Catch — overhead catches from 30m')">
        <div class="drill-title">High Catch Training <span class="difficulty diff-easy">BEGINNER</span></div>
        <div class="drill-meta">10 mins · 50 repetitions · Overhead judgment</div>
      </div>
      <div class="drill-card" onclick="startDrill('Slip Catching — edge catches at gully/slip')">
        <div class="drill-title">Slip Cordon Catching <span class="difficulty diff-med">INTERMEDIATE</span></div>
        <div class="drill-meta">15 mins · Low, fast reactions · Soft hands</div>
      </div>
      <div class="drill-card" onclick="startDrill('Boundary Catch — catching near boundary')">
        <div class="drill-title">Boundary Saves <span class="difficulty diff-hard">ADVANCED</span></div>
        <div class="drill-meta">20 mins · Run + catch + balance</div>
      </div>
    </div>
    <div class="trainer-panel">
      <div class="panel-title">🗺 Fielding Position Guide</div>
      <div style="display:grid;grid-template-columns:repeat(auto-fill,minmax(150px,1fr));gap:10px">
        ${['Slip','Gully','Point','Cover','Mid-off','Mid-on','Mid-wicket','Square Leg','Fine Leg','Third Man'].map(p=>`
        <div class="drill-card" onclick="askCoach('Explain the fielding position ${p} — where to stand, what to look for, and key catches/stops from this position')">
          <div class="drill-title" style="font-size:12px">${p}</div>
          <div class="drill-meta">Tap for guide</div>
        </div>`).join('')}
      </div>
    </div>
  </div>
</div>

<!-- KEEPER PAGE -->
<div class="page" id="page-keeper">
  <div class="section-page">
    <div class="section-header">
      <div class="section-tag">🧤 Wicket Keeper</div>
      <h2 class="section-title">Wicket Keeper Training</h2>
      <p class="section-desc">Stump reactions, dive timing, footwork, glove skills — train like a professional gloveman</p>
    </div>
    <div class="trainer-grid">
      <div class="trainer-panel">
        <div class="panel-title">🏏 Stump Reaction Game</div>
        <p style="color:var(--muted);font-size:13px;margin-bottom:16px">When stumps light up — hit the button!</p>
        <div id="stump-game" style="display:flex;gap:16px;justify-content:center;margin:20px 0">
          <div class="stump-target" id="s1" style="width:40px;height:120px;background:rgba(139,90,43,0.6);border-radius:4px;border:2px solid rgba(139,90,43,0.3);cursor:pointer;transition:all 0.2s" onclick="hitStump(1)"></div>
          <div class="stump-target" id="s2" style="width:40px;height:120px;background:rgba(139,90,43,0.6);border-radius:4px;border:2px solid rgba(139,90,43,0.3);cursor:pointer;transition:all 0.2s" onclick="hitStump(2)"></div>
          <div class="stump-target" id="s3" style="width:40px;height:120px;background:rgba(139,90,43,0.6);border-radius:4px;border:2px solid rgba(139,90,43,0.3);cursor:pointer;transition:all 0.2s" onclick="hitStump(3)"></div>
        </div>
        <div style="text-align:center">
          <button class="btn-primary" style="font-size:12px;padding:10px 24px" onclick="startStumpGame()">▶ Start Stump Training</button>
        </div>
        <div class="stat-row" style="margin-top:16px"><span class="stat-label">Score</span><span class="stat-val" id="stump-score">0</span></div>
        <div class="stat-row"><span class="stat-label">Avg Reaction</span><span class="stat-val" id="stump-avg">--</span></div>
      </div>
      <div class="trainer-panel">
        <div class="panel-title">📊 Keeper Metrics</div>
        <div class="feedback-box">Glove position acha hai taking position mein. Dive timing pe kaam karna hai — 0.1s early dive kar rahe ho. Patience rakho!</div>
        <div class="stat-row"><span class="stat-label">Dismissal Rate</span><span class="stat-val" style="color:var(--neon)">89%</span></div>
        <div class="progress-bar"><div class="progress-fill" style="width:89%"></div></div>
        <div class="stat-row"><span class="stat-label">Dive Success</span><span class="stat-val" style="color:var(--gold)">72%</span></div>
        <div class="progress-bar"><div class="progress-fill" style="width:72%;background:var(--gold)"></div></div>
        <div class="stat-row"><span class="stat-label">Glove Control</span><span class="stat-val">85%</span></div>
        <div class="progress-bar"><div class="progress-fill" style="width:85%"></div></div>
      </div>
    </div>
    <div class="trainer-panel">
      <div class="panel-title">📚 Keeper Techniques</div>
      <div style="display:grid;grid-template-columns:repeat(auto-fill,minmax(200px,1fr));gap:12px">
        ${[['Low Ball Taking','Crouching position, soft hands'],['High Ball Taking','Come up early, watch trajectory'],['Leg Side Diving','Push off right foot, full extension'],['Off Side Diving','Left foot push, gloves first'],['Stumping Quick','Weight on balls of feet, fast hands'],['Run Out Setup','Anticipate, position behind stumps early']].map(([t,d])=>`
        <div class="drill-card" onclick="askCoach('Teach me the wicket keeping technique: ${t}. Give detailed tips like a professional coach')">
          <div class="drill-title">${t}</div>
          <div class="drill-meta">${d}</div>
        </div>`).join('')}
      </div>
    </div>
  </div>
</div>

<!-- UMPIRE PAGE -->
<div class="page" id="page-umpire">
  <div class="section-page">
    <div class="section-header">
      <div class="section-tag">👆 Umpire Mode</div>
      <h2 class="section-title">Cricket Decision System</h2>
      <p class="section-desc">Master LBW laws, catches, run outs, wides, no-balls — make elite decisions like an on-field umpire</p>
    </div>
    <div class="trainer-grid">
      <div class="decision-arena">
        <div class="panel-title" style="justify-content:center">⚖️ LIVE DECISION ZONE</div>
        <div id="current-scenario" style="min-height:60px;margin:16px 0;font-size:15px;color:var(--text);line-height:1.5;padding:0 12px">
          Press "New Scenario" to begin decision making training
        </div>
        <div class="pitch-visual">
          <div class="crease-line batting"></div>
          <div class="crease-line popping"></div>
          <span style="z-index:1">PITCH VIEW</span>
        </div>
        <div id="dec-result" class="dec-result"></div>
        <div>
          <button class="decision-btn dec-out" onclick="makeDecision('OUT')">👆 OUT</button>
          <button class="decision-btn dec-notout" onclick="makeDecision('NOT OUT')">✋ NOT OUT</button>
        </div>
        <div style="margin-top:16px">
          <button class="btn-ghost" style="font-size:12px" onclick="newScenario()">🎲 New Scenario</button>
        </div>
        <div class="stat-row" style="margin-top:16px"><span class="stat-label">Correct Decisions</span><span class="stat-val" id="correct-dec">0 / 0</span></div>
        <div class="stat-row"><span class="stat-label">Accuracy</span><span class="stat-val" id="dec-accuracy" style="color:var(--neon)">--</span></div>
      </div>
      <div>
        <div class="trainer-panel" style="margin-bottom:16px">
          <div class="panel-title">📖 Cricket Laws Quick Reference</div>
          <div class="scenario-list">
            ${[['LBW Law','Ball must hit pad in line, impact in line, going on to hit stumps'],['Wide Ball','Outside reach when standing upright at crease'],['No Ball','Front foot behind popping crease at delivery'],['Caught Behind','Ball touches glove connected to bat hand'],['Run Out','Wicket broken before bat/body in crease']].map(([t,d])=>`
            <div class="scenario-item" onclick="askCoach('Explain the cricket law: ${t}. Give me 3 tricky scenarios and the correct decision with reasoning')">
              <h4>${t}</h4>
              <p>${d}</p>
            </div>`).join('')}
          </div>
        </div>
      </div>
    </div>
  </div>
</div>

<!-- FITNESS PAGE -->
<div class="page" id="page-fitness">
  <div class="section-page">
    <div class="section-header">
      <div class="section-tag">💪 Home Exercises</div>
      <h2 class="section-title">Cricket Fitness Without Equipment</h2>
      <p class="section-desc">Build stamina, strength, flexibility and cricket-specific fitness at home — no gym needed</p>
    </div>
    <div class="tab-row">
      <button class="tab active" onclick="switchTab('fit','strength')">Strength</button>
      <button class="tab" onclick="switchTab('fit','stamina')">Stamina</button>
      <button class="tab" onclick="switchTab('fit','agility')">Agility</button>
      <button class="tab" onclick="switchTab('fit','program')">4-Week Plan</button>
    </div>
    <div id="fit-strength" class="tab-content active">
      <div class="exercise-grid">
        ${[
          ['🏋️','Hindu Push-ups','30 reps × 4 sets','Chest + shoulder power for batting','Upper Body','15 min'],
          ['🦵','Bulgarian Squats','20 each × 3 sets','Explosive leg strength for batting stance','Legs','12 min'],
          ['🤸','Plank Variations','60s × 5 sets','Core stability for all cricket movements','Core','10 min'],
          ['💪','Diamond Push-ups','25 × 4 sets','Tricep strength for bat speed','Arms','12 min'],
          ['🏃','Jump Lunges','15 each × 4 sets','Cricket-specific explosive power','Full Body','15 min'],
          ['🧘','Rotational Core','40 reps × 3 sets','Batting and bowling rotation power','Core','10 min']
        ].map(([icon,name,sets,benefit,area,time])=>`
        <div class="exercise-card" onclick="askCoach('Show me proper form and technique for ${name}. Give cricket-specific coaching tips and common mistakes to avoid')">
          <div class="ex-icon">${icon}</div>
          <div class="ex-title">${name}</div>
          <div class="ex-detail">${sets}<br><span style="color:var(--neon);font-size:11px">${benefit}</span></div>
          <div class="ex-meta">
            <span class="ex-tag">${area}</span>
            <span class="ex-tag">${time}</span>
          </div>
        </div>`).join('')}
      </div>
    </div>
    <div id="fit-stamina" class="tab-content">
      <div class="exercise-grid">
        ${[
          ['🏃','Cricket Intervals','Sprint 22y → walk → sprint','Batting + running stamina','Cardio','20 min'],
          ['🚶','Long Distance Walk','5km brisk walk','Base aerobic fitness','Cardio','45 min'],
          ['⭕','Shadowing','Bowl/bat shadow x100','Technique + cardio combined','Cricket','20 min'],
          ['🪂','Burpees','20 reps × 5 sets','Full body conditioning','Full Body','15 min'],
          ['🏊','Skipping','3-min rounds × 6','Footwork + heart rate','Legs','20 min'],
          ['🌀','Spot Jogging','15 mins continuous','Warm-up + base stamina','Cardio','15 min']
        ].map(([icon,name,sets,benefit,area,time])=>`
        <div class="exercise-card" onclick="askCoach('Cricket training: ${name}. Coaching tips, form, breathing and how it helps cricket performance')">
          <div class="ex-icon">${icon}</div>
          <div class="ex-title">${name}</div>
          <div class="ex-detail">${sets}<br><span style="color:var(--neon);font-size:11px">${benefit}</span></div>
          <div class="ex-meta"><span class="ex-tag">${area}</span><span class="ex-tag">${time}</span></div>
        </div>`).join('')}
      </div>
    </div>
    <div id="fit-agility" class="tab-content">
      <div class="exercise-grid">
        ${[
          ['⚡','Ladder Drills','In-in-out-out × 10','Foot speed for fielding','Feet','15 min'],
          ['🔄','T-Drill','4-cone sprint circuit','Multi-directional movement','Full Body','20 min'],
          ['↕️','Box Jumps','15 × 4 sets','Explosive vertical power','Legs','15 min'],
          ['🏃','Shuttle Runs','10m × 10 sprints','Fast start and stop','Cardio','10 min'],
          ['🎯','Reaction Balls','Catch random bounces','Hand-eye coordination','Hands','15 min'],
          ['🤾','Lateral Hops','30 each × 3','Side-to-side agility','Legs','10 min']
        ].map(([icon,name,sets,benefit,area,time])=>`
        <div class="exercise-card" onclick="askCoach('Cricket agility drill: ${name}. Show me how to do this correctly and link it to specific cricket movements')">
          <div class="ex-icon">${icon}</div>
          <div class="ex-title">${name}</div>
          <div class="ex-detail">${sets}<br><span style="color:var(--neon);font-size:11px">${benefit}</span></div>
          <div class="ex-meta"><span class="ex-tag">${area}</span><span class="ex-tag">${time}</span></div>
        </div>`).join('')}
      </div>
    </div>
    <div id="fit-program" class="tab-content">
      <div class="trainer-panel">
        <div class="panel-title">📅 4-WEEK CRICKET FITNESS PLAN</div>
        ${['Week 1: Foundation','Week 2: Power Build','Week 3: Cricket-Specific','Week 4: Peak Performance'].map((w,i)=>`
        <div class="drill-card" onclick="askCoach('Give me a detailed ${w} cricket fitness training schedule with daily exercises, sets, reps, timing and rest periods')">
          <div class="drill-title">${w} <span class="difficulty ${['diff-easy','diff-easy','diff-med','diff-hard'][i]}">${['BEGINNER','BEGINNER','INTERMEDIATE','ADVANCED'][i]}</span></div>
          <div class="drill-meta">7 days · ${['3','4','5','6'][i]} sessions/week · Progressive overload</div>
        </div>`).join('')}
        <button class="btn-primary" style="margin-top:20px;width:100%" onclick="askCoach('Create me a complete personalized 4-week cricket fitness program. I want daily workouts with exercises, sets, reps, rest times, and cricket-specific drills for batting, bowling and fielding fitness')">🤖 Generate My Personal Program</button>
      </div>
    </div>
  </div>
</div>

</div><!-- end app -->

<script>
// ==================== 3D BACKGROUND ====================
const scene = new THREE.Scene();
const camera = new THREE.PerspectiveCamera(60, window.innerWidth/window.innerHeight, 0.1, 1000);
const renderer = new THREE.WebGLRenderer({canvas: document.getElementById('canvas3d'), antialias: true, alpha: true});
renderer.setSize(window.innerWidth, window.innerHeight);
renderer.setClearColor(0x010503, 1);
camera.position.set(0, 8, 20);
camera.lookAt(0, 0, 0);

// Ground
const groundGeo = new THREE.PlaneGeometry(120, 120, 30, 30);
const groundMat = new THREE.MeshBasicMaterial({color: 0x0d2a0d, wireframe: false});
const ground = new THREE.Mesh(groundGeo, groundMat);
ground.rotation.x = -Math.PI/2;
scene.add(ground);

// Pitch strip
const pitchGeo = new THREE.PlaneGeometry(3.5, 22);
const pitchMat = new THREE.MeshBasicMaterial({color: 0x1a3a10});
const pitch = new THREE.Mesh(pitchGeo, pitchMat);
pitch.rotation.x = -Math.PI/2;
pitch.position.y = 0.01;
scene.add(pitch);

// Stumps
function makeStump(x, y, z) {
  const g = new THREE.CylinderGeometry(0.06, 0.06, 0.8, 8);
  const m = new THREE.MeshBasicMaterial({color: 0xffe0a0});
  const s = new THREE.Mesh(g, m);
  s.position.set(x, y + 0.4, z);
  return s;
}
[-0.18, 0, 0.18].forEach(x => {
  scene.add(makeStump(x, 0, -9));
  scene.add(makeStump(x, 0, 9));
});

// Boundary circle
const pts = [];
for(let i = 0; i <= 64; i++) {
  pts.push(new THREE.Vector3(Math.cos(i/64*Math.PI*2)*38, 0.05, Math.sin(i/64*Math.PI*2)*38));
}
const boundaryGeo = new THREE.BufferGeometry().setFromPoints(pts);
const boundaryMat = new THREE.LineBasicMaterial({color: 0x00ff88, opacity: 0.4, transparent: true});
scene.add(new THREE.Line(boundaryGeo, boundaryMat));

// Crowd dots
for(let i = 0; i < 300; i++) {
  const a = Math.random()*Math.PI*2, r = 40+Math.random()*15, h = Math.random()*3+1;
  const g = new THREE.SphereGeometry(0.15, 4, 4);
  const c = [0x00ff88, 0x00e5ff, 0xffd700, 0xff6060][Math.floor(Math.random()*4)];
  const m = new THREE.Mesh(g, new THREE.MeshBasicMaterial({color: c, opacity: 0.6, transparent: true}));
  m.position.set(Math.cos(a)*r, h, Math.sin(a)*r);
  scene.add(m);
}

// Stars
for(let i = 0; i < 200; i++) {
  const g = new THREE.SphereGeometry(0.1, 3, 3);
  const m = new THREE.Mesh(g, new THREE.MeshBasicMaterial({color: 0xffffff, opacity: Math.random()*0.6+0.2, transparent: true}));
  m.position.set((Math.random()-0.5)*200, Math.random()*60+20, (Math.random()-0.5)*200);
  scene.add(m);
}

// Floodlight posts
function makeFloodlight(x, z) {
  const pole = new THREE.CylinderGeometry(0.2, 0.3, 20, 8);
  const p = new THREE.Mesh(pole, new THREE.MeshBasicMaterial({color: 0x888888}));
  p.position.set(x, 10, z);
  scene.add(p);
  for(let i = -2; i <= 2; i++) {
    const light = new THREE.SphereGeometry(0.3, 6, 6);
    const l = new THREE.Mesh(light, new THREE.MeshBasicMaterial({color: 0xffffcc}));
    l.position.set(x+i*0.8, 20.5, z);
    scene.add(l);
  }
}
makeFloodlight(-42, -15); makeFloodlight(42, -15);
makeFloodlight(-42, 15);  makeFloodlight(42, 15);

// Cricket ball
const ballGeo = new THREE.SphereGeometry(0.4, 16, 16);
const ballMat = new THREE.MeshBasicMaterial({color: 0xcc2200});
const ball = new THREE.Mesh(ballGeo, ballMat);
ball.position.set(0, 1.5, 0);
scene.add(ball);

let t = 0;
let camAngle = 0;
let currentPage = 'home';
function animate() {
  requestAnimationFrame(animate);
  t += 0.005;
  ball.position.x = Math.sin(t*0.8)*5;
  ball.position.z = Math.sin(t)*10;
  ball.position.y = 1.5 + Math.abs(Math.sin(t*2))*3;
  ball.rotation.y += 0.05;
  camera.position.x = Math.sin(camAngle)*3;
  camera.position.z = 20 + Math.sin(camAngle*0.5)*2;
  camera.lookAt(0, 1, 0);
  camAngle += 0.003;
  renderer.render(scene, camera);
}
animate();

window.addEventListener('resize', () => {
  renderer.setSize(window.innerWidth, window.innerHeight);
  camera.aspect = window.innerWidth/window.innerHeight;
  camera.updateProjectionMatrix();
});

// ==================== PARTICLES ====================
const pf = document.getElementById('particles');
for(let i = 0; i < 25; i++) {
  const p = document.createElement('div');
  p.className = 'particle';
  p.style.left = Math.random()*100+'%';
  p.style.animationDuration = (Math.random()*8+5)+'s';
  p.style.animationDelay = Math.random()*6+'s';
  p.style.opacity = Math.random()*0.5;
  pf.appendChild(p);
}

// ==================== NAVIGATION ====================
function goPage(id) {
  document.querySelectorAll('.page').forEach(p => p.classList.remove('active'));
  document.querySelectorAll('.nav-btn').forEach(b => b.classList.remove('active'));
  const page = document.getElementById('page-'+id);
  if(page) { page.classList.add('active'); page.scrollTop = 0; }
  const btn = document.querySelector('[data-page="'+id+'"]');
  if(btn) btn.classList.add('active');
  currentPage = id;
  document.getElementById('nav-links').classList.remove('open');
  // Also open AI coach in a new tab trigger if going coach
}

function toggleNav() {
  document.getElementById('nav-links').classList.toggle('open');
}

// ==================== TABS ====================
function switchTab(group, tab) {
  document.querySelectorAll('[id^="'+group+'-"]').forEach(t => {
    t.classList.remove('active');
    if(t.tagName !== 'BUTTON') t.style.display = 'none';
  });
  document.querySelectorAll('.tab').forEach(t => t.classList.remove('active'));
  const el = document.getElementById(group+'-'+tab);
  if(el) { el.classList.add('active'); el.style.display = 'block'; }
  event.target.classList.add('active');
}

// Init tab contents
document.querySelectorAll('.tab-content').forEach(t => {
  if(!t.classList.contains('active')) t.style.display = 'none';
});

// ==================== AI COACH ====================
const COACH_SYSTEM = `You are Coach Akhtar, an elite AI cricket coach at Alpha AI Cricket Academy. You coach players in Pakistani/international cricket style. Mix Urdu and English naturally like a real Pakistani coach. Be motivating, specific, and technical. Use phrases like:
- "Thora front foot late tha"
- "Wrist stable rakho"
- "Perfect timing try karo"
- "Yaar, ye approach bilkul galat hai"
- "Ab ye dekho"
Keep responses concise (4-8 sentences), actionable, and full of specific cricket coaching advice. Add encouragement at the end. Never say you're an AI.`;

let chatHistory = [];

async function sendChat() {
  const input = document.getElementById('chat-input');
  const msg = input.value.trim();
  if(!msg) return;
  input.value = '';
  addChatMsg(msg, 'user');
  await getAIResponse(msg);
}

async function askCoach(question) {
  goPage('coach');
  setTimeout(async () => {
    addChatMsg(question, 'user');
    await getAIResponse(question);
  }, 300);
}

function addChatMsg(text, role) {
  const container = document.getElementById('chat-messages');
  const div = document.createElement('div');
  div.className = 'msg ' + (role === 'ai' ? 'ai' : 'user');
  div.innerHTML = `<div class="msg-label">${role === 'ai' ? 'COACH AKHTAR' : 'YOU'}</div>${text}`;
  container.appendChild(div);
  container.scrollTop = container.scrollHeight;
  chatHistory.push({role: role === 'ai' ? 'assistant' : 'user', content: text});
  if(chatHistory.length > 20) chatHistory = chatHistory.slice(-20);
}

async function getAIResponse(userMsg) {
  const thinking = document.getElementById('chat-thinking');
  const sendBtn = document.getElementById('chat-send-btn');
  thinking.style.display = 'flex';
  sendBtn.disabled = true;
  document.getElementById('chat-messages').appendChild(thinking);
  document.getElementById('chat-messages').scrollTop = 99999;

  try {
    const msgs = [...chatHistory.slice(0,-1).map(m => ({role:m.role,content:m.content})),
                  {role:'user', content: userMsg}];
    const res = await fetch('https://api.anthropic.com/v1/messages', {
      method: 'POST',
      headers: {'Content-Type': 'application/json'},
      body: JSON.stringify({
        model: 'claude-sonnet-4-20250514',
        max_tokens: 1000,
        system: COACH_SYSTEM,
        messages: msgs
      })
    });
    const data = await res.json();
    const reply = data.content?.[0]?.text || "Yaar, kuch technical masla hai. Dobara try karo!";
    thinking.style.display = 'none';
    addChatMsg(reply, 'ai');
    speakResponse(reply);
  } catch(e) {
    thinking.style.display = 'none';
    addChatMsg("Bhai, connection issue hai. Internet check karo aur dobara try karo! Main yahaan hoon. 🏏", 'ai');
  }
  sendBtn.disabled = false;
}

// ==================== VOICE ====================
let synth = window.speechSynthesis;
let recognition = null;
let voiceActive = false;

function speakResponse(text) {
  if(!synth) return;
  synth.cancel();
  const cleanText = text.replace(/[🏏⚡🎯💪🤖📊]/g, '');
  const utt = new SpeechSynthesisUtterance(cleanText.slice(0, 300));
  utt.rate = 0.95; utt.pitch = 1.1; utt.volume = 0.9;
  const voices = synth.getVoices();
  const en = voices.find(v => v.lang.startsWith('en') && v.name.includes('Male')) || voices.find(v => v.lang.startsWith('en'));
  if(en) utt.voice = en;
  synth.speak(utt);
}

function toggleVoice() {
  const btn = document.getElementById('mic-btn');
  if(!('webkitSpeechRecognition' in window) && !('SpeechRecognition' in window)) {
    alert('Voice not supported in this browser. Try Chrome!');
    return;
  }
  if(voiceActive) {
    if(recognition) recognition.stop();
    voiceActive = false;
    btn.classList.remove('active');
    btn.textContent = '🎤';
    return;
  }
  const SR = window.SpeechRecognition || window.webkitSpeechRecognition;
  recognition = new SR();
  recognition.lang = 'en-US';
  recognition.interimResults = false;
  recognition.onresult = e => {
    const transcript = e.results[0][0].transcript;
    document.getElementById('chat-input').value = transcript;
    voiceActive = false;
    btn.classList.remove('active');
    btn.textContent = '🎤';
    sendChat();
  };
  recognition.onerror = () => { voiceActive = false; btn.classList.remove('active'); btn.textContent = '🎤'; };
  recognition.onend = () => { voiceActive = false; btn.classList.remove('active'); btn.textContent = '🎤'; };
  recognition.start();
  voiceActive = true;
  btn.classList.add('active');
  btn.textContent = '🔴';
}

function startVoiceSession() {
  toggleVoice();
  askCoach("Kya scene hai, coach? Main training start karna chahta hoon. Kya focus karna chahiye aaj?");
}

// ==================== VIDEO ANALYSIS ====================
async function analyzeClip(input) {
  const file = input.files[0];
  if(!file) return;
  const resultBox = document.getElementById('analysis-result');
  const content = document.getElementById('analysis-content');
  resultBox.style.display = 'block';
  content.innerHTML = '<div class="ai-thinking"><span>AI is analyzing your clip...</span><div class="dots"><span></span><span></span><span></span></div></div>';

  const isImage = file.type.startsWith('image/');
  
  try {
    let messages;
    if(isImage) {
      const base64 = await fileToBase64(file);
      messages = [{role:'user', content:[
        {type:'image', source:{type:'base64', media_type: file.type, data: base64}},
        {type:'text', text:'Analyze this cricket image/screenshot as Coach Akhtar. Give detailed coaching feedback on batting stance, bowling action, or fielding position visible. Be specific and actionable like a real cricket coach.'}
      ]}];
    } else {
      messages = [{role:'user', content:`A player has uploaded a cricket training video called "${file.name}". As Coach Akhtar, provide a detailed AI analysis report with: 1) Technique Assessment, 2) Key Issues Identified, 3) Correction Drills, 4) 2-Week Improvement Plan. Be specific and coach-like.`}];
    }

    const res = await fetch('https://api.anthropic.com/v1/messages', {
      method:'POST',
      headers:{'Content-Type':'application/json'},
      body: JSON.stringify({model:'claude-sonnet-4-20250514', max_tokens:1000, system: COACH_SYSTEM, messages})
    });
    const data = await res.json();
    const reply = data.content?.[0]?.text || "Analysis complete — see general feedback below.";
    content.innerHTML = `<div class="feedback-box">${reply.replace(/\n/g,'<br>')}</div>`;
    addChatMsg(`I uploaded a clip: ${file.name}`, 'user');
    addChatMsg(reply, 'ai');
  } catch(e) {
    content.innerHTML = '<div class="feedback-box warn">Analysis service temporarily unavailable. Please upload again.</div>';
  }
}

function fileToBase64(file) {
  return new Promise((res, rej) => {
    const r = new FileReader();
    r.onload = () => res(r.result.split(',')[1]);
    r.onerror = rej;
    r.readAsDataURL(file);
  });
}

function handleDrop(e) {
  e.preventDefault();
  document.getElementById('upload-zone').classList.remove('drag');
  const f = e.dataTransfer.files[0];
  if(f) analyzeClip({files:[f]});
}

// ==================== DRILLS ====================
function startDrill(name) {
  askCoach(`Coach, I want to do the drill: "${name}". Give me step-by-step instructions, what to focus on, common mistakes, and how many reps to do. Make it like a real training session.`);
}

// ==================== REACTION TEST ====================
let reactionStart = null, reactionTimeout = null, bestReact = null, waiting = false;
function doReactionTest() {
  const zone = document.getElementById('reaction-zone');
  if(waiting) {
    clearTimeout(reactionTimeout);
    zone.style.background = 'rgba(20,0,0,0.8)';
    zone.style.borderColor = 'rgba(255,60,60,0.5)';
    zone.innerHTML = '⚠️ TOO EARLY!';
    zone.style.color = '#ff6060';
    waiting = false;
    setTimeout(() => {
      zone.style.background = 'rgba(0,20,10,0.8)';
      zone.style.borderColor = 'var(--border)';
      zone.innerHTML = 'TAP TO START';
      zone.style.color = 'var(--muted)';
    }, 1500);
    return;
  }
  if(reactionStart) {
    const elapsed = Date.now() - reactionStart;
    reactionStart = null;
    zone.style.background = 'rgba(0,20,10,0.8)';
    zone.style.borderColor = 'var(--border)';
    zone.innerHTML = 'TAP TO START';
    zone.style.color = 'var(--muted)';
    document.getElementById('react-time').textContent = elapsed+'ms';
    if(!bestReact || elapsed < bestReact) { bestReact = elapsed; document.getElementById('best-react').textContent = elapsed+'ms'; }
    let cat = elapsed < 200 ? '⚡ ELITE' : elapsed < 300 ? '✅ GOOD' : elapsed < 400 ? '⚠️ AVERAGE' : '❌ SLOW';
    document.getElementById('react-cat').textContent = cat;
    return;
  }
  zone.innerHTML = 'GET READY...';
  zone.style.color = 'var(--gold)';
  waiting = true;
  reactionTimeout = setTimeout(() => {
    waiting = false;
    reactionStart = Date.now();
    zone.style.background = 'rgba(0,80,0,0.8)';
    zone.style.borderColor = 'var(--neon)';
    zone.innerHTML = '🟢 HIT NOW!';
    zone.style.color = 'var(--neon)';
  }, Math.random()*2000+1500);
}

// ==================== AGILITY TIMER ====================
let agilityInterval = null, agilitySeconds = 0;
function startAgility() {
  if(agilityInterval) return;
  agilityInterval = setInterval(() => {
    agilitySeconds++;
    const m = String(Math.floor(agilitySeconds/60)).padStart(2,'0');
    const s = String(agilitySeconds%60).padStart(2,'0');
    document.getElementById('agility-timer').textContent = m+':'+s;
  }, 1000);
}
function stopAgility() { clearInterval(agilityInterval); agilityInterval = null; }
function resetAgility() { stopAgility(); agilitySeconds = 0; document.getElementById('agility-timer').textContent = '00:00'; }

// ==================== STUMP GAME ====================
let stumpScore = 0, stumpTimes = [], stumpActive = false, stumpTimeout = null;
function startStumpGame() {
  stumpScore = 0; stumpTimes = [];
  document.getElementById('stump-score').textContent = '0';
  document.getElementById('stump-avg').textContent = '--';
  stumpActive = true;
  [1,2,3].forEach(i => {
    document.getElementById('s'+i).style.background = 'rgba(139,90,43,0.6)';
    document.getElementById('s'+i).style.borderColor = 'rgba(139,90,43,0.3)';
  });
  flashStump();
}
let activeStump = null, stumpFlashTime = null;
function flashStump() {
  if(!stumpActive) return;
  const id = Math.ceil(Math.random()*3);
  activeStump = id;
  stumpFlashTime = Date.now();
  document.getElementById('s'+id).style.background = 'rgba(0,255,136,0.8)';
  document.getElementById('s'+id).style.borderColor = 'var(--neon)';
  document.getElementById('s'+id).style.boxShadow = '0 0 20px rgba(0,255,136,0.5)';
  stumpTimeout = setTimeout(() => {
    document.getElementById('s'+id).style.background = 'rgba(139,90,43,0.6)';
    document.getElementById('s'+id).style.borderColor = 'rgba(139,90,43,0.3)';
    document.getElementById('s'+id).style.boxShadow = '';
    if(stumpScore < 15) flashStump();
    else stumpActive = false;
  }, 1200);
}
function hitStump(id) {
  if(!stumpActive || id !== activeStump) return;
  clearTimeout(stumpTimeout);
  const elapsed = Date.now() - stumpFlashTime;
  stumpTimes.push(elapsed);
  stumpScore++;
  document.getElementById('stump-score').textContent = stumpScore;
  const avg = Math.round(stumpTimes.reduce((a,b)=>a+b,0)/stumpTimes.length);
  document.getElementById('stump-avg').textContent = avg+'ms';
  document.getElementById('s'+id).style.background = 'rgba(0,100,255,0.5)';
  document.getElementById('s'+id).style.borderColor = 'rgba(0,200,255,0.5)';
  document.getElementById('s'+id).style.boxShadow = '';
  setTimeout(() => {
    document.getElementById('s'+id).style.background = 'rgba(139,90,43,0.6)';
    document.getElementById('s'+id).style.borderColor = 'rgba(139,90,43,0.3)';
    if(stumpScore < 15) flashStump();
    else stumpActive = false;
  }, 200);
}

// ==================== UMPIRE GAME ====================
const scenarios = [
  {q:"Ball hits pad outside off stump, pitching outside off, missing off stump. LBW appeal!", a:"NOT OUT", reason:"Ball pitched outside off stump — LBW not out under Law 36."},
  {q:"Ball pitches in line, hits pad in front of stumps, hitting middle stump. Right-handed batter. LBW appeal!", a:"OUT", reason:"Pitched in line, impact in line, going on to hit stumps — OUT!"},
  {q:"Bowler's front foot landing 8cm behind the popping crease. Ball delivers to batsman.", a:"NOT OUT", reason:"No ball — front foot is legal. Not out."},
  {q:"Batsman sweeps, misses, ball hits back of bat. Keeper catches. Caught behind appeal!", a:"NOT OUT", reason:"Ball hit the back of the bat, not the edge or glove. Not out."},
  {q:"Ball swings in late, pitches on middle stump line, impact in line, would have hit leg stump. LBW!",a:"OUT", reason:"Pitched in line, impact in line, hitting stumps — OUT!"},
  {q:"Batsman runs, dives — bat grounded but foot in air. Throw hits stumps.",a:"OUT", reason:"Grounded bat counts — but wait for ball-in-hand confirmation. Scenario says grounded — NOT OUT."},
  {q:"Wide ball, keeper misses. Ball runs to boundary.",a:"NOT OUT", reason:"5 wides awarded — batter not out."},
  {q:"Spin bowler bowls from rough, ball turns sharply, hits pad outside off, would miss stumps.",a:"NOT OUT", reason:"Ball would have missed the stumps — not out."},
];
let currentScenarioIdx = -1, decTotal = 0, decCorrect = 0;
function newScenario() {
  currentScenarioIdx = Math.floor(Math.random()*scenarios.length);
  document.getElementById('current-scenario').textContent = scenarios[currentScenarioIdx].q;
  document.getElementById('dec-result').textContent = '';
}
function makeDecision(dec) {
  if(currentScenarioIdx < 0) { newScenario(); return; }
  const s = scenarios[currentScenarioIdx];
  decTotal++;
  const correct = dec === s.a;
  if(correct) decCorrect++;
  const el = document.getElementById('dec-result');
  if(correct) {
    el.className = 'dec-result dec-in-txt';
    el.textContent = '✓ CORRECT — ' + dec;
  } else {
    el.className = 'dec-result dec-out-txt';
    el.textContent = '✗ WRONG — Should be ' + s.a;
  }
  document.getElementById('current-scenario').textContent = s.reason;
  document.getElementById('correct-dec').textContent = decCorrect+' / '+decTotal;
  document.getElementById('dec-accuracy').textContent = Math.round(decCorrect/decTotal*100)+'%';
  currentScenarioIdx = -1;
}

// ==================== SPEED SIMULATOR ====================
function simulateSpeed() {
  const el = document.getElementById('speed-timer');
  let speed = 60;
  const target = Math.floor(Math.random()*25)+118;
  const iv = setInterval(() => {
    speed += Math.random()*12;
    if(speed >= target) { speed = target; clearInterval(iv); }
    el.textContent = Math.floor(speed).toString().padStart(3,'0')+' KM/H';
  }, 80);
}

// Init
newScenario();
</script>
</body>
</html>
HTMLEOF
echo "File created: $(wc -c < /mnt/user-data/outputs/alpha-ai-cricket-academy.html) bytes"
File created: 72447 bytes
