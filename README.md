<!DOCTYPE html>
<html lang="en" data-theme="dark">
<head>
<meta charset="UTF-8"/>
<meta name="viewport" content="width=device-width, initial-scale=1.0"/>
<title>Maxis AI Knowledge Quiz 🤖</title>
<style>
:root{
--bg:#0F172A;--surface:#1E293B;--surface2:#263348;
--primary:#00A752;--primary-dark:#007A3D;--primary-light:#E6F7EE;
--accent:#7C3AED;--accent2:#2563EB;
--gold:#F59E0B;--silver:#94A3B8;--bronze:#B45309;
--text:#F1F5F9;--text-muted:#94A3B8;--border:#334155;
--correct:#10B981;--wrong:#EF4444;--shadow:rgba(0,0,0,0.4);
--card-glow:rgba(0,167,82,0.15);
}
[data-theme="light"]{
--bg:#F0F4F8;--surface:#FFFFFF;--surface2:#EEF2F7;
--text:#1A1A1A;--text-muted:#666666;--border:#E0E0E0;
--shadow:rgba(0,0,0,0.10);--card-glow:rgba(0,167,82,0.08);
}
*{margin:0;padding:0;box-sizing:border-box;}
body{
  font-family:'Segoe UI',Arial,sans-serif;
  background:var(--bg);color:var(--text);
  min-height:100vh;overflow-x:hidden;
  transition:background 0.4s,color 0.4s;
}

/* ── PARTICLES BG ── */
#particles{position:fixed;inset:0;z-index:0;pointer-events:none;overflow:hidden;}
.particle{
  position:absolute;border-radius:50%;
  animation:float linear infinite;opacity:0.15;
}
@keyframes float{
  0%{transform:translateY(100vh) rotate(0deg);}
  100%{transform:translateY(-100px) rotate(360deg);}
}

/* ── LAYOUT ── */
.app{position:relative;z-index:1;min-height:100vh;display:flex;flex-direction:column;}

/* ── TOP BAR ── */
.topbar{
  display:flex;align-items:center;justify-content:space-between;
  padding:12px 24px;background:rgba(30,41,59,0.85);
  backdrop-filter:blur(12px);border-bottom:1px solid var(--border);
  position:sticky;top:0;z-index:100;
}
.topbar-brand{display:flex;align-items:center;gap:10px;}
.topbar-brand img{height:28px;object-fit:contain;}
.brand-name{font-size:14px;font-weight:800;color:var(--primary);letter-spacing:1px;}
.topbar-right{display:flex;align-items:center;gap:10px;}
.theme-btn{
  background:none;border:1px solid var(--border);cursor:pointer;
  padding:6px 12px;border-radius:20px;color:var(--text-muted);
  font-size:12px;font-weight:600;transition:all 0.2s;
}
.theme-btn:hover{border-color:var(--primary);color:var(--primary);}

/* ── SCREENS ── */
.screen{display:none;flex:1;align-items:center;justify-content:center;padding:20px;}
.screen.active{display:flex;flex-direction:column;}

/* ══════════════════════════════════════════
   WELCOME SCREEN
══════════════════════════════════════════ */
#welcomeScreen{text-align:center;}
.welcome-card{
  background:var(--surface);border-radius:28px;padding:48px 40px;
  max-width:600px;width:100%;
  box-shadow:0 24px 64px var(--shadow),0 0 0 1px var(--border);
  position:relative;overflow:hidden;
}
.welcome-card::before{
  content:'';position:absolute;top:-60px;right:-60px;
  width:200px;height:200px;border-radius:50%;
  background:radial-gradient(circle,rgba(0,167,82,0.2),transparent 70%);
}
.welcome-card::after{
  content:'';position:absolute;bottom:-60px;left:-60px;
  width:200px;height:200px;border-radius:50%;
  background:radial-gradient(circle,rgba(124,58,237,0.2),transparent 70%);
}
.quiz-badge{
  display:inline-flex;align-items:center;gap:6px;
  background:linear-gradient(135deg,var(--primary),var(--accent));
  color:#fff;font-size:11px;font-weight:800;
  padding:5px 16px;border-radius:20px;letter-spacing:1.5px;
  text-transform:uppercase;margin-bottom:20px;
}
.welcome-title{
  font-size:32px;font-weight:900;line-height:1.2;margin-bottom:12px;
  background:linear-gradient(135deg,var(--primary),#4ade80);
  -webkit-background-clip:text;-webkit-text-fill-color:transparent;background-clip:text;
}
.welcome-sub{font-size:15px;color:var(--text-muted);line-height:1.7;margin-bottom:28px;}
.welcome-stats{
  display:flex;justify-content:center;gap:24px;margin-bottom:32px;
  padding:16px;background:var(--surface2);border-radius:16px;
}
.w-stat{text-align:center;}
.w-stat .val{font-size:24px;font-weight:900;color:var(--primary);}
.w-stat .lbl{font-size:10px;color:var(--text-muted);text-transform:uppercase;letter-spacing:1px;margin-top:2px;}
.name-input-wrap{margin-bottom:24px;}
.name-input-wrap label{display:block;font-size:12px;font-weight:700;color:var(--text-muted);text-transform:uppercase;letter-spacing:1px;margin-bottom:8px;}
.name-input{
  width:100%;padding:14px 18px;border-radius:14px;
  border:2px solid var(--border);background:var(--surface2);
  color:var(--text);font-size:16px;font-weight:600;outline:none;
  transition:border-color 0.2s;text-align:center;
}
.name-input:focus{border-color:var(--primary);}
.name-input::placeholder{color:var(--text-muted);font-weight:400;}
.btn-start{
  width:100%;padding:16px;border-radius:16px;border:none;cursor:pointer;
  background:linear-gradient(135deg,var(--primary),var(--primary-dark));
  color:#fff;font-size:17px;font-weight:800;letter-spacing:0.5px;
  box-shadow:0 8px 24px rgba(0,167,82,0.4);
  transition:transform 0.2s,box-shadow 0.2s;position:relative;overflow:hidden;
}
.btn-start::before{
  content:'';position:absolute;inset:0;
  background:linear-gradient(135deg,rgba(255,255,255,0.1),transparent);
}
.btn-start:hover{transform:translateY(-2px);box-shadow:0 12px 32px rgba(0,167,82,0.5);}
.btn-start:active{transform:translateY(0);}

/* ══════════════════════════════════════════
   QUIZ SCREEN
══════════════════════════════════════════ */
#quizScreen{padding:20px;}
.quiz-container{max-width:780px;width:100%;margin:0 auto;}

/* PROGRESS */
.progress-wrap{margin-bottom:20px;}
.progress-info{display:flex;justify-content:space-between;align-items:center;margin-bottom:8px;}
.progress-label{font-size:13px;font-weight:700;color:var(--text-muted);}
.progress-score{
  display:flex;align-items:center;gap:6px;
  background:var(--surface);padding:5px 14px;border-radius:20px;
  font-size:13px;font-weight:800;color:var(--gold);
  border:1px solid var(--border);
}
.progress-bar-bg{height:8px;background:var(--surface2);border-radius:8px;overflow:hidden;}
.progress-bar-fill{
  height:100%;border-radius:8px;
  background:linear-gradient(90deg,var(--primary),#4ade80);
  transition:width 0.5s cubic-bezier(0.4,0,0.2,1);
}

/* TIMER */
.timer-wrap{
  display:flex;align-items:center;justify-content:center;gap:10px;
  margin-bottom:20px;
}
.timer-ring{
  position:relative;width:64px;height:64px;flex-shrink:0;
}
.timer-ring svg{transform:rotate(-90deg);}
.timer-ring .bg-circle{fill:none;stroke:var(--surface2);stroke-width:5;}
.timer-ring .fg-circle{
  fill:none;stroke:var(--primary);stroke-width:5;
  stroke-linecap:round;
  stroke-dasharray:163;stroke-dashoffset:0;
  transition:stroke-dashoffset 1s linear,stroke 0.3s;
}
.timer-ring .fg-circle.warning{stroke:var(--gold);}
.timer-ring .fg-circle.danger{stroke:var(--wrong);}
.timer-num{
  position:absolute;inset:0;display:flex;align-items:center;justify-content:center;
  font-size:18px;font-weight:900;color:var(--text);
}
.timer-label{font-size:12px;color:var(--text-muted);font-weight:600;}

/* QUESTION CARD */
.question-card{
  background:var(--surface);border-radius:24px;overflow:hidden;
  box-shadow:0 8px 32px var(--shadow),0 0 0 1px var(--border);
  margin-bottom:20px;animation:slideIn 0.4s cubic-bezier(0.4,0,0.2,1);
}
@keyframes slideIn{
  from{opacity:0;transform:translateY(20px);}
  to{opacity:1;transform:translateY(0);}
}

/* QUESTION IMAGE */
.question-img-wrap{
  position:relative;height:200px;overflow:hidden;
  background:linear-gradient(135deg,var(--surface2),var(--bg));
}
.question-img-wrap img{
  width:100%;height:100%;object-fit:cover;opacity:0.7;
  transition:transform 0.3s;
}
.question-img-wrap:hover img{transform:scale(1.03);}
.question-img-overlay{
  position:absolute;inset:0;
  background:linear-gradient(to bottom,transparent 40%,var(--surface) 100%);
}
.question-num-badge{
  position:absolute;top:16px;left:16px;
  background:linear-gradient(135deg,var(--primary),var(--accent));
  color:#fff;font-size:11px;font-weight:800;
  padding:5px 14px;border-radius:20px;letter-spacing:1px;
  text-transform:uppercase;
}
.question-cat-badge{
  position:absolute;top:16px;right:16px;
  background:rgba(0,0,0,0.6);backdrop-filter:blur(8px);
  color:#fff;font-size:10px;font-weight:700;
  padding:4px 12px;border-radius:20px;
  border:1px solid rgba(255,255,255,0.15);
}

/* QUESTION TEXT */
.question-body{padding:24px 28px 20px;}
.question-text{
  font-size:18px;font-weight:800;line-height:1.5;
  color:var(--text);margin-bottom:20px;
}

/* OPTIONS */
.options-grid{display:flex;flex-direction:column;gap:10px;}
.option-btn{
  display:flex;align-items:center;gap:14px;
  padding:14px 18px;border-radius:14px;border:2px solid var(--border);
  background:var(--surface2);cursor:pointer;
  transition:all 0.2s;text-align:left;width:100%;
  position:relative;overflow:hidden;
}
.option-btn::before{
  content:'';position:absolute;inset:0;
  background:linear-gradient(135deg,rgba(0,167,82,0.05),transparent);
  opacity:0;transition:opacity 0.2s;
}
.option-btn:hover:not(:disabled)::before{opacity:1;}
.option-btn:hover:not(:disabled){
  border-color:var(--primary);
  transform:translateX(4px);
  box-shadow:0 4px 16px rgba(0,167,82,0.15);
}
.option-btn:disabled{cursor:not-allowed;}
.option-letter{
  width:34px;height:34px;border-radius:10px;flex-shrink:0;
  background:var(--border);display:flex;align-items:center;justify-content:center;
  font-size:13px;font-weight:900;color:var(--text-muted);
  transition:all 0.2s;
}
.option-text{font-size:14px;font-weight:600;color:var(--text);line-height:1.4;flex:1;}
.option-icon{font-size:18px;flex-shrink:0;opacity:0;transition:opacity 0.2s;}

/* CORRECT / WRONG STATES */
.option-btn.correct{
  border-color:var(--correct);background:rgba(16,185,129,0.12);
  animation:correctPulse 0.5s ease;
}
.option-btn.correct .option-letter{background:var(--correct);color:#fff;}
.option-btn.correct .option-icon{opacity:1;}
.option-btn.wrong{
  border-color:var(--wrong);background:rgba(239,68,68,0.1);
  animation:wrongShake 0.4s ease;
}
.option-btn.wrong .option-letter{background:var(--wrong);color:#fff;}
.option-btn.wrong .option-icon{opacity:1;}
@keyframes correctPulse{
  0%{transform:scale(1);}50%{transform:scale(1.02);}100%{transform:scale(1);}
}
@keyframes wrongShake{
  0%,100%{transform:translateX(0);}
  20%{transform:translateX(-6px);}
  40%{transform:translateX(6px);}
  60%{transform:translateX(-4px);}
  80%{transform:translateX(4px);}
}

/* EXPLANATION */
.explanation-box{
  margin:16px 28px 20px;padding:14px 18px;border-radius:12px;
  background:rgba(0,167,82,0.08);border:1px solid rgba(0,167,82,0.25);
  display:none;animation:fadeIn 0.3s ease;
}
.explanation-box.show{display:flex;gap:10px;}
.explanation-box.wrong-exp{
  background:rgba(239,68,68,0.08);border-color:rgba(239,68,68,0.25);
}
.exp-icon{font-size:18px;flex-shrink:0;margin-top:1px;}
.exp-text{font-size:13px;color:var(--text-muted);line-height:1.6;}
.exp-text strong{color:var(--text);display:block;margin-bottom:3px;}
@keyframes fadeIn{from{opacity:0;transform:translateY(6px);}to{opacity:1;transform:translateY(0);}}

/* NEXT BUTTON */
.next-btn-wrap{padding:0 28px 24px;display:none;}
.next-btn-wrap.show{display:block;}
.btn-next{
  width:100%;padding:14px;border-radius:14px;border:none;cursor:pointer;
  background:linear-gradient(135deg,var(--primary),var(--primary-dark));
  color:#fff;font-size:15px;font-weight:800;
  box-shadow:0 6px 20px rgba(0,167,82,0.35);
  transition:transform 0.2s,box-shadow 0.2s;
}
.btn-next:hover{transform:translateY(-2px);box-shadow:0 10px 28px rgba(0,167,82,0.45);}

/* STREAK */
.streak-badge{
  display:flex;align-items:center;gap:6px;
  background:var(--surface);border:1px solid var(--border);
  padding:6px 14px;border-radius:20px;font-size:12px;font-weight:700;
  color:var(--gold);margin-bottom:16px;width:fit-content;margin:0 auto 16px;
}

/* ══════════════════════════════════════════
   RESULT SCREEN
══════════════════════════════════════════ */
#resultScreen{text-align:center;}
.result-card{
  background:var(--surface);border-radius:28px;padding:40px 36px;
  max-width:560px;width:100%;
  box-shadow:0 24px 64px var(--shadow),0 0 0 1px var(--border);
  position:relative;overflow:hidden;
}
.result-confetti{
  position:absolute;top:0;left:0;right:0;
  height:4px;background:linear-gradient(90deg,var(--primary),var(--accent),var(--gold),var(--primary));
  background-size:200% 100%;animation:shimmer 2s infinite;
}
@keyframes shimmer{0%{background-position:0%;}100%{background-position:200%;}}
.result-emoji{font-size:64px;margin-bottom:12px;animation:bounce 0.8s ease;}
@keyframes bounce{0%,100%{transform:translateY(0);}50%{transform:translateY(-12px);}}
.result-title{font-size:26px;font-weight:900;margin-bottom:6px;}
.result-sub{font-size:14px;color:var(--text-muted);margin-bottom:24px;}
.score-circle{
  width:120px;height:120px;border-radius:50%;margin:0 auto 24px;
  background:conic-gradient(var(--primary) 0deg, var(--surface2) 0deg);
  display:flex;align-items:center;justify-content:center;
  position:relative;box-shadow:0 0 0 8px var(--surface2);
}
.score-circle-inner{
  width:90px;height:90px;border-radius:50%;
  background:var(--surface);display:flex;flex-direction:column;
  align-items:center;justify-content:center;
}
.score-num{font-size:28px;font-weight:900;color:var(--primary);}
.score-denom{font-size:11px;color:var(--text-muted);font-weight:600;}
.result-stats{
  display:grid;grid-template-columns:repeat(3,1fr);gap:12px;margin-bottom:24px;
}
.r-stat{
  background:var(--surface2);border-radius:14px;padding:14px 10px;
  border:1px solid var(--border);
}
.r-stat .val{font-size:20px;font-weight:900;}
.r-stat .lbl{font-size:10px;color:var(--text-muted);text-transform:uppercase;letter-spacing:1px;margin-top:3px;}
.result-message{
  background:var(--surface2);border-radius:14px;padding:16px;
  margin-bottom:24px;font-size:14px;color:var(--text-muted);line-height:1.6;
  border:1px solid var(--border);
}
.result-message strong{color:var(--text);display:block;margin-bottom:4px;font-size:15px;}
.btn-result{
  width:100%;padding:14px;border-radius:14px;border:none;cursor:pointer;
  font-size:15px;font-weight:800;transition:all 0.2s;margin-bottom:10px;
}
.btn-leaderboard{
  background:linear-gradient(135deg,var(--gold),#F97316);
  color:#fff;box-shadow:0 6px 20px rgba(245,158,11,0.35);
}
.btn-leaderboard:hover{transform:translateY(-2px);box-shadow:0 10px 28px rgba(245,158,11,0.45);}
.btn-retry{
  background:var(--surface2);color:var(--text-muted);
  border:1px solid var(--border);
}
.btn-retry:hover{background:var(--border);color:var(--text);}

/* ══════════════════════════════════════════
   LEADERBOARD SCREEN
══════════════════════════════════════════ */
#leaderboardScreen{padding:20px;}
.lb-container{max-width:600px;width:100%;margin:0 auto;}
.lb-header{text-align:center;margin-bottom:28px;}
.lb-title{font-size:26px;font-weight:900;margin-bottom:6px;}
.lb-sub{font-size:13px;color:var(--text-muted);}
.lb-podium{display:flex;align-items:flex-end;justify-content:center;gap:8px;margin-bottom:28px;}
.podium-item{
  display:flex;flex-direction:column;align-items:center;gap:6px;
  flex:1;max-width:140px;
}
.podium-avatar{
  width:52px;height:52px;border-radius:50%;
  display:flex;align-items:center;justify-content:center;
  font-size:20px;font-weight:900;color:#fff;
  border:3px solid;
}
.podium-name{font-size:12px;font-weight:700;color:var(--text);text-align:center;word-break:break-word;}
.podium-score{font-size:11px;font-weight:700;color:var(--text-muted);}
.podium-block{
  width:100%;border-radius:12px 12px 0 0;
  display:flex;align-items:center;justify-content:center;
  font-size:20px;font-weight:900;color:#fff;
}
.podium-1 .podium-avatar{border-color:var(--gold);background:linear-gradient(135deg,#F59E0B,#D97706);}
.podium-1 .podium-block{height:90px;background:linear-gradient(135deg,#F59E0B,#D97706);}
.podium-2 .podium-avatar{border-color:var(--silver);background:linear-gradient(135deg,#94A3B8,#64748B);}
.podium-2 .podium-block{height:65px;background:linear-gradient(135deg,#94A3B8,#64748B);}
.podium-3 .podium-avatar{border-color:var(--bronze);background:linear-gradient(135deg,#B45309,#92400E);}
.podium-3 .podium-block{height:50px;background:linear-gradient(135deg,#B45309,#92400E);}
.lb-list{display:flex;flex-direction:column;gap:8px;margin-bottom:24px;}
.lb-item{
  display:flex;align-items:center;gap:12px;
  background:var(--surface);border-radius:14px;padding:12px 16px;
  border:1px solid var(--border);transition:transform 0.2s;
}
.lb-item:hover{transform:translateX(4px);}
.lb-item.current-user{
  border-color:var(--primary);background:rgba(0,167,82,0.08);
}
.lb-rank{
  width:28px;height:28px;border-radius:8px;
  display:flex;align-items:center;justify-content:center;
  font-size:12px;font-weight:900;flex-shrink:0;
}
.lb-rank.r1{background:linear-gradient(135deg,#F59E0B,#D97706);color:#fff;}
.lb-rank.r2{background:linear-gradient(135deg,#94A3B8,#64748B);color:#fff;}
.lb-rank.r3{background:linear-gradient(135deg,#B45309,#92400E);color:#fff;}
.lb-rank.rn{background:var(--surface2);color:var(--text-muted);}
.lb-avatar{
  width:36px;height:36px;border-radius:50%;
  background:linear-gradient(135deg,var(--primary),var(--accent));
  display:flex;align-items:center;justify-content:center;
  font-size:14px;font-weight:900;color:#fff;flex-shrink:0;
}
.lb-info{flex:1;}
.lb-name{font-size:14px;font-weight:700;color:var(--text);}
.lb-meta{font-size:11px;color:var(--text-muted);margin-top:1px;}
.lb-score-wrap{text-align:right;}
.lb-score{font-size:18px;font-weight:900;color:var(--primary);}
.lb-pct{font-size:10px;color:var(--text-muted);}
.lb-stars{font-size:12px;margin-top:1px;}
.btn-back{
  width:100%;padding:14px;border-radius:14px;border:none;cursor:pointer;
  background:var(--surface2);color:var(--text-muted);
  font-size:15px;font-weight:800;border:1px solid var(--border);
  transition:all 0.2s;
}
.btn-back:hover{background:var(--border);color:var(--text);}

/* ── TOAST ── */
.toast{
  position:fixed;bottom:24px;left:50%;transform:translateX(-50%) translateY(20px);
  background:var(--surface);color:var(--text);padding:12px 24px;border-radius:24px;
  font-size:14px;font-weight:700;opacity:0;transition:all 0.3s;z-index:600;
  white-space:nowrap;border:1px solid var(--border);
  box-shadow:0 8px 24px var(--shadow);
}
.toast.show{opacity:1;transform:translateX(-50%) translateY(0);}

/* ── FLOATING SCORE ── */
.float-score{
  position:fixed;font-size:22px;font-weight:900;
  pointer-events:none;z-index:500;
  animation:floatUp 1s ease forwards;
}
@keyframes floatUp{
  0%{opacity:1;transform:translateY(0);}
  100%{opacity:0;transform:translateY(-60px);}
}

/* RESPONSIVE */
@media(max-width:600px){
  .welcome-card,.result-card{padding:28px 20px;}
  .question-body{padding:16px 18px 14px;}
  .question-text{font-size:15px;}
  .option-btn{padding:12px 14px;}
  .option-text{font-size:13px;}
  .next-btn-wrap,.explanation-box{margin-left:18px;margin-right:18px;}
  .result-stats{grid-template-columns:repeat(3,1fr);}
  .lb-podium{gap:4px;}
}
</style>
</head>
<body>
<div id="particles"></div>

<div class="app">

<!-- ── TOP BAR ── -->
<div class="topbar">
  <div class="topbar-brand">
    <img src="https://upload.wikimedia.org/wikipedia/commons/thumb/e/e0/Maxis_logo.svg/320px-Maxis_logo.svg.png"
         alt="Maxis" onerror="this.style.display='none'"/>
    <span class="brand-name">AI KNOWLEDGE QUIZ</span>
  </div>
  <div class="topbar-right">
    <button class="theme-btn" onclick="toggleTheme()" id="themeBtn">☀️ Light Mode</button>
  </div>
</div>

<!-- ══════════════════════════════════════════
     WELCOME SCREEN
══════════════════════════════════════════ -->
<div class="screen active" id="welcomeScreen">
  <div class="welcome-card">
    <div class="quiz-badge">🤖 Maxis AI Challenge</div>
    <div class="welcome-title">How Well Do You Know Artificial Intelligence?</div>
    <p class="welcome-sub">Test your AI knowledge with 8 carefully crafted questions. Earn points, beat the clock, and climb the leaderboard! 🏆</p>
    <div class="welcome-stats">
      <div class="w-stat"><div class="val">8</div><div class="lbl">Questions</div></div>
      <div class="w-stat"><div class="val">20s</div><div class="lbl">Per Question</div></div>
      <div class="w-stat"><div class="val">100</div><div class="lbl">Max Points</div></div>
    </div>
    <div class="name-input-wrap">
      <label>Enter Your Name to Begin</label>
      <input type="text" class="name-input" id="playerName" placeholder="Your name here..." maxlength="24"/>
    </div>
    <button class="btn-start" onclick="startQuiz()">🚀 Start Quiz Now</button>
  </div>
</div>

<!-- ══════════════════════════════════════════
     QUIZ SCREEN
══════════════════════════════════════════ -->
<div class="screen" id="quizScreen">
  <div class="quiz-container">
    <div class="progress-wrap">
      <div class="progress-info">
        <span class="progress-label" id="progressLabel">Question 1 of 8</span>
        <div class="progress-score">⭐ <span id="liveScore">0</span> pts</div>
      </div>
      <div class="progress-bar-bg"><div class="progress-bar-fill" id="progressBar" style="width:0%"></div></div>
    </div>
    <div class="streak-badge" id="streakBadge" style="display:none">🔥 <span id="streakCount">0</span> Streak!</div>
    <div style="display:flex;justify-content:center;margin-bottom:16px;">
      <div class="timer-wrap">
        <div class="timer-ring">
          <svg width="64" height="64" viewBox="0 0 64 64">
            <circle class="bg-circle" cx="32" cy="32" r="26"/>
            <circle class="fg-circle" id="timerCircle" cx="32" cy="32" r="26"/>
          </svg>
          <div class="timer-num" id="timerNum">20</div>
        </div>
        <span class="timer-label">seconds left</span>
      </div>
    </div>
    <div class="question-card" id="questionCard">
      <div class="question-img-wrap" id="questionImgWrap">
        <img id="questionImg" src="" alt="Question visual"/>
        <div class="question-img-overlay"></div>
        <span class="question-num-badge" id="questionNumBadge">Q1 of 8</span>
        <span class="question-cat-badge" id="questionCatBadge">AI Basics</span>
      </div>
      <div class="question-body">
        <div class="question-text" id="questionText">Loading...</div>
        <div class="options-grid" id="optionsGrid"></div>
      </div>
      <div class="explanation-box" id="explanationBox">
        <span class="exp-icon">💡</span>
        <div class="exp-text" id="explanationText"></div>
      </div>
      <div class="next-btn-wrap" id="nextBtnWrap">
        <button class="btn-next" onclick="nextQuestion()" id="nextBtn">Next Question →</button>
      </div>
    </div>
  </div>
</div>

<!-- ══════════════════════════════════════════
     RESULT SCREEN
══════════════════════════════════════════ -->
<div class="screen" id="resultScreen">
  <div class="result-card">
    <div class="result-confetti"></div>
    <div class="result-emoji" id="resultEmoji">🎉</div>
    <div class="result-title" id="resultTitle">Amazing!</div>
    <div class="result-sub" id="resultSub">Here's how you did</div>
    <div class="score-circle" id="scoreCircle">
      <div class="score-circle-inner">
        <div class="score-num" id="scoreNum">0</div>
        <div class="score-denom">/ 8</div>
      </div>
    </div>
    <div class="result-stats">
      <div class="r-stat">
        <div class="val" id="rPoints" style="color:var(--gold)">0</div>
        <div class="lbl">Points</div>
      </div>
      <div class="r-stat">
        <div class="val" id="rTime" style="color:var(--accent2)">0s</div>
        <div class="lbl">Avg Time</div>
      </div>
      <div class="r-stat">
        <div class="val" id="rStreak" style="color:var(--primary)">0</div>
        <div class="lbl">Best Streak</div>
      </div>
    </div>
    <div class="result-message">
      <strong id="resultMsgTitle">Well done!</strong>
      <span id="resultMsgBody">Keep exploring the world of AI!</span>
    </div>
    <button class="btn-result btn-leaderboard" onclick="showLeaderboard()">🏆 View Leaderboard</button>
    <button class="btn-result btn-retry" onclick="retryQuiz()">🔄 Try Again</button>
  </div>
</div>

<!-- ══════════════════════════════════════════
     LEADERBOARD SCREEN
══════════════════════════════════════════ -->
<div class="screen" id="leaderboardScreen">
  <div class="lb-container">
    <div class="lb-header">
      <div class="lb-title">🏆 Leaderboard</div>
      <div class="lb-sub">Top AI Knowledge Champions at Maxis</div>
    </div>
    <div class="lb-podium" id="lbPodium"></div>
    <div class="lb-list" id="lbList"></div>
    <button class="btn-back" onclick="retryQuiz()">🔄 Play Again</button>
  </div>
</div>

</div><!-- end .app -->

<!-- TOAST -->
<div class="toast" id="toast"></div>

<script>
// ══════════════════════════════════════════
// QUIZ DATA
// ══════════════════════════════════════════
const questions = [
  {
    id:1,
    category:'AI Fundamentals',
    image:'https://images.unsplash.com/photo-1677442135703-1787eea5ce01?w=800&q=80',
    question:'In simple words, what do you think Artificial Intelligence (AI) actually is?',
    options:[
      'A robot that looks and acts exactly like a human being',
      'A computer system that can think, learn, and make decisions like a human',
      'A very fast calculator that only does maths',
      'A type of internet connection that makes computers faster'
    ],
    correct:1,
    explanation:'AI is fundamentally about systems that simulate human thinking — learning, reasoning, and decision-making. It\'s not about physical robots or just speed!'
  },
  {
    id:2,
    category:'AI in Daily Life',
    image:'https://images.unsplash.com/photo-1611162617213-7d7a39e9b1d7?w=800&q=80',
    question:'Which of the following is the BEST example of AI being used in your daily life?',
    options:[
      'Turning on a light switch',
      'Printing a document from your computer',
      'Netflix recommending a movie based on what you watched before',
      'Sending a text message to your friend'
    ],
    correct:2,
    explanation:'Netflix\'s recommendation engine is a classic real-world AI application using collaborative filtering — it learns your preferences and predicts what you\'ll enjoy next!'
  },
  {
    id:3,
    category:'Machine Learning',
    image:'https://images.unsplash.com/photo-1555949963-aa79dcee981c?w=800&q=80',
    question:'What does "Machine Learning" mean in the world of AI?',
    options:[
      'Teaching a robot to walk and move its arms',
      'A process where a computer learns from data and gets smarter over time without being told every step',
      'A machine that repairs itself when it breaks down',
      'A computer programme that only works when connected to the internet'
    ],
    correct:1,
    explanation:'Machine Learning is the subset of AI where systems improve automatically through experience and data — no explicit programming needed for every scenario!'
  },
  {
    id:4,
    category:'AI Chatbots',
    image:'https://images.unsplash.com/photo-1531746790731-6c087fecd65a?w=800&q=80',
    question:'You are chatting with an AI assistant. What makes an AI chatbot able to answer your questions?',
    options:[
      'There is a real human hiding behind the screen typing the replies',
      'The chatbot was trained on millions of text conversations and learned how to respond naturally',
      'The chatbot searches Google every time you ask a question',
      'The chatbot only answers questions that were pre-typed by its creator'
    ],
    correct:1,
    explanation:'Modern chatbots use Large Language Models (LLMs) trained on massive datasets to generate natural responses — they understand context and generate relevant replies!'
  },
  {
    id:5,
    category:'AI Capabilities',
    image:'https://images.unsplash.com/photo-1551288049-bebda4e38f71?w=800&q=80',
    question:'Which of the following tasks can AI do BETTER or FASTER than a human today?',
    options:[
      'Feeling emotions like happiness, sadness, or love',
      'Analysing thousands of data records in seconds to find patterns',
      'Understanding the true meaning behind a piece of art or music',
      'Making moral and ethical decisions in complex real-life situations'
    ],
    correct:1,
    explanation:'Data analysis at scale is where AI truly outperforms humans — processing millions of records instantly to find patterns that would take humans weeks or months!'
  },
  {
    id:6,
    category:'Generative AI',
    image:'https://images.unsplash.com/photo-1686191128892-3b37add4c844?w=800&q=80',
    question:'What is "Generative AI"? You may have heard of tools like ChatGPT or Microsoft Copilot.',
    options:[
      'An AI that generates electricity to power computers',
      'An AI that can create new content such as text, images, videos, and code based on your instructions',
      'An AI that only generates reports from existing company data',
      'An AI robot that generates movement and physical actions in a factory'
    ],
    correct:1,
    explanation:'Generative AI creates new original content — text, images, audio, video and code from simple prompts. Tools like ChatGPT and Copilot are prime examples!'
  },
  {
    id:7,
    category:'AI at Work',
    image:'https://images.unsplash.com/photo-1600880292203-757bb62b4baf?w=800&q=80',
    question:'When using AI at work, what is the MOST important thing you should always remember?',
    options:[
      'AI is always 100% correct so you can trust everything it says without checking',
      'AI should replace all human workers as soon as possible to save costs',
      'Always verify AI-generated information because AI can make mistakes and produce inaccurate results',
      'AI can only be used by IT professionals and engineers, not regular employees'
    ],
    correct:2,
    explanation:'AI "hallucination" is a real risk — always fact-check AI outputs before acting on them professionally. AI is a powerful tool, but human oversight is essential!'
  },
  {
    id:8,
    category:'AI for Learning',
    image:'https://images.unsplash.com/photo-1522202176988-66273c2fd55f?w=800&q=80',
    question:'Your company wants to use AI to improve the way employees learn and access knowledge. Which AI use case makes the MOST sense?',
    options:[
      'Using AI to automatically switch off office lights at night',
      'Using AI to monitor employee bathroom break times',
      'Using an AI chatbot that answers employee questions instantly and recommends the right learning materials based on their role',
      'Using AI to randomly assign tasks to employees without any logic'
    ],
    correct:2,
    explanation:'AI-powered knowledge assistants are transforming workplace learning — they provide instant, personalised answers and recommend relevant content based on each employee\'s role!'
  }
];

// ══════════════════════════════════════════
// STATE
// ══════════════════════════════════════════
let currentQ = 0;
let score = 0;
let points = 0;
let streak = 0;
let bestStreak = 0;
let answered = false;
let timerInterval = null;
let timeLeft = 20;
let timeTaken = [];
let playerName = '';
let isDark = true;
let leaderboard = JSON.parse(localStorage.getItem('maxisAILeaderboard')||'[]');

// ══════════════════════════════════════════
// PARTICLES
// ══════════════════════════════════════════
function createParticles(){
  const container = document.getElementById('particles');
  const colours = ['#00A752','#7C3AED','#2563EB','#F59E0B','#10B981'];
  for(let i=0;i<20;i++){
    const p = document.createElement('div');
    p.className = 'particle';
    const size = Math.random()*8+3;
    p.style.cssText = `
      width:${size}px;height:${size}px;
      left:${Math.random()*100}%;
      background:${colours[Math.floor(Math.random()*colours.length)]};
      animation-duration:${Math.random()*15+8}s;
      animation-delay:${Math.random()*10}s;
    `;
    container.appendChild(p);
  }
}

// ══════════════════════════════════════════
// THEME
// ══════════════════════════════════════════
function toggleTheme(){
  isDark = !isDark;
  document.documentElement.setAttribute('data-theme', isDark?'dark':'light');
  document.getElementById('themeBtn').textContent = isDark?'☀️ Light Mode':'🌙 Dark Mode';
}

// ══════════════════════════════════════════
// SCREEN MANAGEMENT
// ══════════════════════════════════════════
function showScreen(id){
  document.querySelectorAll('.screen').forEach(s=>s.classList.remove('active'));
  document.getElementById(id).classList.add('active');
}

// ══════════════════════════════════════════
// START QUIZ
// ══════════════════════════════════════════
function startQuiz(){
  const name = document.getElementById('playerName').value.trim();
  if(!name){showToast('⚠️ Please enter your name first!');return;}
  playerName = name;
  currentQ = 0;
  score = 0;
  points = 0;
  streak = 0;
  bestStreak = 0;
  timeTaken = [];
  showScreen('quizScreen');
  loadQuestion();
}

// ══════════════════════════════════════════
// LOAD QUESTION
// ══════════════════════════════════════════
function loadQuestion(){
  answered = false;
  timeLeft = 20;
  const q = questions[currentQ];

  // Progress
  document.getElementById('progressLabel').textContent = `Question ${currentQ+1} of ${questions.length}`;
  document.getElementById('progressBar').style.width = `${(currentQ/questions.length)*100}%`;
  document.getElementById('liveScore').textContent = points;

  // Streak
  const sb = document.getElementById('streakBadge');
  if(streak>=2){
    sb.style.display='flex';
    document.getElementById('streakCount').textContent = streak;
  } else {
    sb.style.display='none';
  }

  // Image
  document.getElementById('questionImg').src = q.image;
  document.getElementById('questionNumBadge').textContent = `Q${currentQ+1} of ${questions.length}`;
  document.getElementById('questionCatBadge').textContent = q.category;

  // Question
  document.getElementById('questionText').textContent = q.question;

  // Options
  const grid = document.getElementById('optionsGrid');
  const letters = ['A','B','C','D'];
  const icons = ['✓','✗','✓','✗'];
  grid.innerHTML = q.options.map((opt,i)=>`
    <button class="option-btn" id="opt-${i}" onclick="selectAnswer(${i})">
      <div class="option-letter">${letters[i]}</div>
      <div class="option-text">${opt}</div>
      <span class="option-icon" id="opt-icon-${i}"></span>
    </button>
  `).join('');

  // Hide explanation & next
  const expBox = document.getElementById('explanationBox');
  expBox.classList.remove('show','wrong-exp');
  document.getElementById('nextBtnWrap').classList.remove('show');
  document.getElementById('nextBtn').textContent = currentQ===questions.length-1 ? '🏁 See Results' : 'Next Question →';

  // Start timer
  startTimer();
}

// ══════════════════════════════════════════
// TIMER
// ══════════════════════════════════════════
function startTimer(){
  clearInterval(timerInterval);
  updateTimerUI(20);
  const startTime = Date.now();
  timerInterval = setInterval(()=>{
    timeLeft--;
    updateTimerUI(timeLeft);
    if(timeLeft<=0){
      clearInterval(timerInterval);
      timeTaken.push(20);
      autoTimeout();
    }
  },1000);
}

function updateTimerUI(t){
  document.getElementById('timerNum').textContent = t;
  const circle = document.getElementById('timerCircle');
  const circumference = 163;
  const offset = circumference - (t/20)*circumference;
  circle.style.strokeDashoffset = offset;
  circle.className = 'fg-circle';
  if(t<=5) circle.classList.add('danger');
  else if(t<=10) circle.classList.add('warning');
}

function autoTimeout(){
  if(answered) return;
  answered = true;
  streak = 0;
  const q = questions[currentQ];
  // Reveal correct answer
  const correctBtn = document.getElementById('opt-'+q.correct);
  if(correctBtn){
    correctBtn.classList.add('correct');
    document.getElementById('opt-icon-'+q.correct).textContent = '✓';
  }
  showExplanation(false, q.explanation);
  document.getElementById('nextBtnWrap').classList.add('show');
  showToast('⏰ Time\'s up!');
}

// ══════════════════════════════════════════
// SELECT ANSWER
// ══════════════════════════════════════════
function selectAnswer(selected){
  if(answered) return;
  answered = true;
  clearInterval(timerInterval);
  const elapsed = 20 - timeLeft;
  timeTaken.push(elapsed);

  const q = questions[currentQ];
  const isCorrect = selected === q.correct;

  // Style buttons
  const selectedBtn = document.getElementById('opt-'+selected);
  const correctBtn  = document.getElementById('opt-'+q.correct);

  // Disable all
  document.querySelectorAll('.option-btn').forEach(b=>b.disabled=true);

  if(isCorrect){
    selectedBtn.classList.add('correct');
    document.getElementById('opt-icon-'+selected).textContent = '✓';
    score++;
    streak++;
    if(streak>bestStreak) bestStreak=streak;
    // Points: base 10 + time bonus
    const timeBonus = Math.floor(timeLeft * 0.5);
    const streakBonus = streak>=3 ? 3 : streak>=2 ? 1 : 0;
    const earned = 10 + timeBonus + streakBonus;
    points += earned;
    document.getElementById('liveScore').textContent = points;
    showFloatingScore(`+${earned}`, true);
    showToast(streak>=3 ? `🔥 ${streak}x Streak! +${earned} pts` : `✅ Correct! +${earned} pts`);
  } else {
    selectedBtn.classList.add('wrong');
    document.getElementById('opt-icon-'+selected).textContent = '✗';
    correctBtn.classList.add('correct');
    document.getElementById('opt-icon-'+q.correct).textContent = '✓';
    streak = 0;
    showFloatingScore('-0', false);
    showToast('❌ Incorrect! Check the explanation below.');
  }

  // Streak badge
  const sb = document.getElementById('streakBadge');
  if(streak>=2){
    sb.style.display='flex';
    document.getElementById('streakCount').textContent = streak;
  }

  showExplanation(isCorrect, q.explanation);
  document.getElementById('nextBtnWrap').classList.add('show');
}

function showExplanation(correct, text){
  const box = document.getElementById('explanationBox');
  const expText = document.getElementById('explanationText');
  box.classList.add('show');
  if(!correct) box.classList.add('wrong-exp');
  expText.innerHTML = `<strong>${correct?'✅ Correct!':'❌ Not quite...'}</strong>${text}`;
}

function showFloatingScore(text, positive){
  const el = document.createElement('div');
  el.className = 'float-score';
  el.textContent = text;
  el.style.cssText = `
    color:${positive?'var(--correct)':'var(--wrong)'};
    top:${window.innerHeight/2}px;
    left:${window.innerWidth/2-30}px;
  `;
  document.body.appendChild(el);
  setTimeout(()=>el.remove(),1000);
}

// ══════════════════════════════════════════
// NEXT QUESTION
// ══════════════════════════════════════════
function nextQuestion(){
  currentQ++;
  if(currentQ>=questions.length){
    showResults();
  } else {
    loadQuestion();
  }
}

// ══════════════════════════════════════════
// SHOW RESULTS
// ══════════════════════════════════════════
function showResults(){
  clearInterval(timerInterval);
  const pct = Math.round((score/questions.length)*100);
  const avgTime = timeTaken.length ? Math.round(timeTaken.reduce((a,b)=>a+b,0)/timeTaken.length) : 0;

  // Emoji & message
  let emoji, title, msgTitle, msgBody;
  if(pct===100){
    emoji='🏆';title='Perfect Score!';
    msgTitle='🌟 AI Champion!';
    msgBody='Outstanding! You answered every question correctly. You truly understand AI at a deep level. Maxis is lucky to have you!';
  } else if(pct>=75){
    emoji='🎉';title='Excellent!';
    msgTitle='🚀 AI Expert!';
    msgBody='Great job! You have a strong understanding of AI concepts. Keep exploring and you\'ll be an AI champion in no time!';
  } else if(pct>=50){
    emoji='👍';title='Good Effort!';
    msgTitle='📚 AI Explorer!';
    msgBody='You\'re on the right track! Review the explanations and try again — each attempt makes you stronger. Keep learning!';
  } else {
    emoji='💪';title='Keep Learning!';
    msgTitle='🌱 AI Beginner!';
    msgBody='Everyone starts somewhere! Review the AI knowledge cards and try again. You\'ll improve with each attempt!';
  }

  document.getElementById('resultEmoji').textContent = emoji;
  document.getElementById('resultTitle').textContent = title;
  document.getElementById('resultSub').textContent = `${playerName}, here's how you did`;
  document.getElementById('scoreNum').textContent = score;
  document.getElementById('rPoints').textContent = points;
  document.getElementById('rTime').textContent = avgTime+'s';
  document.getElementById('rStreak').textContent = bestStreak;
  document.getElementById('resultMsgTitle').textContent = msgTitle;
  document.getElementById('resultMsgBody').textContent = msgBody;

  // Animate score circle
  const circle = document.getElementById('scoreCircle');
  const deg = (score/questions.length)*360;
  circle.style.background = `conic-gradient(var(--primary) ${deg}deg, var(--surface2) ${deg}deg)`;

  // Stars
  const stars = pct===100?'⭐⭐⭐':pct>=75?'⭐⭐':pct>=50?'⭐':'';

  // Save to leaderboard
  const entry = {
    name: playerName,
    score: score,
    points: points,
    pct: pct,
    streak: bestStreak,
    avgTime: avgTime,
    stars: stars,
    date: new Date().toLocaleDateString('en-GB'),
    time: new Date().toLocaleTimeString('en-GB',{hour:'2-digit',minute:'2-digit'}),
  };
  leaderboard.push(entry);
  leaderboard.sort((a,b)=>b.points-a.points||a.avgTime-b.avgTime);
  if(leaderboard.length>20) leaderboard = leaderboard.slice(0,20);
  localStorage.setItem('maxisAILeaderboard', JSON.stringify(leaderboard));

  showScreen('resultScreen');
}

// ══════════════════════════════════════════
// LEADERBOARD
// ══════════════════════════════════════════
function showLeaderboard(){
  const podium = document.getElementById('lbPodium');
  const list   = document.getElementById('lbList');
  const lb = leaderboard;

  // Podium (top 3)
  const podiumOrder = [1,0,2]; // 2nd, 1st, 3rd
  const podiumClass = ['podium-2','podium-1','podium-3'];
  const podiumLabel = ['🥈','🥇','🥉'];
  const podiumHeight = ['65px','90px','50px'];

  podium.innerHTML = '';
  podiumOrder.forEach((rank,i)=>{
    const entry = lb[rank];
    if(!entry){podium.innerHTML+='<div style="flex:1"></div>';return;}
    podium.innerHTML += `
      <div class="podium-item ${podiumClass[i]}">
        <div class="podium-avatar">${entry.name.charAt(0).toUpperCase()}</div>
        <div class="podium-name">${entry.name}</div>
        <div class="podium-score">${entry.points} pts</div>
        <div class="podium-block" style="height:${podiumHeight[i]}">${podiumLabel[i]}</div>
      </div>`;
  });

  // Full list
  list.innerHTML = lb.map((entry,i)=>{
    const rankClass = i===0?'r1':i===1?'r2':i===2?'r3':'rn';
    const rankLabel = i===0?'🥇':i===1?'🥈':i===2?'🥉':`#${i+1}`;
    const isCurrent = entry.name===playerName && i===lb.findIndex(e=>e.name===playerName&&e.points===entry.points);
    return `
    <div class="lb-item ${isCurrent?'current-user':''}">
      <div class="lb-rank ${rankClass}">${rankLabel}</div>
      <div class="lb-avatar">${entry.name.charAt(0).toUpperCase()}</div>
      <div class="lb-info">
        <div class="lb-name">${entry.name} ${isCurrent?'<span style="font-size:10px;color:var(--primary)">(You)</span>':''}</div>
        <div class="lb-meta">${entry.date} · ${entry.time} · Avg ${entry.avgTime}s</div>
      </div>
      <div class="lb-score-wrap">
        <div class="lb-score">${entry.points}</div>
        <div class="lb-pct">${entry.score}/8 · ${entry.pct}%</div>
        <div class="lb-stars">${entry.stars}</div>
      </div>
    </div>`;
  }).join('');

  if(!lb.length){
    list.innerHTML = `<div style="text-align:center;padding:40px;color:var(--text-muted);">No scores yet. Be the first! 🚀</div>`;
  }

  showScreen('leaderboardScreen');
}

// ══════════════════════════════════════════
// RETRY
// ══════════════════════════════════════════
function retryQuiz(){
  showScreen('welcomeScreen');
  document.getElementById('playerName').value = playerName;
}

// ══════════════════════════════════════════
// TOAST
// ══════════════════════════════════════════
function showToast(msg){
  const t = document.getElementById('toast');
  t.textContent = msg;
  t.classList.add('show');
  setTimeout(()=>t.classList.remove('show'),2500);
}

// ══════════════════════════════════════════
// INIT
// ══════════════════════════════════════════
document.addEventListener('DOMContentLoaded',()=>{
  createParticles();
  document.getElementById('playerName').addEventListener('keypress',e=>{
    if(e.key==='Enter') startQuiz();
  });
});
</script>
</body>
</html>
