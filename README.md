<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>SteelGuard AI — Predictive Maintenance</title>
<link href="https://fonts.googleapis.com/css2?family=Montserrat:wght@300;400;500;600;700;800;900&family=Orbitron:wght@400;600;700;900&family=Share+Tech+Mono&display=swap" rel="stylesheet">
<script src="https://cdnjs.cloudflare.com/ajax/libs/Chart.js/4.4.0/chart.umd.min.js"></script>
<style>
/* ═══════════════════════════════════════════
   ROOT & RESET
═══════════════════════════════════════════ */
*{margin:0;padding:0;box-sizing:border-box;}
:root{
  --bg1:#0e0818;
  --bg2:#130d20;
  --bg3:#1a1230;
  --violet:#7c3aed;
  --violet-light:#a78bfa;
  --violet-glow:rgba(124,58,237,0.35);
  --purple:#9333ea;
  --lavender:#c4b5fd;
  --pink:#e879f9;
  --pink-soft:#f0abfc;
  --cyan:#22d3ee;
  --green:#34d399;
  --yellow:#fbbf24;
  --red:#f87171;
  --orange:#fb923c;
  --text:#ede9fe;
  --muted:#7c6fa0;
  --glass:rgba(255,255,255,0.04);
  --glass-border:rgba(167,139,250,0.2);
  --glass-hover:rgba(255,255,255,0.07);
  --font:'Montserrat',sans-serif;
  --nav:240px;
  --radius:16px;
  --radius-sm:10px;
}

body{
  font-family:var(--font);
  background:var(--bg1);
  color:var(--text);
  min-height:100vh;
  overflow:hidden;
  display:flex;
}

/* Animated mesh background */
body::before{
  content:'';
  position:fixed;inset:0;
  background:
    radial-gradient(ellipse 80% 60% at 20% 10%, rgba(124,58,237,0.18) 0%, transparent 60%),
    radial-gradient(ellipse 60% 50% at 80% 80%, rgba(147,51,234,0.15) 0%, transparent 55%),
    radial-gradient(ellipse 40% 40% at 60% 30%, rgba(232,121,249,0.08) 0%, transparent 50%);
  pointer-events:none;z-index:0;
  will-change:transform;
  animation:meshShift 18s ease-in-out infinite alternate;
}
@keyframes meshShift{
  from{transform:scale(1) rotate(0deg);}
  to{transform:scale(1.03) rotate(0.6deg);}
}

/* Floating orbs */
.orb{
  position:fixed;border-radius:50%;filter:blur(80px);
  pointer-events:none;z-index:0;
  will-change:transform;
  animation:orbFloat 10s ease-in-out infinite alternate;
}
.orb1{width:320px;height:320px;background:rgba(124,58,237,0.12);top:-100px;left:-100px;}
.orb2{width:240px;height:240px;background:rgba(232,121,249,0.1);bottom:-80px;right:-80px;animation-delay:-5s;}
.orb3{width:160px;height:160px;background:rgba(34,211,238,0.08);top:50%;left:60%;animation-delay:-2.5s;}
@keyframes orbFloat{
  from{transform:translate(0,0) scale(1);}
  to{transform:translate(30px,20px) scale(1.1);}
}

/* Grid texture */
body::after{
  content:'';position:fixed;inset:0;
  background-image:linear-gradient(rgba(167,139,250,0.04) 1px,transparent 1px),linear-gradient(90deg,rgba(167,139,250,0.04) 1px,transparent 1px);
  background-size:50px 50px;
  pointer-events:none;z-index:0;
}

/* ═══════════════════════════════════════════
   GLASS MIXIN
═══════════════════════════════════════════ */
.glass{
  background:var(--glass);
  backdrop-filter:blur(14px) saturate(1.6);
  -webkit-backdrop-filter:blur(14px) saturate(1.6);
  border:1px solid var(--glass-border);
  border-radius:var(--radius);
}
.glass:hover{background:var(--glass-hover);}

/* ═══════════════════════════════════════════
   SIDEBAR
═══════════════════════════════════════════ */
.sidebar{
  width:var(--nav);flex-shrink:0;
  position:fixed;height:100vh;z-index:100;
  background:rgba(14,8,24,0.7);
  backdrop-filter:blur(22px);
  border-right:1px solid var(--glass-border);
  display:flex;flex-direction:column;
  overflow:hidden;
}

.sidebar-glow{
  position:absolute;top:0;left:0;right:0;height:200px;
  background:radial-gradient(ellipse at 50% 0%, rgba(124,58,237,0.3),transparent 70%);
  pointer-events:none;
}

.brand{padding:24px 20px 20px;position:relative;}
.brand-logo{
  width:48px;height:48px;border-radius:14px;
  background:linear-gradient(135deg,#7c3aed,#c026d3);
  display:flex;align-items:center;justify-content:center;
  font-size:1.4rem;margin-bottom:12px;
  box-shadow:0 0 30px rgba(124,58,237,0.5),inset 0 1px 0 rgba(255,255,255,0.2);
}
.brand-name{font-size:1.05rem;font-weight:800;color:#fff;letter-spacing:1.5px;}
.brand-sub{font-size:0.6rem;font-weight:600;color:var(--muted);letter-spacing:3px;text-transform:uppercase;margin-top:3px;}
.brand-divider{height:1px;background:linear-gradient(90deg,var(--violet-glow),transparent);margin-top:16px;}

.nav{flex:1;padding:12px 14px;overflow-y:auto;display:flex;flex-direction:column;gap:3px;}
.nav::-webkit-scrollbar{width:0;}

.nav-group-label{
  font-size:0.58rem;font-weight:700;color:var(--muted);
  letter-spacing:3px;text-transform:uppercase;
  padding:12px 8px 6px;
}

.nav-item{
  display:flex;align-items:center;gap:10px;
  padding:10px 12px;border-radius:10px;
  cursor:pointer;font-size:0.78rem;font-weight:600;
  color:var(--muted);transition:all 0.25s;
  border:1px solid transparent;user-select:none;
  position:relative;
}
.nav-item:hover{color:var(--lavender);background:rgba(167,139,250,0.08);border-color:rgba(167,139,250,0.15);}
.nav-item.active{
  color:#fff;
  background:linear-gradient(135deg,rgba(124,58,237,0.3),rgba(147,51,234,0.2));
  border-color:rgba(167,139,250,0.35);
  box-shadow:0 4px 20px rgba(124,58,237,0.2),inset 0 1px 0 rgba(255,255,255,0.08);
}
.nav-item.active::before{
  content:'';position:absolute;left:0;top:20%;bottom:20%;
  width:3px;border-radius:2px;
  background:linear-gradient(to bottom,var(--violet-light),var(--pink));
}
.nav-icon{font-size:1rem;width:22px;text-align:center;}
.nav-badge{
  margin-left:auto;font-size:0.6rem;font-weight:700;
  background:var(--red);color:#fff;
  padding:2px 7px;border-radius:20px;
  display:none;
}
.nav-badge.show{display:block;}

.sidebar-footer{
  padding:16px 20px;
  border-top:1px solid rgba(167,139,250,0.1);
}
.live-pill{
  display:flex;align-items:center;gap:8px;
  font-size:0.68rem;font-weight:600;color:var(--green);
}
.live-dot{
  width:8px;height:8px;border-radius:50%;background:var(--green);
  box-shadow:0 0 8px var(--green);
  animation:livePulse 2s infinite;
}
@keyframes livePulse{0%,100%{box-shadow:0 0 8px var(--green);}50%{box-shadow:0 0 16px var(--green),0 0 24px rgba(52,211,153,0.3);}}
.footer-info{font-size:0.62rem;color:var(--muted);font-weight:500;margin-top:4px;}

/* ═══════════════════════════════════════════
   MAIN AREA
═══════════════════════════════════════════ */
.main{
  margin-left:var(--nav);
  flex:1;display:flex;flex-direction:column;
  height:100vh;overflow:hidden;position:relative;z-index:1;
}

/* Topbar */
.topbar{
  height:64px;
  background:rgba(14,8,24,0.6);
  backdrop-filter:blur(16px);
  border-bottom:1px solid var(--glass-border);
  display:flex;align-items:center;justify-content:space-between;
  padding:0 28px;flex-shrink:0;
}
.topbar-left h1{font-size:1.05rem;font-weight:700;color:#fff;}
.topbar-left p{font-size:0.68rem;font-weight:500;color:var(--muted);margin-top:2px;}
.topbar-right{display:flex;align-items:center;gap:14px;}

#clock{
  font-size:0.78rem;font-weight:700;color:var(--lavender);
  background:rgba(167,139,250,0.08);
  padding:6px 14px;border-radius:8px;
  border:1px solid rgba(167,139,250,0.15);
}

.status-pill{
  padding:7px 16px;border-radius:8px;
  font-size:0.72rem;font-weight:700;letter-spacing:0.5px;
  border:1px solid;transition:all 0.4s;cursor:default;
}
.s-normal {background:rgba(52,211,153,0.1);color:var(--green);border-color:rgba(52,211,153,0.25);}
.s-warning{background:rgba(251,191,36,0.1);color:var(--yellow);border-color:rgba(251,191,36,0.3);animation:warnGlow 2s infinite;}
.s-critical{background:rgba(248,113,113,0.12);color:var(--red);border-color:rgba(248,113,113,0.35);animation:critGlow 1s infinite;}
@keyframes warnGlow{50%{box-shadow:0 0 16px rgba(251,191,36,0.3);}}
@keyframes critGlow{50%{box-shadow:0 0 20px rgba(248,113,113,0.4);}}

/* Content */
.content{flex:1;overflow-y:auto;padding:24px 28px 32px;}
.content::-webkit-scrollbar{width:5px;}
.content::-webkit-scrollbar-thumb{background:rgba(167,139,250,0.2);border-radius:3px;}

/* Pages */
.page{display:none;content-visibility:auto;}
.page.active{display:block;content-visibility:visible;animation:pageIn 0.3s cubic-bezier(0.4,0,0.2,1);}
@keyframes pageIn{from{opacity:0;transform:translateY(12px);}to{opacity:1;transform:none;}}

/* ═══════════════════════════════════════════
   GLASS CARDS
═══════════════════════════════════════════ */
.card{
  background:rgba(255,255,255,0.04);
  backdrop-filter:blur(14px);
  border:1px solid rgba(167,139,250,0.15);
  border-radius:var(--radius);
  padding:20px;
  position:relative;overflow:hidden;
  contain:paint;
  transition:border-color 0.3s,box-shadow 0.3s;
}
.card:hover{border-color:rgba(167,139,250,0.3);box-shadow:0 8px 32px rgba(124,58,237,0.1);}
.card::before{
  content:'';position:absolute;top:0;left:0;right:0;height:1px;
  background:linear-gradient(90deg,rgba(167,139,250,0.5),rgba(232,121,249,0.3),transparent);
}

/* ─── GLASS-ONLY for chart containers ─── */
.glass-chart-wrap{
  background:rgba(255,255,255,0.038);
  backdrop-filter:blur(20px) saturate(1.5);
  -webkit-backdrop-filter:blur(20px) saturate(1.5);
  border:1px solid rgba(255,255,255,0.08);
  border-radius:var(--radius);
  padding:20px;
  position:relative;overflow:hidden;
  box-shadow:0 8px 36px rgba(0,0,0,0.38),inset 0 1px 0 rgba(255,255,255,0.04);
  transition:border-color 0.3s,box-shadow 0.3s;
}
.glass-chart-wrap:hover{
  border-color:rgba(255,255,255,0.13);
  box-shadow:0 14px 48px rgba(0,0,0,0.48),inset 0 1px 0 rgba(255,255,255,0.07);
}
.glass-chart-wrap::before{content:'';position:absolute;top:0;left:0;right:0;height:1px;opacity:.75;}
.gcw-red::before{background:linear-gradient(90deg,#ef4444,transparent);}
.gcw-violet::before{background:linear-gradient(90deg,#7c3aed,transparent);}
.gcw-green::before{background:linear-gradient(90deg,#10b981,transparent);}
.gcw-blue::before{background:linear-gradient(90deg,#3b82f6,transparent);}
.gcw-purple::before{background:linear-gradient(90deg,#c026d3,transparent);}
.gcw-multi::before{background:linear-gradient(90deg,#7c3aed,#3b82f6,#10b981);}

.card-title{
  font-size:0.68rem;font-weight:700;color:var(--muted);
  text-transform:uppercase;letter-spacing:2px;
  margin-bottom:16px;display:flex;align-items:center;gap:8px;
}
.card-title .t-icon{
  width:26px;height:26px;border-radius:7px;
  display:flex;align-items:center;justify-content:center;
  font-size:0.85rem;
  background:rgba(167,139,250,0.12);border:1px solid rgba(167,139,250,0.2);
}

/* ═══════════════════════════════════════════
   KPI CARDS
═══════════════════════════════════════════ */
.kpi{
  background:rgba(255,255,255,0.04);
  backdrop-filter:blur(14px);
  border:1px solid rgba(167,139,250,0.15);
  border-radius:var(--radius);padding:20px;
  position:relative;overflow:hidden;
  transition:all 0.3s;cursor:default;
  contain:paint;
}
.kpi:hover{transform:translateY(-3px);box-shadow:0 12px 40px rgba(124,58,237,0.15);}
.kpi-glow{
  position:absolute;top:-20px;right:-20px;
  width:80px;height:80px;border-radius:50%;
  filter:blur(30px);opacity:0.4;
}
.kpi-label{font-size:0.62rem;font-weight:700;color:var(--muted);text-transform:uppercase;letter-spacing:2px;margin-bottom:10px;}
.kpi-value{font-size:2.4rem;font-weight:800;line-height:1;color:#fff;font-variant-numeric:tabular-nums;}
.kpi-unit{font-size:0.68rem;font-weight:600;color:var(--muted);margin-top:4px;}
.kpi-bar{margin-top:12px;height:3px;background:rgba(255,255,255,0.06);border-radius:2px;overflow:hidden;}
.kpi-bar-fill{height:100%;border-radius:2px;transition:width 0.7s cubic-bezier(0.4,0,0.2,1);}
.kpi-status{position:absolute;top:16px;right:16px;font-size:0.68rem;font-weight:700;}
.kpi.warn{border-color:rgba(251,191,36,0.3);box-shadow:0 0 20px rgba(251,191,36,0.08);}
.kpi.crit{border-color:rgba(248,113,113,0.4);box-shadow:0 0 20px rgba(248,113,113,0.1);animation:kpiCrit 1.5s infinite;}
@keyframes kpiCrit{50%{box-shadow:0 0 30px rgba(248,113,113,0.2);}}

/* ═══════════════════════════════════════════
   GRIDS
═══════════════════════════════════════════ */
.g4{display:grid;grid-template-columns:repeat(4,1fr);gap:16px;}
.g3{display:grid;grid-template-columns:repeat(3,1fr);gap:16px;}
.g2{display:grid;grid-template-columns:repeat(2,1fr);gap:16px;}
.g21{display:grid;grid-template-columns:2fr 1fr;gap:16px;}
.g12{display:grid;grid-template-columns:1fr 2fr;gap:16px;}
.mb{margin-bottom:18px;}

/* ═══════════════════════════════════════════
   SECTION HEADER
═══════════════════════════════════════════ */
.sec-head{margin-bottom:20px;}
.sec-head h1{font-size:1.5rem;font-weight:800;color:#fff;display:flex;align-items:center;gap:10px;}
.sec-head h1 .emoji{
  width:38px;height:38px;border-radius:10px;
  display:inline-flex;align-items:center;justify-content:center;font-size:1.1rem;
  background:linear-gradient(135deg,rgba(124,58,237,0.3),rgba(147,51,234,0.2));
  border:1px solid rgba(167,139,250,0.25);
}
.sec-head p{font-size:0.78rem;font-weight:500;color:var(--muted);margin-top:6px;padding-left:48px;}

/* ═══════════════════════════════════════════
   BADGES & TABLE
═══════════════════════════════════════════ */
.badge{display:inline-block;padding:3px 10px;border-radius:20px;font-size:0.62rem;font-weight:700;letter-spacing:1px;}
.b-green{background:rgba(52,211,153,0.15);color:var(--green);border:1px solid rgba(52,211,153,0.25);}
.b-red{background:rgba(248,113,113,0.15);color:var(--red);border:1px solid rgba(248,113,113,0.25);}
.b-yellow{background:rgba(251,191,36,0.15);color:var(--yellow);border:1px solid rgba(251,191,36,0.25);}
.b-violet{background:rgba(167,139,250,0.15);color:var(--lavender);border:1px solid rgba(167,139,250,0.25);}

.gtable{width:100%;border-collapse:collapse;font-size:0.78rem;}
.gtable th{text-align:left;padding:10px 14px;font-size:0.6rem;font-weight:700;color:var(--muted);text-transform:uppercase;letter-spacing:2px;border-bottom:1px solid rgba(167,139,250,0.1);}
.gtable td{padding:11px 14px;border-bottom:1px solid rgba(167,139,250,0.06);font-weight:500;}
.gtable tr:hover td{background:rgba(167,139,250,0.05);}
.gtable tr:last-child td{border:none;}

/* ═══════════════════════════════════════════
   ALERT ROWS
═══════════════════════════════════════════ */
.alert-row{
  display:flex;align-items:flex-start;gap:12px;
  padding:10px 14px;border-radius:10px;margin-bottom:6px;
  font-size:0.75rem;font-weight:600;
  border-left:3px solid;
  backdrop-filter:blur(10px);
  transition:background 0.2s;
}
.alert-row:hover{background:rgba(255,255,255,0.04);}
.alert-row.crit{border-color:var(--red);background:rgba(248,113,113,0.06);}
.alert-row.warn{border-color:var(--yellow);background:rgba(251,191,36,0.05);}
.alert-row.ok{border-color:var(--green);background:rgba(52,211,153,0.05);}
.alert-row.info{border-color:var(--violet-light);background:rgba(167,139,250,0.06);}
.at{opacity:0.5;font-size:0.62rem;flex-shrink:0;font-family:monospace;margin-top:2px;}
.alert-tag-ok,.alert-tag-info,.alert-tag-crit,.alert-tag-warn{
  font-size:0.55rem;font-weight:800;letter-spacing:0.08em;
  border-radius:4px;padding:2px 6px;flex-shrink:0;margin-top:1px;font-family:Orbitron,sans-serif;
}
.alert-tag-ok{background:rgba(52,211,153,0.1);color:rgba(52,211,153,0.8);border:1px solid rgba(52,211,153,0.25);}
.alert-tag-info{background:rgba(167,139,250,0.1);color:rgba(167,139,250,0.8);border:1px solid rgba(167,139,250,0.2);}
.alert-tag-crit{background:rgba(248,113,113,0.1);color:rgba(248,113,113,0.9);border:1px solid rgba(248,113,113,0.25);}
.alert-tag-warn{background:rgba(251,191,36,0.1);color:rgba(251,191,36,0.9);border:1px solid rgba(251,191,36,0.2);}

/* ═══════════════════════════════════════════
   DOC PAGE STYLES
═══════════════════════════════════════════ */
.doc-hero{
  background:linear-gradient(135deg,rgba(124,58,237,0.25),rgba(147,51,234,0.15));
  border:1px solid rgba(167,139,250,0.25);
  border-radius:20px;padding:36px;margin-bottom:24px;
  position:relative;overflow:hidden;
}
.doc-hero::before{
  content:'';position:absolute;inset:0;
  background:radial-gradient(ellipse at 80% 50%,rgba(232,121,249,0.1),transparent 60%);
}
.doc-hero h1{font-size:2rem;font-weight:900;color:#fff;margin-bottom:8px;}
.doc-hero p{font-size:0.88rem;color:var(--lavender);font-weight:500;max-width:600px;line-height:1.7;}

/* Voice player */
.voice-player{
  background:rgba(255,255,255,0.05);
  backdrop-filter:blur(20px);
  border:1px solid rgba(167,139,250,0.2);
  border-radius:var(--radius);padding:20px;
  margin-bottom:24px;
}
.voice-header{display:flex;align-items:center;gap:12px;margin-bottom:14px;}
.voice-icon{
  width:44px;height:44px;border-radius:12px;
  background:linear-gradient(135deg,var(--violet),var(--purple));
  display:flex;align-items:center;justify-content:center;
  font-size:1.2rem;box-shadow:0 4px 16px rgba(124,58,237,0.4);
  flex-shrink:0;
}
.voice-title{font-size:0.95rem;font-weight:700;color:#fff;}
.voice-sub{font-size:0.7rem;color:var(--muted);font-weight:500;}

.voice-controls{display:flex;align-items:center;gap:14px;margin-bottom:12px;}
.voice-btn{
  width:44px;height:44px;border-radius:50%;border:none;cursor:pointer;
  display:flex;align-items:center;justify-content:center;
  font-size:1.1rem;transition:all 0.2s;
}
.voice-btn-play{
  background:linear-gradient(135deg,var(--violet),var(--purple));
  box-shadow:0 4px 20px rgba(124,58,237,0.4);
  color:#fff;
}
.voice-btn-play:hover{transform:scale(1.1);box-shadow:0 6px 28px rgba(124,58,237,0.6);}
.voice-btn-small{
  background:rgba(255,255,255,0.06);border:1px solid rgba(167,139,250,0.2);
  color:var(--lavender);width:36px;height:36px;font-size:0.85rem;
}
.voice-btn-small:hover{background:rgba(167,139,250,0.1);}

.voice-progress{flex:1;display:flex;flex-direction:column;gap:6px;}
.progress-track{
  height:5px;background:rgba(255,255,255,0.08);border-radius:3px;
  overflow:hidden;cursor:pointer;
}
.progress-fill{
  height:100%;border-radius:3px;
  background:linear-gradient(90deg,var(--violet),var(--pink));
  transition:width 0.5s linear;width:0%;
}
.progress-labels{display:flex;justify-content:space-between;font-size:0.62rem;color:var(--muted);font-weight:600;}

.voice-sections{display:flex;gap:8px;flex-wrap:wrap;}
.voice-section-btn{
  padding:6px 14px;border-radius:8px;
  background:rgba(167,139,250,0.08);
  border:1px solid rgba(167,139,250,0.15);
  color:var(--lavender);font-size:0.7rem;font-weight:600;
  cursor:pointer;transition:all 0.2s;font-family:var(--font);
}
.voice-section-btn:hover{background:rgba(167,139,250,0.18);border-color:rgba(167,139,250,0.35);}
.voice-section-btn.active{background:rgba(124,58,237,0.3);border-color:var(--violet-light);color:#fff;}

.voice-text-box{
  background:rgba(0,0,0,0.2);border-radius:10px;padding:14px 16px;
  font-size:0.82rem;line-height:1.8;color:var(--text);font-weight:500;
  border:1px solid rgba(167,139,250,0.1);
  min-height:80px;position:relative;
}
.voice-highlight{
  background:rgba(124,58,237,0.2);
  border-radius:4px;padding:0 3px;
  color:#fff;font-weight:600;
}

/* Doc sections */
.doc-section{
  background:rgba(255,255,255,0.03);
  border:1px solid rgba(167,139,250,0.12);
  border-radius:var(--radius);padding:24px;
  margin-bottom:16px;
  transition:border-color 0.3s;
}
.doc-section:hover{border-color:rgba(167,139,250,0.25);}
.doc-section h2{font-size:1rem;font-weight:700;color:#fff;margin-bottom:12px;display:flex;align-items:center;gap:10px;}
.doc-step{
  display:flex;gap:14px;margin-bottom:14px;align-items:flex-start;
}
.step-num{
  width:28px;height:28px;border-radius:8px;
  background:linear-gradient(135deg,rgba(124,58,237,0.4),rgba(147,51,234,0.3));
  border:1px solid rgba(167,139,250,0.3);
  display:flex;align-items:center;justify-content:center;
  font-size:0.72rem;font-weight:800;color:var(--lavender);flex-shrink:0;
}
.step-content h3{font-size:0.82rem;font-weight:700;color:var(--lavender);margin-bottom:4px;}
.step-content p{font-size:0.76rem;color:var(--muted);line-height:1.7;font-weight:500;}

.tech-pill{
  display:inline-block;margin:3px;padding:4px 12px;border-radius:6px;
  font-size:0.68rem;font-weight:700;letter-spacing:1px;
  background:rgba(124,58,237,0.15);border:1px solid rgba(167,139,250,0.2);
  color:var(--lavender);
}

.info-box{
  background:rgba(124,58,237,0.1);border:1px solid rgba(167,139,250,0.2);
  border-radius:10px;padding:14px 16px;margin-top:12px;
  font-size:0.78rem;line-height:1.7;color:var(--lavender);font-weight:500;
}
.info-box strong{color:#fff;}

/* Sensor card in doc */
.sensor-card{
  background:rgba(255,255,255,0.03);border:1px solid rgba(167,139,250,0.12);
  border-radius:12px;padding:16px;text-align:center;
}
.sensor-card .s-icon{font-size:1.8rem;margin-bottom:8px;}
.sensor-card h4{font-size:0.78rem;font-weight:700;color:#fff;margin-bottom:4px;}
.sensor-card p{font-size:0.68rem;color:var(--muted);font-weight:500;line-height:1.6;}

/* Canvas fix */
canvas{max-height:220px;}

/* ═══════════════════════════════════════════
   MOTOR DIGITAL TWIN — NEW PAGES STYLES
   (backend features from JARVIS, website theme)
═══════════════════════════════════════════ */

/* Mode control buttons */
.twin-controls{display:flex;gap:8px;flex-wrap:wrap;margin-bottom:18px;align-items:center;}
.twin-btn{
  font-family:var(--font);font-size:0.7rem;font-weight:700;
  padding:8px 16px;border-radius:8px;cursor:pointer;
  border:1px solid rgba(167,139,250,0.2);
  background:rgba(255,255,255,0.04);
  color:var(--muted);transition:all 0.2s;letter-spacing:0.5px;
}
.twin-btn:hover{color:var(--lavender);border-color:rgba(167,139,250,0.4);background:rgba(167,139,250,0.08);}
.twin-btn.active{color:#fff;background:linear-gradient(135deg,rgba(124,58,237,0.35),rgba(147,51,234,0.25));border-color:var(--violet-light);box-shadow:0 0 16px rgba(124,58,237,0.2);}
.twin-btn.fault-btn.active{color:var(--red);border-color:rgba(248,113,113,0.5);background:rgba(248,113,113,0.08);box-shadow:0 0 16px rgba(248,113,113,0.15);}
.twin-btn.warn-btn.active{color:var(--yellow);border-color:rgba(251,191,36,0.5);background:rgba(251,191,36,0.06);}
.twin-reset-btn{
  margin-left:auto;font-family:var(--font);font-size:0.7rem;font-weight:600;
  padding:8px 16px;border-radius:8px;cursor:pointer;
  border:1px solid rgba(167,139,250,0.15);background:rgba(255,255,255,0.03);
  color:var(--muted);transition:all 0.2s;
}
.twin-reset-btn:hover{color:var(--lavender);border-color:rgba(167,139,250,0.35);}

/* Arc gauge cards for digital twin */
.gauge-grid{display:grid;grid-template-columns:repeat(4,1fr);gap:14px;margin-bottom:18px;}
.gauge-card-wrap{
  background:rgba(255,255,255,0.04);
  border:1px solid rgba(167,139,250,0.15);
  border-radius:var(--radius);overflow:hidden;
  transition:border-color 0.4s,box-shadow 0.4s;
  position:relative;
}
.gauge-card-wrap::before{content:'';position:absolute;top:0;left:0;right:0;height:1px;background:linear-gradient(90deg,transparent,rgba(167,139,250,0.4),transparent);}
.gauge-card-wrap.alarm{border-color:rgba(248,113,113,0.5);box-shadow:0 0 24px rgba(248,113,113,0.12);}
.gauge-card-wrap.alarm::before{background:linear-gradient(90deg,transparent,rgba(248,113,113,0.6),transparent);}
.gauge-card-wrap.warning{border-color:rgba(251,191,36,0.4);box-shadow:0 0 18px rgba(251,191,36,0.08);}
.gauge-card-wrap.warning::before{background:linear-gradient(90deg,transparent,rgba(251,191,36,0.5),transparent);}
.gauge-canvas-el{width:100%;display:block;}

/* Live sensor chart (raw canvas in glass wrap) */
.twin-chart-canvas{width:100%;height:150px;display:block;}

/* Anatomy canvases */
.anatomy-canvas-wrap{
  position:relative;width:100%;border-radius:10px;overflow:hidden;
  background:rgba(0,5,18,0.85);border:1px solid rgba(167,139,250,0.12);
}
.anatomy-canvas-wrap canvas{width:100%;display:block;}

/* Parts status chips */
.parts-status-grid{
  display:grid;grid-template-columns:repeat(4,1fr);gap:8px;
  padding:16px;
}
.part-chip-sg{
  display:flex;align-items:center;gap:7px;
  padding:8px 10px;border-radius:8px;
  background:rgba(255,255,255,0.03);
  border:1px solid rgba(167,139,250,0.1);
  transition:all 0.4s;
}
.part-chip-sg.part-alert{border-color:rgba(248,113,113,0.55);background:rgba(248,113,113,0.07);animation:chipFlare 0.9s infinite;}
.part-chip-sg.part-warn{border-color:rgba(251,191,36,0.45);background:rgba(251,191,36,0.05);}
@keyframes chipFlare{0%,100%{box-shadow:none}50%{box-shadow:0 0 12px rgba(248,113,113,0.25)}}
.part-dot-sg{width:6px;height:6px;border-radius:50%;background:rgba(167,139,250,0.3);flex-shrink:0;transition:all 0.4s;}
.part-chip-sg.part-alert .part-dot-sg{background:var(--red);box-shadow:0 0 8px rgba(248,113,113,0.8);animation:dotBlink 0.7s infinite;}
.part-chip-sg.part-warn .part-dot-sg{background:var(--yellow);box-shadow:0 0 6px rgba(251,191,36,0.6);}
@keyframes dotBlink{0%,100%{opacity:1}50%{opacity:0.2}}
.part-name-sg{font-size:0.65rem;font-weight:700;color:var(--muted);letter-spacing:0.5px;text-transform:uppercase;}
.part-chip-sg.part-alert .part-name-sg{color:var(--red);}
.part-chip-sg.part-warn .part-name-sg{color:var(--yellow);}

/* Anatomy banners */
.anatomy-fault-banner,.anatomy-warn-banner{
  display:none;align-items:center;gap:10px;
  padding:10px 16px;border-radius:10px;margin-bottom:16px;
  font-size:0.78rem;font-weight:600;
}
.anatomy-fault-banner{background:rgba(248,113,113,0.08);border:1px solid rgba(248,113,113,0.3);color:var(--red);animation:bannerPulse 1.5s infinite;}
.anatomy-warn-banner{background:rgba(251,191,36,0.06);border:1px solid rgba(251,191,36,0.28);color:var(--yellow);}
.anatomy-fault-banner.active,.anatomy-warn-banner.active{display:flex;}
@keyframes bannerPulse{0%,100%{border-color:rgba(248,113,113,0.3)}50%{border-color:rgba(248,113,113,0.65);box-shadow:0 0 16px rgba(248,113,113,0.1)}}

/* 3D Motor View */
.motor3d-wrap{
  position:relative;width:100%;height:300px;border-radius:10px;
  background:radial-gradient(ellipse at 50% 40%,rgba(124,58,237,0.12) 0%,rgba(0,5,18,0.98) 70%);
  border:1px solid rgba(167,139,250,0.12);cursor:grab;overflow:hidden;
}
.motor3d-wrap:active{cursor:grabbing;}
#canvas-3d{width:100%;height:100%;display:block;}
.motor3d-hint{
  position:absolute;bottom:8px;left:50%;transform:translateX(-50%);
  font-size:0.62rem;color:rgba(167,139,250,0.35);pointer-events:none;white-space:nowrap;
}
.motor3d-badge{
  position:absolute;top:10px;right:10px;font-size:0.6rem;color:rgba(167,139,250,0.4);
  letter-spacing:2px;border:1px solid rgba(167,139,250,0.15);
  padding:3px 8px;border-radius:6px;background:rgba(14,8,24,0.6);pointer-events:none;
}
.explode-bar-wrap{
  position:absolute;bottom:28px;left:50%;transform:translateX(-50%);
  display:flex;align-items:center;gap:8px;
  font-size:0.68rem;color:rgba(167,139,250,0.5);
  background:rgba(14,8,24,0.6);padding:5px 12px;border-radius:8px;
  border:1px solid rgba(167,139,250,0.12);
}
.explode-bar-wrap input[type=range]{
  -webkit-appearance:none;width:90px;height:2px;
  background:rgba(167,139,250,0.15);border-radius:1px;outline:none;cursor:pointer;
}
.explode-bar-wrap input[type=range]::-webkit-slider-thumb{
  -webkit-appearance:none;width:10px;height:10px;border-radius:50%;
  background:var(--violet-light);box-shadow:0 0 6px rgba(167,139,250,0.6);cursor:pointer;
}
.m3d-btn{
  font-family:var(--font);font-size:0.68rem;font-weight:600;
  padding:5px 12px;border-radius:7px;border:1px solid rgba(167,139,250,0.18);
  background:rgba(255,255,255,0.04);color:var(--muted);cursor:pointer;transition:all 0.2s;
}
.m3d-btn:hover{color:var(--lavender);border-color:rgba(167,139,250,0.4);}
.m3d-btn.active{color:#fff;border-color:var(--violet-light);background:rgba(124,58,237,0.15);}

/* Damage pins */
.damage-pin{position:absolute;pointer-events:none;z-index:10;}
.damage-pin-dot{
  width:10px;height:10px;border-radius:50%;
  border:2px solid var(--red);background:rgba(248,113,113,0.3);
  box-shadow:0 0 12px rgba(248,113,113,0.8);
  animation:pinPulse 0.8s ease-in-out infinite;
  transform:translate(-50%,-50%);position:relative;
}
.damage-pin-dot.warn{border-color:var(--yellow);background:rgba(251,191,36,0.25);box-shadow:0 0 10px rgba(251,191,36,0.7);}
@keyframes pinPulse{0%,100%{transform:translate(-50%,-50%) scale(1);opacity:1}50%{transform:translate(-50%,-50%) scale(1.45);opacity:0.65}}
.damage-pin-ring{
  position:absolute;width:22px;height:22px;border-radius:50%;
  border:1px solid rgba(248,113,113,0.6);top:0;left:0;
  transform:translate(-50%,-50%);animation:pinRing 1.2s ease-out infinite;
}
.damage-pin-ring.warn{border-color:rgba(251,191,36,0.6);}
@keyframes pinRing{0%{width:12px;height:12px;opacity:0.9}100%{width:32px;height:32px;opacity:0;margin:-5px}}
.damage-label{
  position:absolute;left:12px;top:-5px;
  font-size:0.62rem;color:rgba(248,113,113,0.9);white-space:nowrap;
  text-shadow:0 0 6px rgba(248,113,113,0.7);
  background:rgba(14,8,24,0.8);padding:1px 5px;border-radius:4px;
  border-left:1px solid rgba(248,113,113,0.4);
}
.damage-label.warn{color:rgba(251,191,36,0.9);text-shadow:0 0 6px rgba(251,191,36,0.7);border-left-color:rgba(251,191,36,0.4);}

/* Fault injection form */
.fault-select-wrap{width:100%;margin-bottom:14px;}
.fault-select-lg{
  font-family:var(--font);font-size:0.82rem;padding:10px 14px;
  border:1px solid rgba(167,139,250,0.2);background:rgba(14,8,24,0.8);
  color:var(--text);border-radius:10px;cursor:pointer;outline:none;width:100%;transition:border-color 0.2s;
}
.fault-select-lg:focus{border-color:var(--violet-light);}
.fault-select-lg option{background:#0e0818;}
.severity-slider{
  width:100%;-webkit-appearance:none;height:3px;background:rgba(167,139,250,0.15);
  border-radius:2px;outline:none;cursor:pointer;
}
.severity-slider::-webkit-slider-thumb{
  -webkit-appearance:none;width:14px;height:14px;border-radius:50%;
  background:var(--violet-light);box-shadow:0 0 10px rgba(167,139,250,0.6);cursor:pointer;
}
.inject-btn{
  font-family:var(--font);font-size:0.78rem;font-weight:700;
  padding:11px 24px;border:1px solid rgba(248,113,113,0.4);
  background:rgba(248,113,113,0.08);color:var(--red);
  border-radius:10px;cursor:pointer;width:100%;margin-bottom:8px;transition:all 0.2s;
}
.inject-btn:hover{background:rgba(248,113,113,0.16);box-shadow:0 0 20px rgba(248,113,113,0.2);}
.reset-btn-lg{
  font-family:var(--font);font-size:0.78rem;font-weight:600;
  padding:11px 24px;border:1px solid rgba(167,139,250,0.18);
  background:rgba(255,255,255,0.03);color:var(--muted);
  border-radius:10px;cursor:pointer;width:100%;transition:all 0.2s;
}
.reset-btn-lg:hover{border-color:rgba(167,139,250,0.4);color:var(--lavender);}
.fault-stat-box{
  background:rgba(14,8,24,0.6);border:1px solid rgba(167,139,250,0.1);
  border-radius:10px;padding:14px;
}
.fault-stat-label{font-size:0.6rem;font-weight:700;color:var(--muted);letter-spacing:2px;text-transform:uppercase;margin-bottom:4px;}
.fault-stat-val{font-size:1.4rem;font-weight:800;color:#fff;}
.fault-stat-val.red{color:var(--red);text-shadow:0 0 10px rgba(248,113,113,0.4);}
.fault-stat-val.amber{color:var(--yellow);text-shadow:0 0 10px rgba(251,191,36,0.4);}
.fault-stat-val.blue{color:var(--cyan);text-shadow:0 0 10px rgba(34,211,238,0.4);}

/* View badges */
.view-badge-sg{
  font-size:0.6rem;font-weight:700;letter-spacing:1.5px;
  padding:2px 8px;border-radius:6px;
  border:1px solid rgba(167,139,250,0.2);color:rgba(167,139,250,0.6);
  background:rgba(255,255,255,0.03);
}
.view-badge-sg.alert{border-color:rgba(248,113,113,0.45);color:rgba(248,113,113,0.85);background:rgba(248,113,113,0.07);animation:badgePulse 1s infinite;}
.view-badge-sg.warn-badge{border-color:rgba(251,191,36,0.45);color:rgba(251,191,36,0.85);background:rgba(251,191,36,0.07);}
@keyframes badgePulse{0%,100%{opacity:1}50%{opacity:0.45}}

/* Fault matrix */
.fault-matrix-table{width:100%;border-collapse:separate;border-spacing:0 3px;font-size:0.78rem;}
.fault-matrix-table th{font-size:0.6rem;font-weight:700;letter-spacing:2px;text-transform:uppercase;color:var(--muted);padding:0 12px 8px;text-align:left;}
.fault-matrix-table td{padding:7px 12px;color:rgba(196,181,253,0.6);background:rgba(14,8,24,0.5);border-top:1px solid rgba(167,139,250,0.06);border-bottom:1px solid rgba(167,139,250,0.06);}
.fault-matrix-table td:first-child{color:var(--lavender);font-weight:700;border-left:1px solid rgba(167,139,250,0.12);border-radius:6px 0 0 6px;}
.fault-matrix-table td:last-child{border-right:1px solid rgba(167,139,250,0.06);border-radius:0 6px 6px 0;}
.fm-tag{display:inline-block;padding:2px 7px;border-radius:5px;background:rgba(167,139,250,0.08);border:1px solid rgba(167,139,250,0.2);color:rgba(196,181,253,0.75);font-size:0.68rem;margin:2px;}
.fm-tag.red{background:rgba(248,113,113,0.1);border-color:rgba(248,113,113,0.3);color:rgba(248,113,113,0.9);}
.fm-tag.amber{background:rgba(251,191,36,0.08);border-color:rgba(251,191,36,0.28);color:rgba(251,191,36,0.9);}

/* Sim mode label */
.sim-label{font-size:0.7rem;font-weight:700;color:var(--lavender);letter-spacing:1px;margin-left:8px;}

/* Config sliders */
.config-slider-sg{
  width:100%;-webkit-appearance:none;height:2px;background:rgba(167,139,250,0.12);
  border-radius:1px;outline:none;cursor:pointer;
}
.config-slider-sg::-webkit-slider-thumb{
  -webkit-appearance:none;width:12px;height:12px;border-radius:50%;
  background:var(--violet-light);box-shadow:0 0 8px rgba(167,139,250,0.5);cursor:pointer;
}

/* Twin alert list */
.twin-alert-list{max-height:120px;overflow-y:auto;}
.twin-alert-list::-webkit-scrollbar{width:3px;}
.twin-alert-list::-webkit-scrollbar-thumb{background:rgba(167,139,250,0.2);border-radius:3px;}

/* ═══════════════════════════════════════════
   FAULT INJECTION — REDESIGNED STYLES
═══════════════════════════════════════════ */
.inj-param-row{
  padding:16px;margin-bottom:14px;
  background:rgba(255,255,255,0.025);
  border:1px solid rgba(167,139,250,0.1);
  border-radius:12px;transition:border-color 0.3s;
}
.inj-param-row:hover{border-color:rgba(167,139,250,0.22);}
.inj-param-row:last-of-type{margin-bottom:0;}
.inj-param-header{display:flex;align-items:center;justify-content:space-between;margin-bottom:12px;}
.inj-param-icon{
  width:34px;height:34px;border-radius:9px;
  display:flex;align-items:center;justify-content:center;
  font-size:1rem;border:1px solid;flex-shrink:0;
}
.inj-param-name{font-size:0.78rem;font-weight:700;color:#fff;margin-bottom:2px;}
.inj-param-ref{font-size:0.62rem;font-weight:600;color:var(--muted);letter-spacing:0.5px;}
.inj-pct-label{
  font-size:1rem;font-weight:800;color:var(--lavender);
  min-width:52px;text-align:right;font-family:'Orbitron',sans-serif;
}
.inj-status-badge{
  font-size:0.62rem;font-weight:700;letter-spacing:1px;
  padding:3px 10px;border-radius:6px;border:1px solid;
  background:rgba(255,255,255,0.04);color:var(--muted);
  border-color:rgba(167,139,250,0.15);white-space:nowrap;
  transition:all 0.3s;
}
.inj-slider{
  width:100%;-webkit-appearance:none;height:4px;
  background:linear-gradient(90deg,rgba(167,139,250,0.2) 0%,rgba(167,139,250,0.2) 100%);
  border-radius:2px;outline:none;cursor:pointer;margin-bottom:6px;
}
.inj-slider::-webkit-slider-thumb{
  -webkit-appearance:none;width:16px;height:16px;border-radius:50%;
  background:var(--violet-light);
  box-shadow:0 0 0 3px rgba(167,139,250,0.2),0 0 12px rgba(167,139,250,0.5);
  cursor:pointer;transition:box-shadow 0.2s;
}
.inj-slider::-webkit-slider-thumb:hover{box-shadow:0 0 0 4px rgba(167,139,250,0.3),0 0 18px rgba(167,139,250,0.7);}
.inj-tick-row{
  display:flex;justify-content:space-between;
  font-size:0.57rem;font-weight:700;color:rgba(167,139,250,0.28);
  letter-spacing:0.5px;margin-bottom:8px;padding:0 2px;
}
.inj-preview-text{
  font-size:0.7rem;font-weight:600;color:var(--muted);
  line-height:1.6;transition:color 0.3s;
}

/* Preview panel rows */
.inj-prev-row{
  display:flex;align-items:center;gap:12px;
  padding:10px 12px;border-radius:10px;
  background:rgba(255,255,255,0.025);
  border:1px solid rgba(167,139,250,0.08);
  transition:border-color 0.3s;
}
.inj-prev-icon{
  width:30px;height:30px;border-radius:8px;
  display:flex;align-items:center;justify-content:center;
  font-size:0.9rem;flex-shrink:0;
}
.inj-prev-label{font-size:0.68rem;font-weight:700;color:var(--lavender);margin-bottom:2px;}
.inj-prev-range{font-size:0.65rem;font-weight:600;color:var(--muted);white-space:nowrap;overflow:hidden;text-overflow:ellipsis;}
.inj-prev-badge{
  font-size:0.6rem;font-weight:700;letter-spacing:0.8px;
  padding:3px 9px;border-radius:6px;border:1px solid;
  background:rgba(255,255,255,0.04);color:var(--muted);
  border-color:rgba(167,139,250,0.15);white-space:nowrap;flex-shrink:0;
  transition:all 0.3s;
}

/* Threshold sliders card rows */
.thresh-row{
  padding:10px 0;border-bottom:1px solid rgba(167,139,250,0.06);
}
.thresh-label{
  display:flex;justify-content:space-between;align-items:center;
  font-size:0.65rem;font-weight:700;color:var(--muted);
  text-transform:uppercase;letter-spacing:1px;margin-bottom:7px;
}
.thresh-val{color:var(--lavender);font-size:0.72rem;}
.thresh-divider{
  font-size:0.58rem;font-weight:700;color:var(--muted);
  text-transform:uppercase;letter-spacing:2px;
  padding:10px 0 6px;border-bottom:1px solid rgba(167,139,250,0.06);
  opacity:0.6;
}

/* ═══════════════════════════════════════════
   CUSTOM CURSOR — Industrial Targeting Reticle
═══════════════════════════════════════════ */
*, *::before, *::after { cursor: none !important; }

#sg-cursor {
  position: fixed;
  pointer-events: none;
  z-index: 99999;
  top: 0; left: 0;
  transform: translate(-50%, -50%);
  transition: opacity 0.2s;
  mix-blend-mode: normal;
}

#sg-cursor-dot {
  position: fixed;
  pointer-events: none;
  z-index: 100000;
  top: 0; left: 0;
  width: 5px; height: 5px;
  border-radius: 50%;
  background: var(--violet-light);
  box-shadow: 0 0 8px var(--violet-light), 0 0 16px rgba(167,139,250,0.6);
  transform: translate(-50%, -50%);
  transition: width 0.15s, height 0.15s, background 0.15s;
}

/* Pointer targets get a slightly expanded reticle */
a, button, .nav-item, .twin-btn, .m3d-btn, .voice-btn,
input[type=range], select, [onclick] {
  cursor: none !important;
}

#sg-cursor-dot.cursor-click {
  width: 9px; height: 9px;
  background: var(--pink);
  box-shadow: 0 0 12px var(--pink), 0 0 24px rgba(232,121,249,0.7);
}

/* Click glow ripple */
.sg-click-glow {
  position: fixed;
  pointer-events: none;
  z-index: 99998;
  width: 6px; height: 6px;
  border-radius: 50%;
  transform: translate(-50%, -50%);
  background: radial-gradient(circle, rgba(232,121,249,0.9) 0%, rgba(167,139,250,0.5) 40%, transparent 70%);
  animation: sgClickGlow 0.55s ease-out forwards;
}
@keyframes sgClickGlow {
  0%   { width:6px;  height:6px;  opacity:1; box-shadow:0 0 8px 2px rgba(232,121,249,0.7),  0 0 20px 6px rgba(167,139,250,0.4); }
  60%  { width:52px; height:52px; opacity:0.6; box-shadow:0 0 18px 8px rgba(232,121,249,0.3), 0 0 40px 16px rgba(167,139,250,0.15); }
  100% { width:70px; height:70px; opacity:0; box-shadow:none; }
}

/* ─── END CURSOR ─── */


/* ═══════════════════════════════════════════
   RUL ANALYSIS — HEALTH INDEX STYLES
═══════════════════════════════════════════ */
.rul-param-card{
  background:rgba(255,255,255,0.04);
  border:1px solid rgba(167,139,250,0.15);
  border-radius:var(--radius);padding:16px 18px;
  position:relative;overflow:hidden;
  transition:all 0.3s;
}
.rul-param-card:hover{border-color:rgba(167,139,250,0.28);box-shadow:0 8px 24px rgba(124,58,237,0.1);}
.rul-param-card::before{
  content:'';position:absolute;top:0;left:0;right:0;height:2px;
  border-radius:2px 2px 0 0;
}
.rul-param-card.t-card::before{background:linear-gradient(90deg,rgba(248,113,113,0.7),transparent);}
.rul-param-card.c-card::before{background:linear-gradient(90deg,rgba(251,191,36,0.7),transparent);}
.rul-param-card.p-card::before{background:linear-gradient(90deg,rgba(34,211,238,0.7),transparent);}
.rul-param-card.v-card::before{background:linear-gradient(90deg,rgba(167,139,250,0.7),transparent);}

.rul-gauge-wrap{position:relative;height:110px;margin-bottom:4px;}
.rul-gauge-center{
  position:absolute;bottom:4px;left:50%;transform:translateX(-50%);
  text-align:center;pointer-events:none;width:100%;
}
.rul-gauge-pct{font-size:1.3rem;font-weight:900;font-family:'Orbitron',sans-serif;line-height:1;}
.rul-gauge-lbl{font-size:0.53rem;font-weight:700;color:var(--muted);letter-spacing:1.5px;text-transform:uppercase;margin-top:2px;}

.rul-mhi-gauge{position:relative;width:200px;height:105px;margin:0 auto 4px;}
.rul-mhi-center{
  position:absolute;bottom:0;left:50%;transform:translateX(-50%);
  text-align:center;pointer-events:none;width:100%;
}
.rul-mhi-pct{font-size:2rem;font-weight:900;font-family:'Orbitron',sans-serif;line-height:1;}

.rul-display{
  display:flex;flex-direction:column;align-items:center;justify-content:center;
  text-align:center;padding:8px 0;gap:10px;
}
.rul-big-val{font-size:3rem;font-weight:900;font-family:'Orbitron',sans-serif;line-height:1;letter-spacing:2px;}
.rul-big-unit{font-size:0.68rem;font-weight:700;color:var(--muted);letter-spacing:2.5px;text-transform:uppercase;}
.rul-status-band{
  padding:7px 20px;border-radius:8px;font-size:0.7rem;font-weight:700;letter-spacing:1px;border:1px solid;
  transition:all 0.4s;
}
.rul-weight-chip{
  font-size:0.59rem;font-weight:700;padding:3px 10px;border-radius:6px;
  background:rgba(167,139,250,0.08);border:1px solid rgba(167,139,250,0.18);
  color:rgba(196,181,253,0.65);
}
.rul-section-label{
  font-size:0.6rem;font-weight:700;color:var(--muted);letter-spacing:2.5px;
  text-transform:uppercase;padding-left:2px;margin-bottom:10px;
  display:flex;align-items:center;gap:8px;
}
.rul-section-label::before{content:'';width:3px;height:12px;border-radius:2px;background:linear-gradient(to bottom,var(--violet-light),var(--pink));}

/* Perspective grid floor canvas */
#sg-grid-3d {
  position:fixed;bottom:0;left:0;width:100%;
  pointer-events:none;z-index:0;
  mix-blend-mode:screen;
}

/* 3D particle field canvas */
#sg-particles-3d {
  position:fixed;inset:0;
  pointer-events:none;z-index:0;
}

/* Cards use GPU layer only while interacting — not globally */
.kpi:hover,
.card:hover,
.gauge-card-wrap:hover,
.glass-chart-wrap:hover {
  will-change:transform;
}

/* Brand logo — subtle 3D shimmer pulse */
.brand-logo {
  transition:box-shadow 0.6s ease, transform 0.6s ease;
  animation:logo3dPulse 6s ease-in-out infinite;
}
@keyframes logo3dPulse{
  0%,100%{
    box-shadow:0 0 30px rgba(124,58,237,0.5),
               inset 0 1px 0 rgba(255,255,255,0.2),
               -3px 4px 10px rgba(0,0,0,0.5),
               0 0 0 1px rgba(167,139,250,0.15);
    transform:perspective(120px) rotateY(-4deg) rotateX(2deg);
  }
  50%{
    box-shadow:0 0 40px rgba(192,38,211,0.55),
               inset 0 1px 0 rgba(255,255,255,0.25),
               3px 4px 10px rgba(0,0,0,0.5),
               0 0 0 1px rgba(232,121,249,0.2);
    transform:perspective(120px) rotateY(4deg) rotateX(-2deg);
  }
}

/* Topbar — subtle 3D ledge shadow */
.topbar {
  box-shadow:0 2px 0 rgba(167,139,250,0.06),
             0 4px 20px rgba(0,0,0,0.35),
             0 1px 0 rgba(255,255,255,0.03) inset;
}

/* Sidebar — extruded depth edge */
.sidebar {
  box-shadow:4px 0 32px rgba(0,0,0,0.5),
             2px 0 0 rgba(167,139,250,0.08),
             inset -1px 0 0 rgba(255,255,255,0.02);
}

/* Active nav item — 3D raised look */
.nav-item.active {
  box-shadow:0 4px 20px rgba(124,58,237,0.2),
             inset 0 1px 0 rgba(255,255,255,0.1),
             inset 0 -1px 0 rgba(0,0,0,0.2),
             0 2px 6px rgba(124,58,237,0.15);
}

/* Status pill 3D badge */
.status-pill {
  box-shadow:0 2px 8px rgba(0,0,0,0.3),
             inset 0 1px 0 rgba(255,255,255,0.07);
  transform:perspective(200px) rotateX(2deg);
}

/* Section heading — 3D extrude text */
.sec-head h1 {
  text-shadow:0 1px 0 rgba(167,139,250,0.15),
              0 2px 4px rgba(0,0,0,0.4),
              0 0 40px rgba(124,58,237,0.12);
}
</style>
</head>
<body>
<!-- Custom Cursor -->
<div id="sg-cursor">
  <svg width="22" height="22" viewBox="0 0 22 22" fill="none" xmlns="http://www.w3.org/2000/svg">
    <!-- outer ring -->
    <circle cx="11" cy="11" r="9" stroke="rgba(167,139,250,0.5)" stroke-width="0.8"/>
    <!-- crosshair lines -->
    <line x1="11" y1="1"  x2="11" y2="5"  stroke="rgba(167,139,250,0.75)" stroke-width="0.9"/>
    <line x1="11" y1="17" x2="11" y2="21" stroke="rgba(167,139,250,0.75)" stroke-width="0.9"/>
    <line x1="1"  y1="11" x2="5"  y2="11" stroke="rgba(167,139,250,0.75)" stroke-width="0.9"/>
    <line x1="17" y1="11" x2="21" y2="11" stroke="rgba(167,139,250,0.75)" stroke-width="0.9"/>
  </svg>
</div>
<div id="sg-cursor-dot"></div>
<div class="orb orb1"></div>
<div class="orb orb2"></div>
<div class="orb orb3"></div>

<!-- ═══════════════ SIDEBAR ═══════════════ -->
<nav class="sidebar">
  <div class="sidebar-glow"></div>
  <div class="brand">
    <div class="brand-logo">🏭</div>
    <div class="brand-name">TWIN-SENTINEL</div>
    <div class="brand-sub">AI · Predictive Maintenance</div>
    <div class="brand-divider"></div>
  </div>

  <div class="nav">
    <div class="nav-group-label">Dashboard</div>
    <div class="nav-item active" onclick="goPage('overview',this)">
      <span class="nav-icon">📊</span> Parameter Overview
    </div>
    <div class="nav-item" onclick="goPage('sensors',this)">
      <span class="nav-icon">📡</span> Live Sensors
    </div>


    <div class="nav-group-label">Monitoring</div>
    <div class="nav-item" onclick="goPage('alerts',this)">
      <span class="nav-icon">🔔</span> Alert Center
      <span class="nav-badge" id="alertBadge">0</span>
    </div>
    <div class="nav-item" onclick="goPage('history',this)">
      <span class="nav-icon">📈</span> History
    </div>

    <div class="nav-group-label">Motor Digital Twin</div>
    <div class="nav-item" onclick="goPage('anatomy',this)">
      <span class="nav-icon">🔩</span> Motor Anatomy
    </div>
    <div class="nav-item" onclick="goPage('inject',this)">
      <span class="nav-icon">🧪</span> Fault Injection
    </div>

    <div class="nav-group-label">Prognostics</div>
    <div class="nav-item" onclick="goPage('rul',this)">
      <span class="nav-icon">🔋</span> RUL Analysis
    </div>
    <div class="nav-item" onclick="goPage('monetary',this)">
      <span class="nav-icon">💰</span> Monetary Analysis
    </div>

    <div class="nav-group-label">Help</div>
    <div class="nav-item" onclick="goPage('about',this)" style="color:var(--lavender);border-color:rgba(167,139,250,0.2);background:rgba(167,139,250,0.06);">
      <span class="nav-icon">📖</span> About Project
    </div>
    <div class="nav-item" onclick="goPage('system',this)">
      <span class="nav-icon">🛠️</span> System Info
    </div>
  </div>

  <div class="sidebar-footer">
    <div class="live-pill"><div class="live-dot"></div>TWIN_SENTINEL · LIVE</div>
    <div class="footer-info">Last update: <span id="lastSync">--</span></div>
  </div>
</nav>

<!-- ═══════════════ MAIN ═══════════════ -->
<div class="main">
  <div class="topbar">
    <div class="topbar-left">
      <h1 id="pageTitle">Parameter Overview</h1>
      <p id="pageSub">Live furnace telemetry · Speedometer HUDs · Full system health at a glance</p>
    </div>
    <div class="topbar-right">
      <div id="clock">--:--:--</div>
      <div id="mainStatus" class="status-pill s-normal">✅ ALL NORMAL</div>
    </div>
  </div>

  <div class="content">

<!-- ══════════════════════════════════════════════
     PAGE 1 — OVERVIEW
══════════════════════════════════════════════ -->
<div class="page active" id="page-overview">
  <div id="inj-active-banner" style="display:none;margin-bottom:16px;padding:10px 18px;background:rgba(248,113,113,0.08);border:1px solid rgba(248,113,113,0.3);border-radius:12px;font-size:0.75rem;font-weight:700;color:var(--red);letter-spacing:1px;align-items:center;gap:10px;">
    <span style="animation:livePulse 1.2s infinite;display:inline-block;width:8px;height:8px;border-radius:50%;background:var(--red);box-shadow:0 0 8px var(--red);flex-shrink:0;"></span>
    <span>FAULT INJECTION ACTIVE — All charts driven by injection engine · <span id="inj-banner-fault" style="color:var(--lavender);">—</span></span>
    <button onclick="resetSim()" style="margin-left:auto;font-family:var(--font);font-size:0.68rem;font-weight:700;padding:4px 12px;border:1px solid rgba(248,113,113,0.4);background:rgba(248,113,113,0.1);color:var(--red);border-radius:6px;cursor:pointer;">↺ Reset</button>
  </div>
  <div class="sec-head">
    <h1><span class="emoji">📊</span> Parameter Overview</h1>
    <p>Live furnace telemetry · Speedometer HUDs + full system health at a glance · Updates every 2 seconds</p>
  </div>

  <!-- ── Speedometer-style Arc Gauge HUDs (4 sensor parameters + fault probability) ── -->
  <div class="gauge-grid" style="margin-bottom:18px;grid-template-columns:repeat(3,1fr);">
    <div class="gauge-card-wrap" id="ov-card-temp">
      <canvas class="gauge-canvas-el" id="ov-gauge-temp" height="170"></canvas>
    </div>
    <div class="gauge-card-wrap" id="ov-card-cur">
      <canvas class="gauge-canvas-el" id="ov-gauge-cur" height="170"></canvas>
    </div>
    <div class="gauge-card-wrap" id="ov-card-pres">
      <canvas class="gauge-canvas-el" id="ov-gauge-pres" height="170"></canvas>
    </div>
    <div class="gauge-card-wrap" id="ov-card-vib">
      <canvas class="gauge-canvas-el" id="ov-gauge-vib" height="170"></canvas>
    </div>
    <div class="gauge-card-wrap" id="ov-card-fault">
      <canvas class="gauge-canvas-el" id="ov-gauge-fault" height="170"></canvas>
    </div>
  </div>

  <div class="mb">
    <div class="glass-chart-wrap gcw-red">
      <div class="card-title"><span class="t-icon">📈</span> Temperature &amp; Vibration History</div>
      <canvas id="ov-line" height="160"></canvas>
    </div>
  </div>

  <div class="g3">
    <div class="glass-chart-wrap gcw-green">
      <div class="card-title"><span class="t-icon">📊</span> Hourly Temp Average</div>
      <canvas id="ov-bar" height="170"></canvas>
    </div>
    <div class="glass-chart-wrap gcw-purple">
      <div class="card-title"><span class="t-icon">🔵</span> Sensor Radar View</div>
      <canvas id="ov-radar" height="170"></canvas>
    </div>
    <div class="glass-chart-wrap gcw-purple">
      <div class="card-title"><span class="t-icon">📉</span> Fault Probability Trend</div>
      <canvas id="ov-area" height="170"></canvas>
    </div>
  </div>
</div>

<!-- ══════════════════════════════════════════════
     PAGE 2 — LIVE SENSORS
══════════════════════════════════════════════ -->
<div class="page" id="page-sensors">
  <div class="sec-head">
    <h1><span class="emoji">📡</span> Live Sensor Data</h1>
    <p>All 6 sensors streaming from ESP32 via MQTT · Updates every 2 seconds</p>
  </div>

  <div class="g3 mb">
    <div class="kpi">
      <div class="kpi-glow" style="background:#ef4444;"></div>
      <div class="kpi-label">🌡 K Type Thermocouple</div>
      <div class="kpi-value" id="s-temp">852</div>
      <div class="kpi-unit">°C</div>
      <div class="kpi-bar"><div class="kpi-bar-fill" id="sb-temp" style="background:linear-gradient(90deg,#ef4444,#f97316);width:77%"></div></div>
    </div>
    <div class="kpi">
      <div class="kpi-glow" style="background:#22d3ee;"></div>
      <div class="kpi-label">🌡 DHT22</div>
      <div class="kpi-value" id="s-amb">37</div>
      <div class="kpi-unit">°C</div>
      <div class="kpi-bar"><div class="kpi-bar-fill" id="sb-amb" style="background:linear-gradient(90deg,#22d3ee,#a78bfa);width:62%"></div></div>
    </div>
    <div class="kpi">
      <div class="kpi-glow" style="background:#a78bfa;"></div>
      <div class="kpi-label">📳 Vibration Sensor</div>
      <div class="kpi-value" id="s-vib">9.81</div>
      <div class="kpi-unit">m/s²</div>
      <div class="kpi-bar"><div class="kpi-bar-fill" id="sb-vib" style="background:linear-gradient(90deg,#7c3aed,#c026d3);width:49%"></div></div>
    </div>
    <div class="kpi">
      <div class="kpi-glow" style="background:#fbbf24;"></div>
      <div class="kpi-label">⚡ ACS712 Sensor</div>
      <div class="kpi-value" id="s-cur">21.4</div>
      <div class="kpi-unit">Amperes</div>
      <div class="kpi-bar"><div class="kpi-bar-fill" id="sb-cur" style="background:linear-gradient(90deg,#fbbf24,#f97316);width:61%"></div></div>
    </div>
    <div class="kpi">
      <div class="kpi-glow" style="background:#3b82f6;"></div>
      <div class="kpi-label">🔵 BMP 280 Sensor</div>
      <div class="kpi-value" id="s-pres">1013</div>
      <div class="kpi-unit">hPa</div>
      <div class="kpi-bar"><div class="kpi-bar-fill" id="sb-pres" style="background:linear-gradient(90deg,#3b82f6,#a78bfa);width:50%"></div></div>
    </div>
  </div>

  <div class="g2 mb">
    <div class="glass-chart-wrap gcw-red">
      <div class="card-title"><span class="t-icon">🌡</span> Dual Temperature — Multi-line</div>
      <canvas id="s-tempLine" height="200"></canvas>
    </div>
    <div class="glass-chart-wrap gcw-blue">
      <div class="card-title"><span class="t-icon">📳</span> Vibration XY — Scatter Plot</div>
      <canvas id="s-scatter" height="200"></canvas>
    </div>
  </div>
  <div class="g2">
    <div class="glass-chart-wrap gcw-blue">
      <div class="card-title"><span class="t-icon">⚡</span> Current Draw — Stepped Line</div>
      <canvas id="s-curStep" height="170"></canvas>
    </div>
    <div class="glass-chart-wrap gcw-green">
      <div class="card-title"><span class="t-icon">🔵</span> Pressure Trend</div>
      <canvas id="s-mixed" height="170"></canvas>
    </div>
  </div>
</div>


<!-- ══════════════════════════════════════════════
     PAGE 4 — ALERTS
══════════════════════════════════════════════ -->
<div class="page" id="page-alerts">
  <div class="sec-head">
    <h1><span class="emoji">🔔</span> Alert Center</h1>
    <p>Live fault diagnosis · Cross-parameter correlation · Actionable field guidance</p>
  </div>

  <!-- Smart KPI row -->
  <div class="g4 mb">
    <div class="kpi" id="kpi-hyp">
      <div class="kpi-glow" style="background:#f87171;"></div>
      <div class="kpi-label">Fault Hypothesis</div>
      <div class="kpi-value" id="a-hyp-val" style="color:var(--green);font-size:0.78rem;font-family:Orbitron,sans-serif;letter-spacing:0.03em;">NONE</div>
      <div class="kpi-unit" id="a-hyp-conf">awaiting fault signal</div>
    </div>
    <div class="kpi">
      <div class="kpi-glow" style="background:#fbbf24;"></div>
      <div class="kpi-label">Cascade Stage</div>
      <div class="kpi-value" id="a-cascade-val" style="color:var(--green);font-size:0.85rem;">NOMINAL</div>
      <div class="kpi-unit" id="a-cascade-sub">all params in range</div>
    </div>
    <div class="kpi">
      <div class="kpi-glow" style="background:#e879f9;"></div>
      <div class="kpi-label">Worst Deviation</div>
      <div class="kpi-value" id="a-peak-dev" style="color:var(--lavender);">+0%</div>
      <div class="kpi-unit" id="a-peak-param">from operational baseline</div>
    </div>
  </div>

  <!-- Fault Signature + Diagnosis -->
  <div class="g2 mb">
    <div class="card">
      <div class="card-title"><span class="t-icon">🕸</span> Fault Signature Radar — Deviation from Baseline</div>
      <canvas id="a-sig-radar" style="width:100%;height:218px;display:block;"></canvas>
      <div style="display:flex;gap:16px;justify-content:center;margin-top:10px;flex-wrap:wrap;">
        <span style="font-size:0.61rem;color:rgba(167,139,250,0.55);display:flex;align-items:center;gap:5px;">
          <svg width="18" height="8"><line x1="0" y1="4" x2="18" y2="4" stroke="rgba(167,139,250,0.4)" stroke-width="1.5" stroke-dasharray="3,3"/></svg>BASELINE</span>
        <span style="font-size:0.61rem;color:rgba(251,191,36,0.8);display:flex;align-items:center;gap:5px;">
          <svg width="18" height="8"><line x1="0" y1="4" x2="18" y2="4" stroke="rgba(251,191,36,0.55)" stroke-width="1.5" stroke-dasharray="3,3"/></svg>50% WARN ZONE</span>
        <span style="font-size:0.61rem;color:rgba(248,113,113,0.9);display:flex;align-items:center;gap:5px;">
          <svg width="18" height="8"><line x1="0" y1="4" x2="18" y2="4" stroke="rgba(248,113,113,0.7)" stroke-width="1.5"/></svg>CURRENT STATE</span>
      </div>
    </div>

    <div class="card">
      <div class="card-title"><span class="t-icon">🧠</span> AI Differential Diagnosis</div>
      <div style="display:flex;flex-direction:column;gap:9px;padding-top:2px;">
        <div style="background:rgba(248,113,113,0.05);border:1px solid rgba(248,113,113,0.2);border-radius:10px;padding:11px 13px;">
          <div style="font-size:0.58rem;font-weight:700;color:rgba(248,113,113,0.55);letter-spacing:0.1em;margin-bottom:5px;">▶ FAULT HYPOTHESIS</div>
          <div id="diag-fault-name" style="font-size:0.95rem;font-weight:800;color:var(--muted);font-family:Orbitron,sans-serif;">— NO FAULT —</div>
          <div id="diag-fault-desc" style="font-size:0.67rem;color:var(--muted);margin-top:4px;line-height:1.55;">Motor operating within normal parameters.</div>
        </div>
        <div style="background:rgba(255,255,255,0.03);border:1px solid rgba(167,139,250,0.15);border-radius:10px;padding:11px 13px;">
          <div style="font-size:0.58rem;font-weight:700;color:var(--muted);letter-spacing:0.1em;margin-bottom:6px;">STRESSED COMPONENTS</div>
          <div id="diag-components" style="display:flex;flex-wrap:wrap;gap:5px;">
            <span style="font-size:0.64rem;color:var(--muted);font-style:italic;">None identified</span>
          </div>
        </div>
        <div style="background:rgba(255,255,255,0.03);border:1px solid rgba(167,139,250,0.15);border-radius:10px;padding:11px 13px;">
          <div style="font-size:0.58rem;font-weight:700;color:var(--muted);letter-spacing:0.1em;margin-bottom:5px;">DIFFERENTIAL REASONING</div>
          <div id="diag-pattern" style="font-size:0.67rem;color:var(--lavender);line-height:1.7;">Awaiting fault signal to begin differential analysis.</div>
        </div>
        <div style="background:rgba(52,211,153,0.04);border:1px solid rgba(52,211,153,0.25);border-radius:10px;padding:11px 13px;">
          <div style="font-size:0.58rem;font-weight:700;color:rgba(52,211,153,0.65);letter-spacing:0.1em;margin-bottom:5px;">▶ RECOMMENDED ACTION</div>
          <div id="diag-action" style="font-size:0.71rem;color:rgba(52,211,153,0.9);line-height:1.6;font-weight:600;">System normal — continue standard monitoring.</div>
        </div>
      </div>
    </div>
  </div>

  <!-- Fault Evolution Chart -->
  <div class="card mb">
    <div style="display:flex;align-items:center;justify-content:space-between;flex-wrap:wrap;gap:8px;margin-bottom:10px;">
      <div class="card-title" style="margin:0;"><span class="t-icon">📈</span> Fault Evolution — % Deviation from Operational Baseline (Rolling 60 ticks)</div>
      <div style="display:flex;gap:10px;flex-wrap:wrap;">
        <span style="font-size:0.6rem;color:#f87171;font-weight:700;display:flex;align-items:center;gap:3px;"><span style="width:10px;height:2px;background:#f87171;display:inline-block;border-radius:1px;"></span>TEMP</span>
        <span style="font-size:0.6rem;color:#a78bfa;font-weight:700;display:flex;align-items:center;gap:3px;"><span style="width:10px;height:2px;background:#a78bfa;display:inline-block;border-radius:1px;"></span>VIB</span>
        <span style="font-size:0.6rem;color:#34d399;font-weight:700;display:flex;align-items:center;gap:3px;"><span style="width:10px;height:2px;background:#34d399;display:inline-block;border-radius:1px;"></span>CURR</span>
        <span style="font-size:0.6rem;color:#fbbf24;font-weight:700;display:flex;align-items:center;gap:3px;"><span style="width:10px;height:2px;background:#fbbf24;display:inline-block;border-radius:1px;"></span>PRES</span>
      </div>
    </div>
    <canvas id="a-evo" height="155"></canvas>
  </div>

  <!-- Smart Diagnostic Log -->
  <div class="card">
    <div style="display:flex;align-items:center;justify-content:space-between;margin-bottom:10px;flex-wrap:wrap;gap:6px;">
      <div class="card-title" style="margin:0;"><span class="t-icon">📋</span> Smart Diagnostic Log</div>
      <span style="font-size:0.61rem;color:var(--muted);font-style:italic;">Cross-correlated fault analysis — not a raw sensor echo</span>
    </div>
    <div id="alertFeed" style="max-height:260px;overflow-y:auto;">
      <div class="alert-row ok"><span class="at">00:00</span><span class="alert-tag-ok">SYS</span><span>System initialized — All 6 sensors online</span></div>
      <div class="alert-row ok"><span class="at">00:10</span><span class="alert-tag-ok">CAL</span><span>Baseline calibration complete — Normal operating ranges set</span></div>
    </div>
  </div>
</div>

<!-- ══════════════════════════════════════════════
     PAGE 5 — HISTORY
══════════════════════════════════════════════ -->
<div class="page" id="page-history">
  <div class="sec-head">
    <h1><span class="emoji">📈</span> Historical Trends</h1>
    <p>24-hour trend analysis · Pattern recognition · Long-term health tracking</p>
  </div>

  <div class="card mb">
    <div class="card-title"><span class="t-icon">🌡</span> 24-Hour Temperature Profile — Min/Avg/Max</div>
    <canvas id="h-area" height="170"></canvas>
  </div>

  <div class="g2 mb">
    <div class="glass-chart-wrap gcw-green">
      <div class="card-title"><span class="t-icon">📊</span> Vibration by Hour — Grouped Bar</div>
      <canvas id="h-vibBar" height="195"></canvas>
    </div>
    <div class="glass-chart-wrap gcw-green">
      <div class="card-title"><span class="t-icon">🫧</span> Current vs Temperature — Bubble Chart</div>
      <canvas id="h-bubble" height="195"></canvas>
    </div>
  </div>

  <div class="card">
    <div class="card-title"><span class="t-icon">📋</span> Hourly Summary Log</div>
    <div style="overflow-x:auto;">
      <table class="gtable" id="histTable">
        <thead><tr><th>Time</th><th>Temp °C</th><th>Vibration m/s²</th><th>Current A</th><th>Pressure hPa</th><th>Anomalies</th><th>Status</th></tr></thead>
        <tbody id="histBody"></tbody>
      </table>
    </div>
  </div>
</div>

<!-- ══════════════════════════════════════════════
     PAGE — ABOUT PROJECT
══════════════════════════════════════════════ -->
<div class="page about-page" id="page-about">
<div style="background:linear-gradient(135deg,rgba(124,58,237,0.22),rgba(147,51,234,0.14));border:1px solid rgba(167,139,250,0.24);border-radius:18px;padding:44px 44px 38px;margin-bottom:22px;position:relative;overflow:hidden;">
  <div style="position:absolute;inset:0;background:radial-gradient(ellipse at 80% 50%,rgba(232,121,249,0.08),transparent 60%);pointer-events:none;"></div>
  <div style="font-size:.6rem;font-weight:700;color:var(--lavender);text-transform:uppercase;letter-spacing:3px;margin-bottom:12px;display:flex;align-items:center;gap:8px;"><span style="width:18px;height:2px;background:var(--violet);border-radius:2px;display:inline-block;"></span>IoT + AI · Inovathon 2025</div>
  <h1 style="font-size:clamp(1.5rem,2.8vw,2.4rem);font-weight:900;color:#fff;margin-bottom:10px;line-height:1.15;">SteelGuard AI — Predict Steel Plant Failures<br><span style="background:linear-gradient(135deg,var(--lavender),var(--pink));-webkit-background-clip:text;-webkit-text-fill-color:transparent;background-clip:text;">Before They Happen</span></h1>
  <p style="font-size:.86rem;font-weight:500;color:rgba(221,214,254,0.7);line-height:1.85;max-width:680px;">An end-to-end IoT predictive maintenance system using 6 physical sensors, 3 machine learning models, and real-time data streaming to detect equipment failures 24–72 hours in advance — saving lakhs in unplanned downtime.</p>
  <div style="display:flex;gap:26px;flex-wrap:wrap;margin-top:22px;">
    <div style="text-align:center;"><div style="font-size:1.7rem;font-weight:800;color:var(--lavender);">₹6,700</div><div style="font-size:.58rem;font-weight:600;color:var(--muted);text-transform:uppercase;letter-spacing:2px;margin-top:2px;">Hardware Cost</div></div>
    <div style="text-align:center;"><div style="font-size:1.7rem;font-weight:800;color:var(--green);">97.3%</div><div style="font-size:.58rem;font-weight:600;color:var(--muted);text-transform:uppercase;letter-spacing:2px;margin-top:2px;">Detection Accuracy</div></div>
    <div style="text-align:center;"><div style="font-size:1.7rem;font-weight:800;color:var(--cyan);">3</div><div style="font-size:.58rem;font-weight:600;color:var(--muted);text-transform:uppercase;letter-spacing:2px;margin-top:2px;">AI Models</div></div>
    <div style="text-align:center;"><div style="font-size:1.7rem;font-weight:800;color:var(--pink);">6</div><div style="font-size:.58rem;font-weight:600;color:var(--muted);text-transform:uppercase;letter-spacing:2px;margin-top:2px;">Sensors</div></div>
  </div>
</div>

<!-- Voice Player -->
<div class="voice-player">
  <div class="voice-header">
    <div class="voice-icon">🎙️</div>
    <div><div class="voice-title">SteelGuard AI — Full Explanation</div><div class="voice-sub">Powered by Web Speech API · 6 sections · ~4 minutes</div></div>
  </div>
  <div class="voice-controls">
    <button class="voice-btn voice-btn-play" id="voicePlayBtn" onclick="toggleVoice()">▶</button>
    <button class="voice-btn voice-btn-small" onclick="restartVoice()">↺</button>
    <button class="voice-btn voice-btn-small" id="voiceSpeedBtn" onclick="cycleSpeed()">1×</button>
    <div class="voice-progress">
      <div class="progress-track" onclick="seekVoice(event)"><div class="progress-fill" id="voiceProgress"></div></div>
      <div class="progress-labels"><span id="voiceTime">0:00</span><span id="voiceDuration">--:--</span></div>
    </div>
  </div>
  <div class="voice-sections" id="voiceSections"></div>
  <div class="voice-text-box" id="voiceTextDisplay" style="margin-top:12px;">Click ▶ to start the voice narration…</div>
</div>

<div style="background:rgba(124,58,237,0.1);border:1px solid rgba(167,139,250,0.2);border-radius:10px;padding:14px 16px;font-size:.78rem;line-height:1.75;color:var(--lavender);font-weight:500;margin-bottom:8px;">🏆 <strong style="color:#fff;">For Judges:</strong> This system costs only ~₹6,700 in hardware but can save a steel plant lakhs per month by preventing unexpected downtime. The 3-model ensemble achieves ~97.3% detection accuracy. MTBF improved from 200 hrs to 342 hrs. Estimated monthly cost saving: ₹4.2 lakhs.</div>
</div>

<!-- ══════════════════════════════════════════════
     PAGE 9 — SYSTEM INFO
══════════════════════════════════════════════ -->
<div class="page" id="page-system">
  <div class="sec-head">
    <h1><span class="emoji">🛠️</span> System Information</h1>
    <p>Hardware specs · Software versions · Network configuration</p>
  </div>

  <div class="g4 mb">
    <div class="kpi"><div class="kpi-glow" style="background:#34d399;"></div><div class="kpi-label">⏱ Uptime</div><div class="kpi-value" id="sys-up">00:00</div><div class="kpi-unit">mm:ss</div></div>
    <div class="kpi"><div class="kpi-glow" style="background:#a78bfa;"></div><div class="kpi-label">📊 Readings</div><div class="kpi-value" id="sys-rd">0</div><div class="kpi-unit">total processed</div></div>
    <div class="kpi"><div class="kpi-glow" style="background:#e879f9;"></div><div class="kpi-label">📡 Sensors</div><div class="kpi-value" style="color:var(--green);">6</div><div class="kpi-unit">channels active</div></div>
    <div class="kpi"><div class="kpi-glow" style="background:#22d3ee;"></div><div class="kpi-label">📡 MQTT</div><div class="kpi-value" style="color:var(--green);font-size:1.5rem;">LIVE</div><div class="kpi-unit">broker connected</div></div>
  </div>

  <div class="g2 mb">
    <div class="card">
      <div class="card-title"><span class="t-icon">🖥</span> Hardware Components</div>
      <table class="gtable">
        <tr><td style="color:var(--muted);">Microcontroller</td><td style="font-weight:700;">ESP32 Dev Module</td></tr>
        <tr><td style="color:var(--muted);">Edge Gateway</td><td style="font-weight:700;">Raspberry Pi 4B (4GB)</td></tr>
        <tr><td style="color:var(--muted);">Thermocouple</td><td style="font-weight:700;">K-Type + MAX6675 Module</td></tr>
        <tr><td style="color:var(--muted);">Accelerometer</td><td style="font-weight:700;">ADXL345 (3-axis)</td></tr>
        <tr><td style="color:var(--muted);">Current Sensor</td><td style="font-weight:700;">ACS712 30A</td></tr>
        <tr><td style="color:var(--muted);">Pressure Sensor</td><td style="font-weight:700;">BMP280</td></tr>
        <tr><td style="color:var(--muted);">Gas Sensor</td><td style="font-weight:700;">MQ-2</td></tr>
        <tr><td style="color:var(--muted);">Total Cost</td><td><span class="badge b-green">~₹6,700</span></td></tr>
      </table>
    </div>
    <div class="card">
      <div class="card-title"><span class="t-icon">💾</span> Software Stack</div>
      <table class="gtable">
        <tr><td style="color:var(--muted);">Firmware</td><td><span class="badge b-violet">Arduino C++ v2.0</span></td></tr>
        <tr><td style="color:var(--muted);">MQTT Broker</td><td><span class="badge b-green">Mosquitto 2.0</span></td></tr>
        <tr><td style="color:var(--muted);">Database</td><td><span class="badge b-violet">InfluxDB 2.0</span></td></tr>
      </table>
    </div>
  </div>

  <div class="card">
    <div class="card-title"><span class="t-icon">📡</span> Network Configuration</div>
    <div class="g3">
      <div><div style="font-size:0.62rem;color:var(--muted);font-weight:700;text-transform:uppercase;letter-spacing:1px;">ESP32 IP</div><div style="font-size:1.1rem;font-weight:700;margin-top:4px;color:#fff;">192.168.1.101</div></div>
      <div><div style="font-size:0.62rem;color:var(--muted);font-weight:700;text-transform:uppercase;letter-spacing:1px;">Raspberry Pi IP</div><div style="font-size:1.1rem;font-weight:700;margin-top:4px;color:#fff;">192.168.1.100</div></div>
      <div><div style="font-size:0.62rem;color:var(--muted);font-weight:700;text-transform:uppercase;letter-spacing:1px;">MQTT Topic</div><div style="font-size:1.1rem;font-weight:700;margin-top:4px;color:#fff;">steel/furnace/sensors</div></div>
      <div><div style="font-size:0.62rem;color:var(--muted);font-weight:700;text-transform:uppercase;letter-spacing:1px;">Data Rate</div><div style="font-size:1.1rem;font-weight:700;margin-top:4px;color:#fff;">0.5 Hz (every 2s)</div></div>
      <div><div style="font-size:0.62rem;color:var(--muted);font-weight:700;text-transform:uppercase;letter-spacing:1px;">Dashboard Port</div><div style="font-size:1.1rem;font-weight:700;margin-top:4px;color:#fff;">:5000</div></div>
      <div><div style="font-size:0.62rem;color:var(--muted);font-weight:700;text-transform:uppercase;letter-spacing:1px;">Protocol</div><div style="font-size:1.1rem;font-weight:700;margin-top:4px;color:#fff;">MQTT over WiFi</div></div>
    </div>
  </div>
</div>

<!-- ══════════════════════════════════════════════
     PAGE 10 — MOTOR TWIN LIVE  (NEW - JARVIS Backend)
══════════════════════════════════════════════ -->
<div class="page" id="page-twin">
  <div class="sec-head">
    <h1><span class="emoji">⚡</span> Motor Digital Twin</h1>
    <p>Real-time motor simulation · Anomaly detection · Arc gauge telemetry · Powered by JARVIS engine</p>
  </div>

  <!-- Mode Controls -->
  <div class="twin-controls">
    <button class="twin-btn active" id="tw-btn-normal" onclick="setMode('normal',event)">● Normal</button>
    <button class="twin-btn warn-btn" id="tw-btn-degrading" onclick="setMode('degrading',event)">▲ Degrading</button>
    <button class="twin-btn fault-btn" id="tw-btn-fault" onclick="setMode('fault',event)">⚠ Fault</button>
    <button class="twin-btn" id="tw-btn-recovering" onclick="setMode('recovering',event)">↑ Recovering</button>
    <button class="twin-reset-btn" onclick="resetSim()">↺ Reset Simulator</button>
    <span class="sim-label" id="sim-mode-label">MODE: NORMAL</span>
  </div>

  <!-- Arc Gauge Cards -->
  <div class="gauge-grid">
    <div class="gauge-card-wrap" id="card-temp">
      <canvas class="gauge-canvas-el" id="gauge-temp" height="170"></canvas>
    </div>
    <div class="gauge-card-wrap" id="card-vib">
      <canvas class="gauge-canvas-el" id="gauge-vib" height="170"></canvas>
    </div>
    <div class="gauge-card-wrap" id="card-cur">
      <canvas class="gauge-canvas-el" id="gauge-cur" height="170"></canvas>
    </div>
  </div>

  <!-- Stats row -->
  <div class="g4 mb">
    <div class="card" style="padding:14px;">
      <div class="kpi-label">Total Steps</div>
      <div style="font-size:1.8rem;font-weight:800;color:#fff;" id="ana-steps">0</div>
      <div class="kpi-unit">ticks elapsed</div>
      <div class="kpi-bar" style="margin-top:8px;"><div class="kpi-bar-fill" id="bar-steps" style="background:linear-gradient(90deg,#a78bfa,#e879f9);width:0%"></div></div>
    </div>
    <div class="card" style="padding:14px;">
      <div class="kpi-label">Anomalies</div>
      <div style="font-size:1.8rem;font-weight:800;color:var(--red);" id="ana-anomalies">0</div>
      <div class="kpi-unit">detected</div>
      <div class="kpi-bar" style="margin-top:8px;"><div class="kpi-bar-fill" id="bar-anomalies" style="background:linear-gradient(90deg,#f87171,#ef4444);width:0%"></div></div>
    </div>
    <div class="card" style="padding:14px;">
      <div class="kpi-label">Peak Temperature</div>
      <div style="font-size:1.8rem;font-weight:800;color:var(--yellow);" id="ana-peak-temp">45.0</div>
      <div class="kpi-unit">°C recorded</div>
      <div class="kpi-bar" style="margin-top:8px;"><div class="kpi-bar-fill" id="bar-peak-temp" style="background:linear-gradient(90deg,#fbbf24,#f97316);width:40%"></div></div>
    </div>
    <div class="card" style="padding:14px;">
      <div class="kpi-label">Peak Vibration</div>
      <div style="font-size:1.8rem;font-weight:800;color:#a040ff;" id="ana-peak-vib">0.300</div>
      <div class="kpi-unit">g recorded</div>
      <div class="kpi-bar" style="margin-top:8px;"><div class="kpi-bar-fill" id="bar-peak-vib" style="background:linear-gradient(90deg,#a040ff,#7c3aed);width:20%"></div></div>
    </div>
  </div>

  <!-- Live Sensor Stream Chart -->
  <div class="glass-chart-wrap gcw-violet mb">
    <div class="card-title">
      <span class="t-icon">📡</span> Live Motor Sensor Stream
      <div style="margin-left:auto;display:flex;gap:12px;font-size:0.62rem;font-weight:600;align-items:center;">
        <span style="display:flex;align-items:center;gap:4px;"><span style="width:8px;height:8px;border-radius:50%;background:#ff6040;display:inline-block;"></span>Temp</span>
        <span style="display:flex;align-items:center;gap:4px;"><span style="width:8px;height:8px;border-radius:50%;background:#a040ff;display:inline-block;"></span>Vib</span>
        <span style="display:flex;align-items:center;gap:4px;"><span style="width:8px;height:8px;border-radius:50%;background:#00e57a;display:inline-block;"></span>Current</span>
      </div>
    </div>
    <canvas id="chart" class="twin-chart-canvas"></canvas>
  </div>

  <!-- Analytics Charts (temp history / vib+cur) -->
  <div class="g2 mb">
    <div class="glass-chart-wrap gcw-red">
      <div class="card-title">
        <span class="t-icon">🌡</span> Temperature History
        <div style="margin-left:auto;display:flex;gap:10px;font-size:0.62rem;font-weight:600;align-items:center;">
          <span style="display:flex;align-items:center;gap:4px;"><span style="width:8px;height:8px;border-radius:50%;background:#ff6040;display:inline-block;"></span>Temp</span>
          <span style="display:flex;align-items:center;gap:4px;"><span style="width:8px;height:8px;border-radius:50%;background:rgba(167,139,250,0.6);display:inline-block;"></span>Threshold</span>
        </div>
      </div>
      <canvas id="chart-temp" style="width:100%;height:120px;display:block;max-height:120px;"></canvas>
    </div>
    <div class="glass-chart-wrap gcw-purple">
      <div class="card-title">
        <span class="t-icon">📳</span> Vibration + Current Overlay
        <div style="margin-left:auto;display:flex;gap:10px;font-size:0.62rem;font-weight:600;align-items:center;">
          <span style="display:flex;align-items:center;gap:4px;"><span style="width:8px;height:8px;border-radius:50%;background:#a040ff;display:inline-block;"></span>Vib</span>
          <span style="display:flex;align-items:center;gap:4px;"><span style="width:8px;height:8px;border-radius:50%;background:#00e57a;display:inline-block;"></span>Current</span>
        </div>
      </div>
      <canvas id="chart-vib-cur" style="width:100%;height:120px;display:block;max-height:120px;"></canvas>
    </div>
  </div>

  <!-- Event Log -->
  <div class="card">
    <div class="card-title">
      <span class="t-icon">📋</span> Motor Event Log
      <span style="margin-left:auto;font-size:0.68rem;color:var(--red);font-weight:700;" id="alert-count">0 anomalies</span>
    </div>
    <div class="twin-alert-list" id="alert-list">
      <div class="alert-row ok"><span class="at">--:--:--</span><span style="font-size:0.72rem;">System initialized. Motor twin online.</span></div>
    </div>
  </div>
</div>

<!-- ══════════════════════════════════════════════
     PAGE 11 — MOTOR ANATOMY  (NEW - JARVIS Backend)
══════════════════════════════════════════════ -->
<div class="page" id="page-anatomy">
  <div class="sec-head">
    <h1><span class="emoji">🔩</span> Motor Anatomy</h1>
    <p>Live 3D visualization · Cross-section & side view · Component health mapping</p>
  </div>

  <!-- Banners -->
  <div class="anatomy-fault-banner" id="anatomy-fault-banner">
    <span>⚠</span><span id="anatomy-banner-text">Fault active — affected components highlighted</span>
  </div>
  <div class="anatomy-warn-banner" id="anatomy-warn-banner">
    <span>◈</span><span id="anatomy-warn-text">Sensor thresholds exceeded — degraded components shown</span>
  </div>

  <!-- 3D Motor View -->
  <div class="card mb">
    <div class="card-title" style="justify-content:space-between;flex-wrap:wrap;gap:8px;">
      <span>🔩 Motor 3D Visualization · STARK MDT-01</span>
      <div style="display:flex;gap:6px;flex-wrap:wrap;">
        <button class="m3d-btn active" id="btn3d-rotate" onclick="toggle3DRotate(this)">⟳ Auto-Rotate</button>
        <button class="m3d-btn" id="btn3d-explode" onclick="toggle3DExplode(this)">⊞ Explode</button>
        <button class="m3d-btn" id="btn3d-wire" onclick="toggle3DWire(this)">⌗ Wireframe</button>
        <button class="m3d-btn" id="btn3d-reset" onclick="reset3DView()">↺ Reset</button>
      </div>
    </div>
    <div class="motor3d-wrap" id="motor3d-wrap">
      <canvas id="canvas-3d"></canvas>
      <div class="motor3d-badge">3D · INTERACTIVE</div>
      <div class="explode-bar-wrap" id="explode-bar-wrap" style="display:none;">
        DISMANTLE <input type="range" id="explode-slider" min="0" max="100" value="0" oninput="setExplode(this.value)">
      </div>
      <div class="motor3d-hint">DRAG to rotate · SCROLL to zoom · EXPLODE to dismantle</div>
    </div>
  </div>

  <!-- 2D Anatomy Views -->
  <div class="g2 mb">
    <div class="card" style="position:relative;">
      <div class="card-title">
        <span class="t-icon">⊕</span> Cross-Section · End View
      </div>
      <div style="display:flex;gap:6px;flex-wrap:wrap;margin-bottom:10px;">
        <span class="view-badge-sg" id="badge-cross-status">NOMINAL</span>
        <span class="view-badge-sg" id="badge-cross-phase">PHASE: A/B/C</span>
        <span class="view-badge-sg" id="badge-cross-bearing">BEARINGS: OK</span>
      </div>
      <div class="anatomy-canvas-wrap" id="cross-wrap" style="position:relative;">
        <canvas id="canvas-cross" height="380"></canvas>
        <div id="damage-pins-cross"></div>
      </div>
    </div>
    <div class="card" style="position:relative;">
      <div class="card-title">
        <span class="t-icon">▬</span> Longitudinal Cutaway · Side View
      </div>
      <div style="display:flex;gap:6px;flex-wrap:wrap;margin-bottom:10px;">
        <span class="view-badge-sg" id="badge-side-status">NOMINAL</span>
        <span class="view-badge-sg" id="badge-side-shaft">SHAFT: OK</span>
        <span class="view-badge-sg" id="badge-side-thermal">THERMAL: OK</span>
      </div>
      <div class="anatomy-canvas-wrap" id="side-wrap" style="position:relative;">
        <canvas id="canvas-side" height="240"></canvas>
        <div id="damage-pins-side"></div>
      </div>
    </div>
  </div>

  <!-- Parts Status Grid -->
  <div class="card mb">
    <div class="card-title"><span class="t-icon">🔧</span> Component Status Grid</div>
    <div class="parts-status-grid" id="parts-status-grid"></div>
  </div>

  <!-- Fault Matrix -->
  <div class="card">
    <div class="card-title"><span class="t-icon">📊</span> Fault → Component Mapping</div>
    <div style="overflow-x:auto;">
      <table class="fault-matrix-table">
        <thead><tr><th>Fault</th><th>Affected Components</th><th>Signature</th></tr></thead>
        <tbody>
          <tr><td>Bearing Wear</td><td><span class="fm-tag red">Front Bearing</span><span class="fm-tag red">Rear Bearing</span><span class="fm-tag red">Shaft</span><span class="fm-tag amber">Rotor</span></td><td>↑ Vib · ↑ Temp · ↓ RPM</td></tr>
          <tr><td>Overload</td><td><span class="fm-tag red">Phase A/B/C</span><span class="fm-tag red">Terminal Box</span><span class="fm-tag amber">Stator</span></td><td>↑ Current · ↑ Temp · ↓ RPM</td></tr>
          <tr><td>Rotor Imbalance</td><td><span class="fm-tag red">Rotor</span><span class="fm-tag red">Shaft</span><span class="fm-tag red">Bearings</span></td><td>↑↑ Vib · Mild Temp</td></tr>
          <tr><td>Phase Loss</td><td><span class="fm-tag red">Phase A</span><span class="fm-tag red">Terminal Box</span><span class="fm-tag amber">Rotor</span></td><td>↑ Current · ↓↓ RPM</td></tr>
          <tr><td>Cooling Failure</td><td><span class="fm-tag red">Cooling Fins</span><span class="fm-tag red">Housing</span><span class="fm-tag red">All Windings</span></td><td>↑↑ Temp only</td></tr>
        </tbody>
      </table>
    </div>
  </div>
</div>

<!-- ══════════════════════════════════════════════
     PAGE 12 — FAULT INJECTION  (REDESIGNED — Multi-Parameter Direct Control)
══════════════════════════════════════════════ -->
<div class="page" id="page-inject">
  <div class="sec-head">
    <h1><span class="emoji">🧪</span> Fault Injection</h1>
    <p>Set artificial values for all 4 motor parameters as % of threshold · 24-sample noise buffers create realistic gauge jitter · Watch anatomy react live</p>
  </div>

  <!-- ── MAIN INJECTION PANEL ── -->
  <div class="card mb">
    <div class="card-title" style="margin-bottom:22px;">
      <span class="t-icon">🎛️</span> Parameter Injection — Direct Value Control
      <span style="margin-left:auto;font-size:0.6rem;color:var(--muted);font-weight:700;letter-spacing:2px;background:rgba(167,139,250,0.08);border:1px solid rgba(167,139,250,0.15);padding:3px 10px;border-radius:6px;">% OF THRESHOLD</span>
    </div>

    <!-- ─ 1. Internal Temperature ─ -->
    <div class="inj-param-row" id="inj-row-temp">
      <div class="inj-param-header">
        <div style="display:flex;align-items:center;gap:10px;">
          <div class="inj-param-icon" style="background:rgba(248,113,113,0.15);border-color:rgba(248,113,113,0.3);">🌡</div>
          <div><div class="inj-param-name">Internal Temperature</div><div class="inj-param-ref" id="inj-temp-ref">Threshold: 80°C</div></div>
        </div>
        <div style="display:flex;align-items:center;gap:10px;">
          <span class="inj-pct-label" id="inj-temp-pct-disp">OFF</span>
          <span class="inj-status-badge" id="inj-temp-status">OFF</span>
        </div>
      </div>
      <input type="range" class="inj-slider" id="inj-temp-pct" min="0" max="200" step="1" value="0" oninput="updateInjPreview()">
      <div class="inj-tick-row"><span>0%</span><span>50%</span><span style="color:rgba(52,211,153,0.6);">100% ▲</span><span>150%</span><span>200%</span></div>
      <div class="inj-preview-text" id="inj-temp-preview">Not injecting — motor simulation uses natural thermal model</div>
    </div>

    <!-- ─ 2. Internal Current ─ -->
    <div class="inj-param-row" id="inj-row-cur">
      <div class="inj-param-header">
        <div style="display:flex;align-items:center;gap:10px;">
          <div class="inj-param-icon" style="background:rgba(251,191,36,0.15);border-color:rgba(251,191,36,0.3);">⚡</div>
          <div><div class="inj-param-name">Internal Current</div><div class="inj-param-ref" id="inj-cur-ref">Threshold: 10 A</div></div>
        </div>
        <div style="display:flex;align-items:center;gap:10px;">
          <span class="inj-pct-label" id="inj-cur-pct-disp">OFF</span>
          <span class="inj-status-badge" id="inj-cur-status">OFF</span>
        </div>
      </div>
      <input type="range" class="inj-slider" id="inj-cur-pct" min="0" max="200" step="1" value="0" oninput="updateInjPreview()">
      <div class="inj-tick-row"><span>0%</span><span>50%</span><span style="color:rgba(52,211,153,0.6);">100% ▲</span><span>150%</span><span>200%</span></div>
      <div class="inj-preview-text" id="inj-cur-preview">Not injecting — motor simulation uses natural current model</div>
    </div>

    <!-- ─ 3. Internal Pressure ─ -->
    <div class="inj-param-row" id="inj-row-pres">
      <div class="inj-param-header">
        <div style="display:flex;align-items:center;gap:10px;">
          <div class="inj-param-icon" style="background:rgba(34,211,238,0.15);border-color:rgba(34,211,238,0.3);">🔵</div>
          <div><div class="inj-param-name">Internal Pressure</div><div class="inj-param-ref" id="inj-pres-ref">Threshold: 1013 hPa</div></div>
        </div>
        <div style="display:flex;align-items:center;gap:10px;">
          <span class="inj-pct-label" id="inj-pres-pct-disp">OFF</span>
          <span class="inj-status-badge" id="inj-pres-status">OFF</span>
        </div>
      </div>
      <input type="range" class="inj-slider" id="inj-pres-pct" min="0" max="200" step="1" value="0" oninput="updateInjPreview()">
      <div class="inj-tick-row"><span>0%</span><span>50%</span><span style="color:rgba(52,211,153,0.6);">100% ▲</span><span>150%</span><span>200%</span></div>
      <div class="inj-preview-text" id="inj-pres-preview">Not injecting — motor simulation uses ambient pressure model</div>
    </div>

    <!-- ─ 4. Vibrational Imbalance ─ -->
    <div class="inj-param-row" id="inj-row-vib">
      <div class="inj-param-header">
        <div style="display:flex;align-items:center;gap:10px;">
          <div class="inj-param-icon" style="background:rgba(167,139,250,0.15);border-color:rgba(167,139,250,0.3);">📳</div>
          <div><div class="inj-param-name">Vibrational Imbalance</div><div class="inj-param-ref" id="inj-vib-ref">Threshold: 1.5 g</div></div>
        </div>
        <div style="display:flex;align-items:center;gap:10px;">
          <span class="inj-pct-label" id="inj-vib-pct-disp">OFF</span>
          <span class="inj-status-badge" id="inj-vib-status">OFF</span>
        </div>
      </div>
      <input type="range" class="inj-slider" id="inj-vib-pct" min="0" max="200" step="1" value="0" oninput="updateInjPreview()">
      <div class="inj-tick-row"><span>0%</span><span>50%</span><span style="color:rgba(52,211,153,0.6);">100% ▲</span><span>150%</span><span>200%</span></div>
      <div class="inj-preview-text" id="inj-vib-preview">Not injecting — vibration uses natural bearing model</div>
    </div>

    <!-- Actions + Status -->
    <div style="display:flex;gap:10px;margin-top:22px;padding-top:18px;border-top:1px solid rgba(167,139,250,0.1);">
      <button class="inject-btn" style="flex:2;margin:0;" onclick="injectCustomParams()">⚡ Inject All Active Parameters</button>
      <button class="reset-btn-lg" style="flex:1;margin:0;" onclick="resetSim()">↺ Reset All</button>
    </div>
    <div style="display:flex;align-items:center;gap:14px;margin-top:12px;padding:12px 16px;background:rgba(167,139,250,0.04);border:1px solid rgba(167,139,250,0.1);border-radius:10px;">
      <div style="flex:1;">
        <div style="font-size:0.58rem;font-weight:700;color:var(--muted);letter-spacing:2.5px;text-transform:uppercase;margin-bottom:4px;">Active Injection</div>
        <div style="font-size:1rem;font-weight:800;color:var(--lavender);" id="active-fault-display">NONE</div>
      </div>
      <div style="text-align:right;">
        <div style="font-size:0.58rem;font-weight:700;color:var(--muted);letter-spacing:1.5px;text-transform:uppercase;margin-bottom:4px;">Injected At</div>
        <div style="font-size:0.75rem;font-weight:600;color:var(--muted);" id="active-fault-since">—</div>
      </div>
    </div>
    <div style="margin-top:10px;font-size:0.68rem;color:var(--muted);line-height:2;">
      Each active channel generates a <strong style="color:var(--lavender);">24-sample noise buffer</strong> cycling values between 80%–125% of the target — making gauges look realistically noisy. Switch to <strong style="color:var(--lavender);">Motor Anatomy</strong> to observe component health in real-time.
    </div>
  </div>

  <!-- ── BOTTOM ROW: Live Preview + Simulation Thresholds ── -->
  <div class="g2">

    <!-- Live Value Preview -->
    <div class="card">
      <div class="card-title"><span class="t-icon">📊</span> Injection Preview — Computed Ranges</div>
      <div style="display:flex;flex-direction:column;gap:10px;">

        <div class="inj-prev-row">
          <div class="inj-prev-icon" style="background:rgba(248,113,113,0.12);">🌡</div>
          <div style="flex:1;min-width:0;">
            <div class="inj-prev-label">Internal Temperature</div>
            <div class="inj-prev-range" id="prev-temp-range">— not active</div>
          </div>
          <div class="inj-prev-badge" id="prev-temp-badge">OFF</div>
        </div>

        <div class="inj-prev-row">
          <div class="inj-prev-icon" style="background:rgba(251,191,36,0.12);">⚡</div>
          <div style="flex:1;min-width:0;">
            <div class="inj-prev-label">Internal Current</div>
            <div class="inj-prev-range" id="prev-cur-range">— not active</div>
          </div>
          <div class="inj-prev-badge" id="prev-cur-badge">OFF</div>
        </div>

        <div class="inj-prev-row">
          <div class="inj-prev-icon" style="background:rgba(34,211,238,0.12);">🔵</div>
          <div style="flex:1;min-width:0;">
            <div class="inj-prev-label">Internal Pressure</div>
            <div class="inj-prev-range" id="prev-pres-range">— not active</div>
          </div>
          <div class="inj-prev-badge" id="prev-pres-badge">OFF</div>
        </div>

        <div class="inj-prev-row">
          <div class="inj-prev-icon" style="background:rgba(167,139,250,0.12);">📳</div>
          <div style="flex:1;min-width:0;">
            <div class="inj-prev-label">Vibrational Imbalance</div>
            <div class="inj-prev-range" id="prev-vib-range">— not active</div>
          </div>
          <div class="inj-prev-badge" id="prev-vib-badge">OFF</div>
        </div>

      </div>
      <div style="margin-top:14px;padding:10px 12px;background:rgba(124,58,237,0.06);border:1px solid rgba(167,139,250,0.12);border-radius:8px;font-size:0.67rem;color:rgba(196,181,253,0.6);line-height:1.9;">
        <strong style="color:var(--lavender);">Buffer noise model:</strong> each tick samples a random value from [80%–125% of target]. 24 samples per channel cycle continuously for realistic sensor jitter.
      </div>
    </div>

    <!-- Simulation Thresholds -->
    <div class="card">
      <div class="card-title"><span class="t-icon">⚙️</span> Simulation Thresholds &amp; Parameters</div>
      <div style="display:flex;flex-direction:column;gap:0;">

        <div class="thresh-row">
          <div class="thresh-label">Tick Interval <span class="thresh-val" id="cfg-tick-val">700ms</span></div>
          <input type="range" class="config-slider-sg" id="cfg-tick" min="200" max="2000" step="100" value="700" oninput="updateTickInterval(this.value)">
        </div>

        <div class="thresh-divider">Alarm Thresholds — 100% reference for injection sliders above</div>

        <div class="thresh-row">
          <div class="thresh-label">🌡 Temp Alarm <span class="thresh-val" style="color:var(--red);" id="cfg-alarm-temp-val">80°C</span></div>
          <input type="range" class="config-slider-sg" id="cfg-alarm-temp" min="50" max="150" step="5" value="80"
            oninput="document.getElementById('cfg-alarm-temp-val').textContent=this.value+'°C';updateInjPreview()">
        </div>

        <div class="thresh-row">
          <div class="thresh-label">⚡ Current Alarm <span class="thresh-val" style="color:var(--yellow);" id="cfg-alarm-cur-val">10.0 A</span></div>
          <input type="range" class="config-slider-sg" id="cfg-alarm-cur" min="2" max="20" step="0.5" value="10"
            oninput="document.getElementById('cfg-alarm-cur-val').textContent=parseFloat(this.value).toFixed(1)+' A';updateInjPreview()">
        </div>

        <div class="thresh-row">
          <div class="thresh-label">🔵 Pressure Alarm <span class="thresh-val" style="color:var(--cyan);" id="cfg-alarm-pres-val">1013 hPa</span></div>
          <input type="range" class="config-slider-sg" id="cfg-alarm-pres" min="500" max="2000" step="10" value="1013"
            oninput="document.getElementById('cfg-alarm-pres-val').textContent=this.value+' hPa';updateInjPreview()">
        </div>

        <div class="thresh-row">
          <div class="thresh-label">📳 Vib Alarm <span class="thresh-val" style="color:var(--violet-light);" id="cfg-alarm-vib-val">1.5 g</span></div>
          <input type="range" class="config-slider-sg" id="cfg-alarm-vib" min="0.5" max="5" step="0.1" value="1.5"
            oninput="document.getElementById('cfg-alarm-vib-val').textContent=parseFloat(this.value).toFixed(1)+' g';updateInjPreview()">
        </div>

        <div class="thresh-divider">Simulation Engine</div>

        <div class="thresh-row">
          <div class="thresh-label">Noise Std (Temp) <span class="thresh-val" id="cfg-noise-temp-val">0.30</span></div>
          <input type="range" class="config-slider-sg" id="cfg-noise-temp" min="0" max="2" step="0.05" value="0.30"
            oninput="document.getElementById('cfg-noise-temp-val').textContent=parseFloat(this.value).toFixed(2)">
        </div>

        <div class="thresh-row">
          <div class="thresh-label">Fault Ramp Speed <span class="thresh-val" id="cfg-ramp-val">80 ticks</span></div>
          <input type="range" class="config-slider-sg" id="cfg-ramp" min="10" max="200" step="10" value="80"
            oninput="document.getElementById('cfg-ramp-val').textContent=this.value+' ticks'">
        </div>

        <div class="thresh-row" style="border-bottom:none;padding-bottom:0;">
          <div class="thresh-label">Chart Buffer <span class="thresh-val" id="cfg-buf-val">300</span></div>
          <input type="range" class="config-slider-sg" id="cfg-buf" min="50" max="500" step="50" value="300"
            oninput="document.getElementById('cfg-buf-val').textContent=this.value">
        </div>

      </div>
      <div style="margin-top:10px;padding-top:10px;border-top:1px solid rgba(167,139,250,0.08);font-size:0.65rem;color:var(--muted);line-height:1.9;">
        Threshold changes update injection preview instantly · Tick interval applies immediately · Engine params apply on next reset
      </div>
    </div>
  </div>
</div>

<!-- ══════════════════════════════════════════════
     PAGE 13 — RUL ANALYSIS
══════════════════════════════════════════════ -->
<div class="page" id="page-rul">
  <div class="sec-head">
    <h1><span class="emoji">🔋</span> RUL Analysis</h1>
    <p>Remaining Useful Life · Individual health indices · Master Health Index · Real-time prognostics engine</p>
  </div>

  <!-- ── Section 1: Live Injected Parameter Values ── -->
  <div class="rul-section-label mb" style="margin-bottom:10px;">LIVE PARAMETER STATUS — values driving health computation</div>
  <div class="g4 mb">
    <!-- Temperature -->
    <div class="rul-param-card t-card">
      <div style="display:flex;align-items:center;gap:10px;margin-bottom:12px;">
        <div style="width:32px;height:32px;border-radius:9px;background:rgba(248,113,113,0.15);border:1px solid rgba(248,113,113,0.3);display:flex;align-items:center;justify-content:center;font-size:0.95rem;flex-shrink:0;">🌡</div>
        <div style="flex:1;min-width:0;">
          <div style="font-size:0.72rem;font-weight:700;color:#fff;">Temperature</div>
          <div style="font-size:0.58rem;color:var(--muted);" id="rul-ref-temp">Threshold: 80°C</div>
        </div>
        <span class="inj-status-badge" id="rul-s-temp">—</span>
      </div>
      <div style="display:flex;align-items:baseline;gap:5px;">
        <span style="font-size:1.8rem;font-weight:900;color:#f87171;font-family:'Orbitron',sans-serif;transition:color 0.3s;" id="rul-v-temp">—</span>
        <span style="font-size:0.65rem;color:var(--muted);opacity:0.6;" id="rul-u-temp">°C</span>
      </div>
      <div style="margin-top:10px;height:3px;background:rgba(255,255,255,0.05);border-radius:2px;overflow:hidden;">
        <div id="rul-fill-temp" style="height:100%;border-radius:2px;background:#f87171;transition:width 0.7s cubic-bezier(0.4,0,0.2,1);width:0%;"></div>
      </div>
      <div style="font-size:0.59rem;color:var(--muted);margin-top:5px;font-weight:600;" id="rul-pct-temp">0% of threshold · No injection</div>
    </div>

    <!-- Current -->
    <div class="rul-param-card c-card">
      <div style="display:flex;align-items:center;gap:10px;margin-bottom:12px;">
        <div style="width:32px;height:32px;border-radius:9px;background:rgba(251,191,36,0.15);border:1px solid rgba(251,191,36,0.3);display:flex;align-items:center;justify-content:center;font-size:0.95rem;flex-shrink:0;">⚡</div>
        <div style="flex:1;min-width:0;">
          <div style="font-size:0.72rem;font-weight:700;color:#fff;">Current</div>
          <div style="font-size:0.58rem;color:var(--muted);" id="rul-ref-cur">Threshold: 10 A</div>
        </div>
        <span class="inj-status-badge" id="rul-s-cur">—</span>
      </div>
      <div style="display:flex;align-items:baseline;gap:5px;">
        <span style="font-size:1.8rem;font-weight:900;color:#fbbf24;font-family:'Orbitron',sans-serif;transition:color 0.3s;" id="rul-v-cur">—</span>
        <span style="font-size:0.65rem;color:var(--muted);opacity:0.6;" id="rul-u-cur">A</span>
      </div>
      <div style="margin-top:10px;height:3px;background:rgba(255,255,255,0.05);border-radius:2px;overflow:hidden;">
        <div id="rul-fill-cur" style="height:100%;border-radius:2px;background:#fbbf24;transition:width 0.7s cubic-bezier(0.4,0,0.2,1);width:0%;"></div>
      </div>
      <div style="font-size:0.59rem;color:var(--muted);margin-top:5px;font-weight:600;" id="rul-pct-cur">0% of threshold · No injection</div>
    </div>

    <!-- Pressure -->
    <div class="rul-param-card p-card">
      <div style="display:flex;align-items:center;gap:10px;margin-bottom:12px;">
        <div style="width:32px;height:32px;border-radius:9px;background:rgba(34,211,238,0.15);border:1px solid rgba(34,211,238,0.3);display:flex;align-items:center;justify-content:center;font-size:0.95rem;flex-shrink:0;">🔵</div>
        <div style="flex:1;min-width:0;">
          <div style="font-size:0.72rem;font-weight:700;color:#fff;">Pressure</div>
          <div style="font-size:0.58rem;color:var(--muted);" id="rul-ref-pres">Threshold: 1013 hPa</div>
        </div>
        <span class="inj-status-badge" id="rul-s-pres">—</span>
      </div>
      <div style="display:flex;align-items:baseline;gap:5px;">
        <span style="font-size:1.8rem;font-weight:900;color:#22d3ee;font-family:'Orbitron',sans-serif;transition:color 0.3s;" id="rul-v-pres">—</span>
        <span style="font-size:0.65rem;color:var(--muted);opacity:0.6;" id="rul-u-pres">hPa</span>
      </div>
      <div style="margin-top:10px;height:3px;background:rgba(255,255,255,0.05);border-radius:2px;overflow:hidden;">
        <div id="rul-fill-pres" style="height:100%;border-radius:2px;background:#22d3ee;transition:width 0.7s cubic-bezier(0.4,0,0.2,1);width:0%;"></div>
      </div>
      <div style="font-size:0.59rem;color:var(--muted);margin-top:5px;font-weight:600;" id="rul-pct-pres">0% of threshold · No injection</div>
    </div>

    <!-- Vibration -->
    <div class="rul-param-card v-card">
      <div style="display:flex;align-items:center;gap:10px;margin-bottom:12px;">
        <div style="width:32px;height:32px;border-radius:9px;background:rgba(167,139,250,0.15);border:1px solid rgba(167,139,250,0.3);display:flex;align-items:center;justify-content:center;font-size:0.95rem;flex-shrink:0;">📳</div>
        <div style="flex:1;min-width:0;">
          <div style="font-size:0.72rem;font-weight:700;color:#fff;">Vibration</div>
          <div style="font-size:0.58rem;color:var(--muted);" id="rul-ref-vib">Threshold: 1.5 g</div>
        </div>
        <span class="inj-status-badge" id="rul-s-vib">—</span>
      </div>
      <div style="display:flex;align-items:baseline;gap:5px;">
        <span style="font-size:1.8rem;font-weight:900;color:#a78bfa;font-family:'Orbitron',sans-serif;transition:color 0.3s;" id="rul-v-vib">—</span>
        <span style="font-size:0.65rem;color:var(--muted);opacity:0.6;" id="rul-u-vib">g</span>
      </div>
      <div style="margin-top:10px;height:3px;background:rgba(255,255,255,0.05);border-radius:2px;overflow:hidden;">
        <div id="rul-fill-vib" style="height:100%;border-radius:2px;background:#a78bfa;transition:width 0.7s cubic-bezier(0.4,0,0.2,1);width:0%;"></div>
      </div>
      <div style="font-size:0.59rem;color:var(--muted);margin-top:5px;font-weight:600;" id="rul-pct-vib">0% of threshold · No injection</div>
    </div>
  </div>

  <!-- ── Section 2: Individual Health Indices ── -->
  <div class="rul-section-label" style="margin-bottom:10px;">INDIVIDUAL HEALTH INDICES — each parameter's degradation state</div>
  <div class="g4 mb">
    <!-- Temperature HI -->
    <div class="card" style="text-align:center;padding:18px 10px 14px;">
      <div class="card-title" style="justify-content:center;margin-bottom:10px;">
        <span class="t-icon" style="background:rgba(248,113,113,0.15);border-color:rgba(248,113,113,0.25);">🌡</span> Temperature HI
      </div>
      <div class="rul-gauge-wrap">
        <canvas id="rul-g-temp" style="width:100%;height:110px;display:block;"></canvas>
        <div class="rul-gauge-center">
          <div class="rul-gauge-pct" id="rul-hi-temp-val" style="color:#34d399;">100%</div>
          <div class="rul-gauge-lbl">HEALTH INDEX</div>
        </div>
      </div>
      <span class="inj-status-badge" id="rul-hi-temp-badge" style="color:var(--green);border-color:rgba(52,211,153,0.4);background:rgba(52,211,153,0.08);">HEALTHY</span>
      <div style="font-size:0.58rem;color:rgba(167,139,250,0.4);margin-top:10px;font-weight:600;letter-spacing:1px;">WEIGHT: 25%</div>
    </div>

    <!-- Current HI -->
    <div class="card" style="text-align:center;padding:18px 10px 14px;">
      <div class="card-title" style="justify-content:center;margin-bottom:10px;">
        <span class="t-icon" style="background:rgba(251,191,36,0.15);border-color:rgba(251,191,36,0.25);">⚡</span> Current HI
      </div>
      <div class="rul-gauge-wrap">
        <canvas id="rul-g-cur" style="width:100%;height:110px;display:block;"></canvas>
        <div class="rul-gauge-center">
          <div class="rul-gauge-pct" id="rul-hi-cur-val" style="color:#34d399;">100%</div>
          <div class="rul-gauge-lbl">HEALTH INDEX</div>
        </div>
      </div>
      <span class="inj-status-badge" id="rul-hi-cur-badge" style="color:var(--green);border-color:rgba(52,211,153,0.4);background:rgba(52,211,153,0.08);">HEALTHY</span>
      <div style="font-size:0.58rem;color:rgba(167,139,250,0.4);margin-top:10px;font-weight:600;letter-spacing:1px;">WEIGHT: 25%</div>
    </div>

    <!-- Pressure HI -->
    <div class="card" style="text-align:center;padding:18px 10px 14px;">
      <div class="card-title" style="justify-content:center;margin-bottom:10px;">
        <span class="t-icon" style="background:rgba(34,211,238,0.15);border-color:rgba(34,211,238,0.25);">🔵</span> Pressure HI
      </div>
      <div class="rul-gauge-wrap">
        <canvas id="rul-g-pres" style="width:100%;height:110px;display:block;"></canvas>
        <div class="rul-gauge-center">
          <div class="rul-gauge-pct" id="rul-hi-pres-val" style="color:#34d399;">100%</div>
          <div class="rul-gauge-lbl">HEALTH INDEX</div>
        </div>
      </div>
      <span class="inj-status-badge" id="rul-hi-pres-badge" style="color:var(--green);border-color:rgba(52,211,153,0.4);background:rgba(52,211,153,0.08);">HEALTHY</span>
      <div style="font-size:0.58rem;color:rgba(167,139,250,0.4);margin-top:10px;font-weight:600;letter-spacing:1px;">WEIGHT: 25%</div>
    </div>

    <!-- Vibration HI -->
    <div class="card" style="text-align:center;padding:18px 10px 14px;">
      <div class="card-title" style="justify-content:center;margin-bottom:10px;">
        <span class="t-icon" style="background:rgba(167,139,250,0.15);border-color:rgba(167,139,250,0.25);">📳</span> Vibration HI
      </div>
      <div class="rul-gauge-wrap">
        <canvas id="rul-g-vib" style="width:100%;height:110px;display:block;"></canvas>
        <div class="rul-gauge-center">
          <div class="rul-gauge-pct" id="rul-hi-vib-val" style="color:#34d399;">100%</div>
          <div class="rul-gauge-lbl">HEALTH INDEX</div>
        </div>
      </div>
      <span class="inj-status-badge" id="rul-hi-vib-badge" style="color:var(--green);border-color:rgba(52,211,153,0.4);background:rgba(52,211,153,0.08);">HEALTHY</span>
      <div style="font-size:0.58rem;color:rgba(167,139,250,0.4);margin-top:10px;font-weight:600;letter-spacing:1px;">WEIGHT: 25%</div>
    </div>
  </div>

  <!-- ── Section 3+4: MHI + RUL ── -->
  <div class="rul-section-label" style="margin-bottom:10px;">MASTER HEALTH INDEX &amp; REMAINING USEFUL LIFE</div>
  <div class="g2 mb">

    <!-- MHI Card -->
    <div class="card">
      <div class="card-title"><span class="t-icon">🧠</span> Master Health Index (MHI)</div>
      <div style="display:flex;flex-direction:column;align-items:center;">
        <div class="rul-mhi-gauge">
          <canvas id="rul-g-mhi" style="width:100%;height:105px;display:block;"></canvas>
          <div class="rul-mhi-center">
            <div class="rul-mhi-pct" id="rul-mhi-val" style="color:#34d399;">100.0%</div>
            <div class="rul-gauge-lbl">MHI</div>
          </div>
        </div>

        <!-- Progress bar -->
        <div style="width:100%;margin-top:12px;">
          <div style="height:8px;background:rgba(255,255,255,0.04);border-radius:4px;overflow:hidden;">
            <div id="rul-mhi-bar" style="height:100%;width:100%;background:linear-gradient(90deg,#34d399,#22d3ee);border-radius:4px;transition:width 0.8s cubic-bezier(0.4,0,0.2,1),background 0.5s;"></div>
          </div>
          <div style="display:flex;justify-content:space-between;margin-top:5px;padding:0 2px;">
            <span style="font-size:0.54rem;color:rgba(248,113,113,0.55);font-weight:700;">0% CRITICAL</span>
            <span style="font-size:0.54rem;color:rgba(52,211,153,0.55);font-weight:700;">100% OPTIMAL</span>
          </div>
        </div>

        <!-- Weightings row -->
        <div style="display:flex;gap:6px;flex-wrap:wrap;justify-content:center;margin-top:14px;">
          <span class="rul-weight-chip">🌡 Temp 25%</span>
          <span class="rul-weight-chip">⚡ Current 25%</span>
          <span class="rul-weight-chip">🔵 Pressure 25%</span>
          <span class="rul-weight-chip">📳 Vibration 25%</span>
        </div>

        <!-- Status text box -->
        <div style="width:100%;margin-top:14px;padding:11px 14px;background:rgba(52,211,153,0.04);border:1px solid rgba(52,211,153,0.2);border-radius:10px;text-align:center;transition:all 0.4s;" id="rul-mhi-status-box">
          <div style="font-size:0.57rem;color:var(--muted);font-weight:700;letter-spacing:2px;margin-bottom:4px;">OVERALL MACHINE CONDITION</div>
          <div id="rul-mhi-status-text" style="font-size:0.92rem;font-weight:800;color:#34d399;font-family:'Orbitron',sans-serif;letter-spacing:1px;">OPTIMAL</div>
        </div>
      </div>
    </div>

    <!-- RUL Card -->
    <div class="card">
      <div class="card-title"><span class="t-icon">⏳</span> Remaining Useful Life (RUL)</div>
      <div class="rul-display">
        <div style="font-size:0.6rem;font-weight:700;color:var(--muted);letter-spacing:2px;text-transform:uppercase;">Est. time to failure threshold</div>

        <!-- Big value -->
        <div>
          <div class="rul-big-val" id="rul-main-val" style="color:#34d399;">365</div>
          <div class="rul-big-unit" id="rul-main-unit">DAYS</div>
        </div>

        <div class="rul-status-band" id="rul-status-band" style="color:var(--green);border-color:rgba(52,211,153,0.4);background:rgba(52,211,153,0.08);">
          ✅ MACHINE IN GOOD HEALTH
        </div>

        <!-- RUL Breakdown -->
        <div style="width:100%;padding:12px 16px;background:rgba(255,255,255,0.03);border:1px solid rgba(167,139,250,0.12);border-radius:10px;">
          <div style="font-size:0.57rem;color:var(--muted);font-weight:700;letter-spacing:2px;text-transform:uppercase;margin-bottom:10px;">RUL BREAKDOWN</div>
          <div style="display:flex;justify-content:space-between;align-items:center;padding:5px 0;border-bottom:1px solid rgba(167,139,250,0.06);">
            <span style="font-size:0.68rem;color:var(--muted);">Total Hours</span>
            <span style="font-size:0.78rem;font-weight:700;color:#fff;font-variant-numeric:tabular-nums;" id="rul-hours">8,760 hrs</span>
          </div>
          <div style="display:flex;justify-content:space-between;align-items:center;padding:5px 0;border-bottom:1px solid rgba(167,139,250,0.06);">
            <span style="font-size:0.68rem;color:var(--muted);">Total Days</span>
            <span style="font-size:0.78rem;font-weight:700;color:#fff;font-variant-numeric:tabular-nums;" id="rul-days">365 days</span>
          </div>
          <div style="display:flex;justify-content:space-between;align-items:center;padding:5px 0;">
            <span style="font-size:0.68rem;color:var(--muted);">MHI Basis</span>
            <span style="font-size:0.78rem;font-weight:700;font-variant-numeric:tabular-nums;" id="rul-mhi-basis" style="color:#34d399;">100.0%</span>
          </div>
        </div>

        <div style="font-size:0.64rem;color:var(--muted);line-height:1.75;text-align:center;padding:0 10px;max-width:320px;" id="rul-note-text">
          All parameters within safe bounds. Machine operating optimally.
        </div>
      </div>
    </div>
  </div>

  <!-- ── Section 5: Visual Charts ── -->
  <div class="rul-section-label" style="margin-bottom:10px;">HEALTH INDEX VISUALIZATIONS</div>
  <div class="g2 mb">
    <!-- Bar chart: HI comparison -->
    <div class="glass-chart-wrap gcw-violet">
      <div class="card-title"><span class="t-icon">📊</span> Health Index Comparison</div>
      <canvas id="rul-bar-chart" height="210"></canvas>
    </div>

    <!-- History line chart: MHI trend -->
    <div class="glass-chart-wrap gcw-green">
      <div class="card-title"><span class="t-icon">📈</span> MHI History (last 60 ticks)</div>
      <canvas id="rul-hist-chart" height="210"></canvas>
    </div>
  </div>

  <!-- Radar: all 4 HI visual -->
  <div class="glass-chart-wrap gcw-purple" style="margin-bottom:0;">
    <div class="card-title"><span class="t-icon">🕸</span> Parameter Health Radar — Degradation Profile</div>
    <canvas id="rul-radar-chart" height="260"></canvas>
  </div>
</div>

<!-- ══════════════════════════════════════════════
     PAGE 14 — MONETARY ANALYSIS
══════════════════════════════════════════════ -->
<div class="page" id="page-monetary">
  <div class="sec-head">
    <h1><span class="emoji">💰</span> Financial &amp; ESG Intelligence</h1>
    <p>Live current-based cost analysis · Dhanbad ₹9.50/kWh commercial rate · Daily &amp; Annual losses · Component failure ROI matrix</p>
  </div>

  <!-- ── Row 1: Bleed KPIs ── -->
  <div class="g4 mb">
    <!-- KPI 1: Financial Bleed Rate (Daily) -->
    <div class="kpi crit" id="mon-kpi-bleed">
      <div class="kpi-glow" style="background:var(--red);"></div>
      <div class="kpi-label">💸 Daily Financial Loss</div>
      <div class="kpi-value" style="color:var(--red);font-family:'Orbitron',sans-serif;font-size:1.9rem;" id="mon-bleed-val">₹0</div>
      <div class="kpi-unit">per day · excess current @ ₹9.50/kWh</div>
      <div class="kpi-bar"><div class="kpi-bar-fill" id="mon-bleed-bar" style="background:var(--red);width:0%;"></div></div>
      <div class="kpi-status" style="color:var(--red);font-size:0.62rem;" id="mon-bleed-status">COMPUTING...</div>
    </div>

    <!-- KPI 2: Annual Loss -->
    <div class="kpi crit" id="mon-kpi-annual" style="border-color:rgba(251,113,36,0.4);box-shadow:0 0 20px rgba(251,113,36,0.1);">
      <div class="kpi-glow" style="background:var(--orange);"></div>
      <div class="kpi-label">📅 Annual Projected Loss</div>
      <div class="kpi-value" style="color:var(--orange);font-family:'Orbitron',sans-serif;font-size:1.9rem;" id="mon-annual-val">₹0</div>
      <div class="kpi-unit">per year · if fault goes unresolved</div>
      <div class="kpi-bar"><div class="kpi-bar-fill" id="mon-annual-bar" style="background:var(--orange);width:0%;"></div></div>
      <div class="kpi-status" style="color:var(--orange);font-size:0.62rem;" id="mon-annual-status">DAILY × 365</div>
    </div>

    <!-- KPI 3: Wasted Power -->
    <div class="kpi warn" id="mon-kpi-kw">
      <div class="kpi-glow" style="background:var(--yellow);"></div>
      <div class="kpi-label">⚡ Wasted Power</div>
      <div class="kpi-value" style="color:var(--yellow);font-family:'Orbitron',sans-serif;font-size:1.9rem;" id="mon-kw-val">0.00 kW</div>
      <div class="kpi-unit">raw electrical waste · 3-phase 415V</div>
      <div class="kpi-bar"><div class="kpi-bar-fill" id="mon-kw-bar" style="background:var(--yellow);width:0%;"></div></div>
      <div class="kpi-status" style="color:var(--yellow);font-size:0.62rem;" id="mon-kw-status">LIVE DELTA</div>
    </div>

    <!-- KPI 4: Value at Risk -->
    <div class="kpi" style="border-color:rgba(34,211,238,0.3);box-shadow:0 0 20px rgba(34,211,238,0.07);">
      <div class="kpi-glow" style="background:var(--cyan);"></div>
      <div class="kpi-label">🏭 Value at Risk</div>
      <div class="kpi-value" style="color:var(--cyan);font-family:'Orbitron',sans-serif;font-size:1.9rem;">₹25,00,000</div>
      <div class="kpi-unit">total asset replacement cost</div>
      <div class="kpi-bar"><div class="kpi-bar-fill" style="background:var(--cyan);width:85%;"></div></div>
      <div class="kpi-status" style="color:var(--cyan);font-size:0.62rem;">IF KILL-SWITCH FAILS</div>
    </div>
  </div>

  <!-- ── Transparent Math Strip ── -->
  <div class="mb" style="background:rgba(124,58,237,0.06);border:1px solid rgba(167,139,250,0.14);border-radius:var(--radius);padding:14px 20px;display:flex;gap:24px;flex-wrap:wrap;align-items:center;">
    <div style="font-size:0.58rem;font-weight:800;color:var(--muted);letter-spacing:2px;text-transform:uppercase;flex-shrink:0;">MATH ENGINE</div>
    <div style="display:flex;gap:18px;flex-wrap:wrap;flex:1;">
      <div style="font-size:0.66rem;color:rgba(167,139,250,0.7);font-family:'Share Tech Mono',monospace;white-space:nowrap;">Δ Amps = Live − Baseline</div>
      <div style="font-size:0.66rem;color:rgba(251,191,36,0.7);font-family:'Share Tech Mono',monospace;white-space:nowrap;">Wasted kW = ΔAmps × 0.61</div>
      <div style="font-size:0.66rem;color:rgba(248,113,113,0.7);font-family:'Share Tech Mono',monospace;white-space:nowrap;">₹/Day = kW × 24hrs × ₹9.50/kWh</div>
      <div style="font-size:0.66rem;color:rgba(251,113,36,0.7);font-family:'Share Tech Mono',monospace;white-space:nowrap;">₹/Year = ₹/Day × 365</div>
      <div style="font-size:0.66rem;color:rgba(192,132,252,0.7);font-family:'Share Tech Mono',monospace;white-space:nowrap;">CO₂/Day = kW × 24hrs × 0.71 kg/kWh</div>
    </div>
    <div style="display:flex;flex-direction:column;align-items:flex-end;gap:4px;flex-shrink:0;">
      <div style="font-size:0.58rem;color:var(--muted);">Baseline: <span style="color:var(--lavender);font-weight:700;" id="mon-baseline-label">4.20 A</span></div>
      <div style="font-size:0.58rem;font-weight:700;color:rgba(251,191,36,0.8);background:rgba(251,191,36,0.08);border:1px solid rgba(251,191,36,0.2);border-radius:5px;padding:2px 8px;letter-spacing:1px;">📍 DHANBAD ₹9.50/kWh</div>
    </div>
  </div>

  <!-- ── Row 2: Charts ── -->
  <div class="g2 mb">
    <!-- Energy Gap Line Chart -->
    <div class="glass-chart-wrap gcw-red">
      <div class="card-title"><span class="t-icon">📉</span> Current Spike Monitor — Live vs Baseline
        <span style="margin-left:auto;font-size:0.58rem;color:var(--red);font-weight:700;letter-spacing:1px;">RED AREA = CASH BLEEDING</span>
      </div>
      <canvas id="mon-gap-chart" height="210"></canvas>
      <div style="margin-top:10px;display:flex;gap:16px;flex-wrap:wrap;">
        <div style="display:flex;align-items:center;gap:6px;font-size:0.64rem;color:var(--green);font-weight:600;">
          <div style="width:20px;height:2px;background:var(--green);border-radius:1px;border-top:1px dashed var(--green);"></div> Baseline 4.20A
        </div>
        <div style="display:flex;align-items:center;gap:6px;font-size:0.64rem;color:var(--red);font-weight:600;">
          <div style="width:20px;height:2px;background:var(--red);border-radius:1px;"></div> Live Current
        </div>
        <div style="display:flex;align-items:center;gap:6px;font-size:0.64rem;color:rgba(248,113,113,0.6);font-weight:600;">
          <div style="width:14px;height:10px;background:rgba(248,113,113,0.3);border-radius:2px;"></div> Wasted ₹ @ ₹9.50/kWh
        </div>
      </div>
    </div>

    <!-- Current → Cost Breakdown Panel -->
    <div class="glass-chart-wrap gcw-violet">
      <div class="card-title"><span class="t-icon">⚡</span> Current Spike → Cost Breakdown
        <span style="margin-left:auto;font-size:0.58rem;color:var(--yellow);font-weight:700;letter-spacing:1px;">DHANBAD ₹9.50/kWh</span>
      </div>
      <div style="display:flex;flex-direction:column;gap:10px;padding-top:4px;">
        <!-- Spike row -->
        <div style="background:rgba(248,113,113,0.06);border:1px solid rgba(248,113,113,0.18);border-radius:10px;padding:14px 16px;display:flex;justify-content:space-between;align-items:center;">
          <div>
            <div style="font-size:0.58rem;font-weight:800;color:var(--muted);letter-spacing:2px;text-transform:uppercase;margin-bottom:4px;">Current Spike (ΔA)</div>
            <div style="font-size:1.6rem;font-weight:900;color:var(--red);font-family:'Orbitron',sans-serif;" id="mon-spike-amps">+0.00 A</div>
            <div style="font-size:0.62rem;color:var(--muted);margin-top:2px;">above healthy baseline of 4.20A</div>
          </div>
          <div style="text-align:right;">
            <div style="font-size:0.58rem;font-weight:800;color:var(--muted);letter-spacing:2px;text-transform:uppercase;margin-bottom:4px;">Wasted Power</div>
            <div style="font-size:1.6rem;font-weight:900;color:var(--yellow);font-family:'Orbitron',sans-serif;" id="mon-spike-kw">0.000 kW</div>
            <div style="font-size:0.62rem;color:var(--muted);margin-top:2px;">ΔA × 0.61 PF constant</div>
          </div>
        </div>
        <!-- Cost grid -->
        <div style="display:grid;grid-template-columns:1fr 1fr;gap:8px;">
          <div style="background:rgba(251,191,36,0.06);border:1px solid rgba(251,191,36,0.2);border-radius:9px;padding:11px 13px;">
            <div style="font-size:0.56rem;color:var(--muted);font-weight:700;letter-spacing:1.5px;text-transform:uppercase;margin-bottom:5px;">Hourly Loss</div>
            <div style="font-size:1.15rem;font-weight:900;color:var(--yellow);font-family:'Orbitron',sans-serif;" id="mon-hourly-val">₹0</div>
            <div style="font-size:0.58rem;color:var(--muted);margin-top:2px;">kW × ₹9.50</div>
          </div>
          <div style="background:rgba(248,113,113,0.06);border:1px solid rgba(248,113,113,0.2);border-radius:9px;padding:11px 13px;">
            <div style="font-size:0.56rem;color:var(--muted);font-weight:700;letter-spacing:1.5px;text-transform:uppercase;margin-bottom:5px;">Daily Loss</div>
            <div style="font-size:1.15rem;font-weight:900;color:var(--red);font-family:'Orbitron',sans-serif;" id="mon-daily2-val">₹0</div>
            <div style="font-size:0.58rem;color:var(--muted);margin-top:2px;">kW × 24h × ₹9.50</div>
          </div>
          <div style="background:rgba(251,113,36,0.06);border:1px solid rgba(251,113,36,0.2);border-radius:9px;padding:11px 13px;">
            <div style="font-size:0.56rem;color:var(--muted);font-weight:700;letter-spacing:1.5px;text-transform:uppercase;margin-bottom:5px;">Monthly Loss</div>
            <div style="font-size:1.15rem;font-weight:900;color:var(--orange);font-family:'Orbitron',sans-serif;" id="mon-monthly-val">₹0</div>
            <div style="font-size:0.58rem;color:var(--muted);margin-top:2px;">Daily × 30</div>
          </div>
          <div style="background:rgba(251,113,36,0.08);border:1px solid rgba(251,113,36,0.3);border-radius:9px;padding:11px 13px;">
            <div style="font-size:0.56rem;color:var(--muted);font-weight:700;letter-spacing:1.5px;text-transform:uppercase;margin-bottom:5px;">Annual Loss</div>
            <div style="font-size:1.15rem;font-weight:900;color:var(--orange);font-family:'Orbitron',sans-serif;" id="mon-annual2-val">₹0</div>
            <div style="font-size:0.58rem;color:var(--muted);margin-top:2px;">Daily × 365</div>
          </div>
        </div>
        <!-- CO2 mini row -->
        <div style="background:rgba(147,51,234,0.06);border:1px solid rgba(147,51,234,0.2);border-radius:9px;padding:10px 14px;display:flex;justify-content:space-between;align-items:center;">
          <div style="font-size:0.62rem;font-weight:700;color:#c084fc;">🌿 Carbon Penalty (wasted CO₂)</div>
          <div style="display:flex;gap:16px;">
            <div style="text-align:right;"><div style="font-size:0.56rem;color:var(--muted);margin-bottom:2px;">Daily</div><div style="font-size:0.88rem;font-weight:800;color:#c084fc;font-family:'Orbitron',sans-serif;" id="mon-co2-val">0.0 kg</div></div>
            <div style="text-align:right;"><div style="font-size:0.56rem;color:var(--muted);margin-bottom:2px;">Annual</div><div style="font-size:0.88rem;font-weight:800;color:#c084fc;font-family:'Orbitron',sans-serif;" id="mon-co2-annual">0.0 kg</div></div>
          </div>
        </div>
      </div>
    </div>
  </div>

  <!-- ── Row 3: Prescriptive ROI — Component Failure Matrix ── -->
  <div class="card mb" style="border-color:rgba(52,211,153,0.3);box-shadow:0 0 30px rgba(52,211,153,0.07);background:rgba(52,211,153,0.02);">
    <div style="display:flex;align-items:center;gap:12px;margin-bottom:18px;">
      <div style="width:44px;height:44px;border-radius:12px;background:linear-gradient(135deg,rgba(52,211,153,0.25),rgba(16,185,129,0.15));border:1px solid rgba(52,211,153,0.35);display:flex;align-items:center;justify-content:center;font-size:1.3rem;flex-shrink:0;box-shadow:0 0 18px rgba(52,211,153,0.18);">🔧</div>
      <div>
        <div style="font-size:0.58rem;font-weight:800;color:rgba(52,211,153,0.6);letter-spacing:3px;text-transform:uppercase;">⚡ PRESCRIPTIVE ROI ANALYSIS — COMPONENT FAILURE MATRIX</div>
        <div style="font-size:1rem;font-weight:800;color:#fff;margin-top:4px;">Current Spike Cost vs Repair Cost · Dhanbad Industrial Rate ₹9.50/kWh</div>
      </div>
    </div>

    <!-- Daily / Annual headline -->
    <div style="display:grid;grid-template-columns:1fr 1fr;gap:12px;margin-bottom:18px;">
      <div style="background:rgba(248,113,113,0.07);border:1px solid rgba(248,113,113,0.22);border-radius:12px;padding:14px 18px;display:flex;justify-content:space-between;align-items:center;">
        <div>
          <div style="font-size:0.56rem;color:var(--muted);font-weight:700;letter-spacing:2px;text-transform:uppercase;margin-bottom:6px;">📅 Daily Financial Loss</div>
          <div style="font-size:2rem;font-weight:900;color:var(--red);font-family:'Orbitron',sans-serif;" id="roi-daily-big">₹0</div>
          <div style="font-size:0.62rem;color:var(--muted);margin-top:3px;">every 24 hrs at current fault level</div>
        </div>
        <div style="font-size:2.4rem;opacity:0.3;">📉</div>
      </div>
      <div style="background:rgba(251,113,36,0.07);border:1px solid rgba(251,113,36,0.22);border-radius:12px;padding:14px 18px;display:flex;justify-content:space-between;align-items:center;">
        <div>
          <div style="font-size:0.56rem;color:var(--muted);font-weight:700;letter-spacing:2px;text-transform:uppercase;margin-bottom:6px;">📆 Annual Projected Loss</div>
          <div style="font-size:2rem;font-weight:900;color:var(--orange);font-family:'Orbitron',sans-serif;" id="roi-annual-big">₹0</div>
          <div style="font-size:0.62rem;color:var(--muted);margin-top:3px;">if fault goes unresolved for 1 year</div>
        </div>
        <div style="font-size:2.4rem;opacity:0.3;">🔥</div>
      </div>
    </div>

    <!-- 3-Component Matrix -->
    <div style="font-size:0.58rem;font-weight:800;color:var(--muted);letter-spacing:3px;text-transform:uppercase;margin-bottom:10px;">COMPONENT FAILURE PROBABILITY MATRIX — CURRENT-RELATED FAULTS</div>
    <div style="display:flex;flex-direction:column;gap:10px;margin-bottom:18px;">

      <!-- A: Contactor -->
      <div style="background:rgba(52,211,153,0.04);border:1px solid rgba(52,211,153,0.2);border-radius:12px;padding:14px 18px;" id="roi-row-contactor">
        <div style="display:flex;align-items:center;gap:14px;flex-wrap:wrap;">
          <div style="width:38px;height:38px;border-radius:10px;background:rgba(52,211,153,0.12);border:1px solid rgba(52,211,153,0.3);display:flex;align-items:center;justify-content:center;font-size:1.1rem;flex-shrink:0;">🔌</div>
          <div style="flex:1;min-width:180px;">
            <div style="display:flex;align-items:center;gap:8px;margin-bottom:3px;">
              <div style="font-size:0.82rem;font-weight:800;color:#fff;">A. Contactor / Switchgear Degradation</div>
              <span style="font-size:0.58rem;font-weight:700;background:rgba(52,211,153,0.12);color:var(--green);border:1px solid rgba(52,211,153,0.3);border-radius:5px;padding:2px 8px;letter-spacing:1px;">25% OF FAULTS</span>
              <span style="font-size:0.58rem;font-weight:700;background:rgba(52,211,153,0.08);color:var(--green);border:1px solid rgba(52,211,153,0.2);border-radius:5px;padding:2px 8px;">THE CHEAP FIX</span>
            </div>
            <div style="font-size:0.68rem;color:var(--muted);line-height:1.6;">Pitted contacts cause phase imbalances → motor draws excess current to compensate. Catching this early stops energy waste instantly.</div>
          </div>
          <div style="display:grid;grid-template-columns:repeat(3,1fr);gap:8px;flex-shrink:0;min-width:300px;">
            <div style="background:rgba(14,8,24,0.5);border:1px solid rgba(52,211,153,0.15);border-radius:8px;padding:9px 11px;text-align:center;">
              <div style="font-size:0.52rem;color:var(--muted);font-weight:700;text-transform:uppercase;letter-spacing:1px;margin-bottom:3px;">Repair Cost</div>
              <div style="font-size:1rem;font-weight:900;color:var(--green);font-family:'Orbitron',sans-serif;">₹5,000–8,000</div>
            </div>
            <div style="background:rgba(14,8,24,0.5);border:1px solid rgba(251,191,36,0.15);border-radius:8px;padding:9px 11px;text-align:center;">
              <div style="font-size:0.52rem;color:var(--muted);font-weight:700;text-transform:uppercase;letter-spacing:1px;margin-bottom:3px;">Monthly Waste</div>
              <div style="font-size:1rem;font-weight:900;color:var(--yellow);font-family:'Orbitron',sans-serif;" id="roi-c-monthly">₹—</div>
            </div>
            <div style="background:rgba(14,8,24,0.5);border:1px solid rgba(52,211,153,0.15);border-radius:8px;padding:9px 11px;text-align:center;">
              <div style="font-size:0.52rem;color:var(--muted);font-weight:700;text-transform:uppercase;letter-spacing:1px;margin-bottom:3px;">Payback</div>
              <div style="font-size:1rem;font-weight:900;color:var(--green);font-family:'Orbitron',sans-serif;" id="roi-c-payback">— days</div>
            </div>
          </div>
        </div>
      </div>

      <!-- B: Process Overload -->
      <div style="background:rgba(251,191,36,0.04);border:1px solid rgba(251,191,36,0.2);border-radius:12px;padding:14px 18px;" id="roi-row-overload">
        <div style="display:flex;align-items:center;gap:14px;flex-wrap:wrap;">
          <div style="width:38px;height:38px;border-radius:10px;background:rgba(251,191,36,0.12);border:1px solid rgba(251,191,36,0.3);display:flex;align-items:center;justify-content:center;font-size:1.1rem;flex-shrink:0;">⚙️</div>
          <div style="flex:1;min-width:180px;">
            <div style="display:flex;align-items:center;gap:8px;margin-bottom:3px;">
              <div style="font-size:0.82rem;font-weight:800;color:#fff;">B. Process Overload / Friction Seizure</div>
              <span style="font-size:0.58rem;font-weight:700;background:rgba(251,191,36,0.12);color:var(--yellow);border:1px solid rgba(251,191,36,0.3);border-radius:5px;padding:2px 8px;letter-spacing:1px;">45% OF FAULTS</span>
              <span style="font-size:0.58rem;font-weight:700;background:rgba(251,191,36,0.08);color:var(--yellow);border:1px solid rgba(251,191,36,0.2);border-radius:5px;padding:2px 8px;">ENERGY SINK</span>
            </div>
            <div style="font-size:0.68rem;color:var(--muted);line-height:1.6;">Motor fights physical blockage → massive sustained current spike, racking up electricity bills until cleared.</div>
          </div>
          <div style="display:grid;grid-template-columns:repeat(3,1fr);gap:8px;flex-shrink:0;min-width:300px;">
            <div style="background:rgba(14,8,24,0.5);border:1px solid rgba(251,191,36,0.15);border-radius:8px;padding:9px 11px;text-align:center;">
              <div style="font-size:0.52rem;color:var(--muted);font-weight:700;text-transform:uppercase;letter-spacing:1px;margin-bottom:3px;">Repair Cost</div>
              <div style="font-size:1rem;font-weight:900;color:var(--yellow);font-family:'Orbitron',sans-serif;">₹12,000</div>
            </div>
            <div style="background:rgba(14,8,24,0.5);border:1px solid rgba(251,191,36,0.15);border-radius:8px;padding:9px 11px;text-align:center;">
              <div style="font-size:0.52rem;color:var(--muted);font-weight:700;text-transform:uppercase;letter-spacing:1px;margin-bottom:3px;">Monthly Waste</div>
              <div style="font-size:1rem;font-weight:900;color:var(--yellow);font-family:'Orbitron',sans-serif;" id="roi-o-monthly">₹—</div>
            </div>
            <div style="background:rgba(14,8,24,0.5);border:1px solid rgba(251,191,36,0.15);border-radius:8px;padding:9px 11px;text-align:center;">
              <div style="font-size:0.52rem;color:var(--muted);font-weight:700;text-transform:uppercase;letter-spacing:1px;margin-bottom:3px;">Payback</div>
              <div style="font-size:1rem;font-weight:900;color:var(--yellow);font-family:'Orbitron',sans-serif;" id="roi-o-payback">— days</div>
            </div>
          </div>
        </div>
      </div>

      <!-- C: Stator Winding -->
      <div style="background:rgba(248,113,113,0.04);border:1px solid rgba(248,113,113,0.25);border-radius:12px;padding:14px 18px;" id="roi-row-stator">
        <div style="display:flex;align-items:center;gap:14px;flex-wrap:wrap;">
          <div style="width:38px;height:38px;border-radius:10px;background:rgba(248,113,113,0.12);border:1px solid rgba(248,113,113,0.35);display:flex;align-items:center;justify-content:center;font-size:1.1rem;flex-shrink:0;">🔥</div>
          <div style="flex:1;min-width:180px;">
            <div style="display:flex;align-items:center;gap:8px;margin-bottom:3px;">
              <div style="font-size:0.82rem;font-weight:800;color:#fff;">C. Stator Winding &amp; Insulation Failure</div>
              <span style="font-size:0.58rem;font-weight:700;background:rgba(248,113,113,0.12);color:var(--red);border:1px solid rgba(248,113,113,0.3);border-radius:5px;padding:2px 8px;letter-spacing:1px;">30% OF FAULTS</span>
              <span style="font-size:0.58rem;font-weight:700;background:rgba(248,113,113,0.08);color:var(--red);border:1px solid rgba(248,113,113,0.2);border-radius:5px;padding:2px 8px;">CATASTROPHIC</span>
            </div>
            <div style="font-size:0.68rem;color:var(--muted);line-height:1.6;">The ultimate motor death — caused by ignoring excess current from Faults A or B. Excess amps generate extreme heat, melting copper insulation → catastrophic short circuit.</div>
          </div>
          <div style="display:grid;grid-template-columns:repeat(3,1fr);gap:8px;flex-shrink:0;min-width:300px;">
            <div style="background:rgba(14,8,24,0.5);border:1px solid rgba(248,113,113,0.2);border-radius:8px;padding:9px 11px;text-align:center;">
              <div style="font-size:0.52rem;color:var(--muted);font-weight:700;text-transform:uppercase;letter-spacing:1px;margin-bottom:3px;">Rewind Cost</div>
              <div style="font-size:1rem;font-weight:900;color:var(--red);font-family:'Orbitron',sans-serif;">₹2.5L–4L</div>
            </div>
            <div style="background:rgba(14,8,24,0.5);border:1px solid rgba(248,113,113,0.15);border-radius:8px;padding:9px 11px;text-align:center;">
              <div style="font-size:0.52rem;color:var(--muted);font-weight:700;text-transform:uppercase;letter-spacing:1px;margin-bottom:3px;">Loss Till Failure</div>
              <div style="font-size:1rem;font-weight:900;color:var(--red);font-family:'Orbitron',sans-serif;" id="roi-s-loss">₹—</div>
              <div style="font-size:0.5rem;color:var(--muted);margin-top:1px;">at current bleed rate</div>
            </div>
            <div style="background:rgba(14,8,24,0.5);border:1px solid rgba(248,113,113,0.25);border-radius:8px;padding:9px 11px;text-align:center;">
              <div style="font-size:0.52rem;color:var(--muted);font-weight:700;text-transform:uppercase;letter-spacing:1px;margin-bottom:3px;">Total Exposure</div>
              <div style="font-size:1rem;font-weight:900;color:var(--red);font-family:'Orbitron',sans-serif;" id="roi-s-total">₹—</div>
              <div style="font-size:0.5rem;color:var(--muted);margin-top:1px;">rewind + loss combined</div>
            </div>
          </div>
        </div>
      </div>
    </div>

    <!-- ROI Decision Banner -->
    <div style="background:rgba(52,211,153,0.05);border:1px solid rgba(52,211,153,0.2);border-radius:12px;padding:14px 18px;" id="mon-roi-banner">
      <div style="font-size:0.58rem;font-weight:800;color:rgba(52,211,153,0.6);letter-spacing:3px;text-transform:uppercase;margin-bottom:8px;">🤖 AI ROI RECOMMENDATION</div>
      <div style="font-size:0.82rem;font-weight:700;color:#fff;line-height:1.8;" id="mon-roi-text">
        Every day of delay costs <span style="color:var(--red);font-weight:800;" id="mon-roi-daily">₹0</span> in pure electrical waste.
        Contactor replacement (₹5,000–8,000) pays back in <span style="color:var(--green);font-weight:800;" id="mon-roi-days">—</span>.
        Delaying risks stator failure costing <strong style="color:var(--cyan);">₹2,50,000–₹4,00,000</strong> + asset replacement of <strong style="color:var(--cyan);">₹25,00,000</strong>.
      </div>
      <div style="display:flex;gap:10px;margin-top:12px;flex-wrap:wrap;">
        <div style="flex:1;background:rgba(52,211,153,0.08);border:1px solid rgba(52,211,153,0.2);border-radius:9px;padding:10px 14px;text-align:center;min-width:120px;">
          <div style="font-size:0.54rem;color:var(--muted);font-weight:700;letter-spacing:1.5px;text-transform:uppercase;margin-bottom:4px;">Contactor Payback</div>
          <div style="font-size:1.3rem;font-weight:900;color:var(--green);font-family:'Orbitron',sans-serif;" id="mon-roi-payback">— days</div>
        </div>
        <div style="flex:1;background:rgba(251,191,36,0.07);border:1px solid rgba(251,191,36,0.2);border-radius:9px;padding:10px 14px;text-align:center;min-width:120px;">
          <div style="font-size:0.54rem;color:var(--muted);font-weight:700;letter-spacing:1.5px;text-transform:uppercase;margin-bottom:4px;">Overload Fix Payback</div>
          <div style="font-size:1.3rem;font-weight:900;color:var(--yellow);font-family:'Orbitron',sans-serif;" id="mon-roi-payback-o">— days</div>
        </div>
        <div style="flex:1;background:rgba(248,113,113,0.07);border:1px solid rgba(248,113,113,0.2);border-radius:9px;padding:10px 14px;text-align:center;min-width:120px;">
          <div style="font-size:0.54rem;color:var(--muted);font-weight:700;letter-spacing:1.5px;text-transform:uppercase;margin-bottom:4px;">Monthly Waste</div>
          <div style="font-size:1.3rem;font-weight:900;color:var(--red);font-family:'Orbitron',sans-serif;" id="mon-roi-monthly">₹—</div>
        </div>
        <div style="flex:1;background:rgba(251,113,36,0.07);border:1px solid rgba(251,113,36,0.2);border-radius:9px;padding:10px 14px;text-align:center;min-width:120px;">
          <div style="font-size:0.54rem;color:var(--muted);font-weight:700;letter-spacing:1.5px;text-transform:uppercase;margin-bottom:4px;">Annual Waste</div>
          <div style="font-size:1.3rem;font-weight:900;color:var(--orange);font-family:'Orbitron',sans-serif;" id="mon-roi-annual">₹—</div>
        </div>
      </div>
    </div>

    <!-- Action buttons -->
    <div style="display:flex;gap:10px;margin-top:14px;flex-wrap:wrap;">
      <button onclick="monGenerateWO()" style="font-family:var(--font);font-size:0.75rem;font-weight:800;padding:11px 20px;border-radius:10px;border:1px solid rgba(52,211,153,0.5);background:linear-gradient(135deg,rgba(52,211,153,0.2),rgba(16,185,129,0.12));color:var(--green);cursor:pointer;letter-spacing:0.5px;transition:all 0.2s;box-shadow:0 4px 20px rgba(52,211,153,0.12);">
        📋 Generate Work Order
      </button>
      <button onclick="monExportReport()" style="font-family:var(--font);font-size:0.72rem;font-weight:700;padding:10px 18px;border-radius:10px;border:1px solid rgba(167,139,250,0.25);background:rgba(167,139,250,0.06);color:var(--lavender);cursor:pointer;transition:all 0.2s;">
        📤 Export ESG Report
      </button>
      <div style="margin-left:auto;font-size:0.58rem;color:var(--muted);align-self:center;line-height:1.6;">Updated live every 2-second tick<br><span style="color:rgba(251,191,36,0.6);">📍 Dhanbad Commercial Rate ₹9.50/kWh</span></div>
    </div>
  </div>
</div>

  </div><!-- end content -->
</div><!-- end main -->
<script>
/* ═══════════════════════════════════════════════════
   NAVIGATION
═══════════════════════════════════════════════════ */
const PAGES={
  overview:  ['Parameter Overview','Live furnace telemetry · Speedometer HUDs · Full system health at a glance'],
  sensors:   ['Live Sensor Data','All 6 sensor streams from ESP32'],
  alerts:    ['Alert Center','Anomaly events & notifications'],
  history:   ['Historical Trends','24-hour analysis & patterns'],
  twin:      ['Motor Digital Twin','Real-time simulation · Arc gauges · JARVIS engine'],
  anatomy:   ['Motor Anatomy','3D view · Cross-section · Component health map'],
  inject:    ['Fault Injection','Inject faults · Observe sensor response · Anatomy highlights'],
  rul:       ['RUL Analysis','Remaining Useful Life · Health Indices · Master Health Index · Prognostics'],
  monetary:  ['Financial & ESG Intelligence','Energy waste monetization · ROI analysis · Carbon penalty · Executive dashboard'],
  about:     ['About the Project','How it works · Sensors · AI · Tech Stack'],
  system:    ['System Information','Hardware, software & network'],
};

function goPage(name,el){
  document.querySelectorAll('.page').forEach(p=>p.classList.remove('active'));
  document.querySelectorAll('.nav-item').forEach(n=>n.classList.remove('active'));
  const pg=document.getElementById('page-'+name);
  if(pg) pg.classList.add('active');
  if(el) el.classList.add('active');
  const info=PAGES[name]||[name,''];
  document.getElementById('pageTitle').textContent=info[0];
  document.getElementById('pageSub').textContent=info[1];
  // Resize canvases when switching to twin pages
  if(name==='twin'){setTimeout(()=>{resizeGaugeCanvases();resizeTwinChartCanvases();drawTwinChart();},60);}
  if(name==='overview'){setTimeout(()=>{ resizeOvGauges(); if(!customInjActive&&twinMode==='normal'){drawOvGauges(852,9.81,21.4,5.2,1013,1500);}else if(typeof lastTwinReading!=='undefined'&&lastTwinReading){drawOvGauges(lastTwinReading.temp,lastTwinReading.vib,lastTwinReading.current,lastTwinReading._fp||5,lastTwinReading.pressure||1013,lastTwinReading.rpm||1500);}else{drawOvGauges(852,9.81,21.4,5.2,1013,1500);}},80);}
  if(name==='anatomy'){setTimeout(()=>{resizeAnatomyCanvases();if(engine3d&&engine3d.resize)engine3d.resize();},60);}
  if(name==='rul'){setTimeout(()=>{initRULCharts();updateRULPage();},80);}
}

/* ═══════════════════════════════════════════════════
   CHART.JS HELPERS
═══════════════════════════════════════════════════ */
const F='Montserrat';
const gc='rgba(167,139,250,0.08)';
const tc='#7c6fa0';
const ax={ticks:{color:tc,font:{family:F,size:10,weight:'600'}},grid:{color:gc}};

function mkLine(id,dsets,labels=[]){
  return new Chart(document.getElementById(id),{
    type:'line',data:{labels,datasets:dsets},
    options:{responsive:true,maintainAspectRatio:false,animation:false,
      scales:{x:{...ax,display:labels.length>0},y:ax},
      plugins:{legend:{labels:{color:tc,font:{family:F,size:10,weight:'600'},boxWidth:12,padding:12}}}}
  });
}
function ds(label,data,color,fill=false,stepped=false){
  const c=color;
  return{label,data,borderColor:c,
    backgroundColor:fill?c.replace('rgb','rgba').replace(')',',0.12)'):'transparent',
    fill,tension:stepped?0:0.4,stepped:stepped?'before':false,
    pointRadius:0,borderWidth:2};
}
function rnd(b,n,c=60){return Array.from({length:c},()=>+(b+(Math.random()-.5)*n*2).toFixed(2));}
function hrs60(){return Array.from({length:60},()=>'');}
function h24(){return Array.from({length:24},(_,i)=>`${String(i).padStart(2,'0')}:00`);}
// pushC: push val to dataset di, only push a label when di===0 to keep all datasets in sync
function pushCFix(chart,val,di,max=60){
  chart.data.datasets[di].data.push(val);
  if(di===0)chart.data.labels.push('');
  const d=chart.data.datasets[di].data;
  if(d.length>max){d.shift();if(di===0)chart.data.labels.shift();}
}
/* ═══════════════════════════════════════════════════
   CHART.JS INITS — PAGE 1 (OVERVIEW)
═══════════════════════════════════════════════════ */
// Initial vib baseline scaled to ×3 so it fits alongside temp on same axis
const VIB_DISPLAY_SCALE = 3;
const ovLine=mkLine('ov-line',[
  ds('K Type Thermocouple (°C)',rnd(852,20),'rgb(232,121,249)',true),
  ds('Vibration ×3',rnd(9.81,0.5).map(v=>+(v*VIB_DISPLAY_SCALE).toFixed(1)),'rgb(167,139,250)'),
],hrs60());
const ovBar=new Chart(document.getElementById('ov-bar'),{type:'bar',
  data:{labels:['6AM','7AM','8AM','9AM','10AM','11AM','Now'],
    datasets:[{label:'Avg Temp °C',data:[830,842,855,861,858,849,852],backgroundColor:['rgba(124,58,237,0.7)','rgba(139,74,252,0.7)','rgba(153,90,255,0.7)','rgba(167,106,255,0.7)','rgba(181,122,255,0.7)','rgba(195,138,255,0.7)','rgba(209,154,255,0.7)'],borderRadius:6,borderSkipped:false}]},
  options:{animation:false,responsive:true,maintainAspectRatio:false,scales:{x:ax,y:ax},plugins:{legend:{display:false}}}});
const ovRadar=new Chart(document.getElementById('ov-radar'),{type:'radar',
  data:{labels:['Temperature','Vibration','Current','Pressure','Overall'],
    datasets:[{label:'Live',data:[77,49,61,50,70],backgroundColor:'rgba(124,58,237,0.2)',borderColor:'#a78bfa',pointBackgroundColor:'#a78bfa',borderWidth:2},{label:'Safe Zone',data:[100,100,100,100,100],backgroundColor:'rgba(52,211,153,0.04)',borderColor:'rgba(52,211,153,0.25)',borderDash:[5,5],pointRadius:0,borderWidth:1}]},
  options:{animation:false,responsive:true,maintainAspectRatio:false,scales:{r:{ticks:{color:tc,font:{family:F,size:9},backdropColor:'transparent'},grid:{color:gc},pointLabels:{color:tc,font:{family:F,size:10,weight:'700'}}}},plugins:{legend:{labels:{color:tc,font:{family:F,size:10},boxWidth:12}}}}});
const ovArea=mkLine('ov-area',[ds('Fault Probability %',rnd(6,3),'rgb(232,121,249)',true)],hrs60());

/* ═══ PAGE 2 (SENSORS) ═══ */
const sTempLine=mkLine('s-tempLine',[ds('K Type Thermocouple',rnd(852,18),'rgb(248,113,113)',true),ds('DHT22',rnd(37,2),'rgb(34,211,238)')],hrs60());
const sScatter=new Chart(document.getElementById('s-scatter'),{type:'scatter',
  data:{datasets:[{label:'Normal',data:Array.from({length:40},()=>({x:+(9.5+(Math.random()-.5)*1.5).toFixed(2),y:+(9.5+(Math.random()-.5)*1.5).toFixed(2)})),backgroundColor:'rgba(167,139,250,0.6)',pointRadius:4},{label:'Anomaly',data:[],backgroundColor:'rgba(248,113,113,0.85)',pointRadius:6}]},
  options:{animation:false,responsive:true,maintainAspectRatio:false,scales:{x:{...ax,title:{display:true,text:'Vib X (m/s²)',color:tc,font:{family:F,size:10}}},y:{...ax,title:{display:true,text:'Vib Y (m/s²)',color:tc,font:{family:F,size:10}}}},plugins:{legend:{labels:{color:tc,font:{family:F,size:10},boxWidth:12}}}}});
const sCurStep=mkLine('s-curStep',[ds('Current (A)',rnd(21.4,2),'rgb(251,191,36)',true,true)],hrs60());
// Pressure trend
const sMixedChart=new Chart(document.getElementById('s-mixed'),{type:'line',
  data:{labels:Array.from({length:40},()=>''),datasets:[
    ds('Pressure hPa',rnd(1013,6,40),'rgb(52,211,153)',false)
  ]},
  options:{animation:false,responsive:true,maintainAspectRatio:false,scales:{x:ax,y:ax},plugins:{legend:{labels:{color:tc,font:{family:F,size:10},boxWidth:12}}}}});


/* ═══ PAGE 4 (ALERTS) — Smart Fault Diagnosis ═══ */
const aFreqChart=null; // replaced by fault signature radar
const aPieChart=null;  // replaced by AI diagnosis panel

// Deviation buffers for evolution chart (% deviation from baseline)
const aDevBufs={temp:[],vib:[],cur:[],pres:[]};
const A_BUF_MAX=60;

function dsAlt(color){
  return {data:[],borderColor:color,backgroundColor:color.replace('rgb','rgba').replace(')',',0.07)'),
  fill:false,tension:0.4,pointRadius:0,borderWidth:2};
}
const aEvoRefPlugin={
  id:'aEvoRef',
  afterDraw(chart){
    const{ctx,chartArea:{left,right,top,bottom},scales:{y}}=chart;
    [[50,'rgba(251,191,36,0.3)','WARN 50%'],[100,'rgba(248,113,113,0.3)','ALARM 100%']].forEach(([val,col,lbl])=>{
      const yp=y.getPixelForValue(val);
      if(yp<top||yp>bottom)return;
      ctx.save();ctx.beginPath();ctx.moveTo(left,yp);ctx.lineTo(right,yp);
      ctx.strokeStyle=col;ctx.lineWidth=1;ctx.setLineDash([4,5]);ctx.stroke();
      ctx.setLineDash([]);ctx.font='7px Montserrat,sans-serif';ctx.fillStyle=col;
      ctx.textAlign='right';ctx.fillText(lbl,right-4,yp-3);ctx.restore();
    });
  }
};
const aEvoChart=(()=>{
  const el=document.getElementById('a-evo');
  if(!el)return null;
  return new Chart(el,{
    type:'line',
    data:{
      labels:Array.from({length:A_BUF_MAX},()=>''),
      datasets:[
        dsAlt('rgb(248,113,113)'),  // TEMP
        dsAlt('rgb(167,139,250)'),  // VIB
        dsAlt('rgb(52,211,153)'),   // CURR
        dsAlt('rgb(251,191,36)'),   // PRES
      ]
    },
    options:{
      animation:false,responsive:true,maintainAspectRatio:false,
      scales:{
        x:{display:false},
        y:{
          ...ax,min:0,
          title:{display:true,text:'% deviation from baseline',color:'rgba(167,139,250,0.45)',font:{family:F,size:8}},
          ticks:{...ax.ticks,callback:v=>v+'%'}
        }
      },
      plugins:{legend:{display:false}}
    },
    plugins:[aEvoRefPlugin]
  });
})();

// Fault knowledge base for differential diagnosis
const FAULT_DIAGNOSIS={
  bearing_wear:{
    name:'BEARING WEAR',
    desc:'Progressive bearing degradation — micro-fractures causing friction heat buildup and vibration.',
    components:['Front Bearing','Rear Bearing','Shaft','Rotor'],
    pattern:'VIB spiked FIRST, TEMP followed (thermal friction lag). RPM declining slightly. Current nominal → rules out electrical fault. Cascade order: mechanical stress → friction heat → thermal expansion → accelerated wear.',
    action:'STOP motor within 4 hrs. Inspect bearing clearance & lubrication. Check for micro-pitting on races. Replace if clearance >0.05mm. Do not restart without bearing inspection.'
  },
  overload:{
    name:'MOTOR OVERLOAD',
    desc:'Motor exceeding rated torque — excessive current draw creating thermal stress on windings.',
    components:['Winding A','Winding B','Winding C','Terminal Box','Stator Core'],
    pattern:'CURR spiked FIRST, TEMP followed proportionally. VIB nominal → NOT a mechanical fault. RPM declining under load. Pure electrical signature. Driven equipment likely seized or undersized.',
    action:'Reduce mechanical load immediately. Inspect driven equipment for seizure or blockage. Verify motor rating matches load requirement. Check contactor and thermal relay settings.'
  },
  rotor_imbalance:{
    name:'ROTOR IMBALANCE',
    desc:'Asymmetric rotor mass — uneven centrifugal forces producing extreme vibration signature.',
    components:['Rotor','Shaft','Front Bearing','Rear Bearing'],
    pattern:'VIB EXTREMELY elevated (dominant signal). TEMP mildly affected. CURR and RPM near nominal. Classic mass-imbalance: centrifugal force ∝ ω² × eccentricity. Not an electrical fault.',
    action:'Schedule dynamic balancing. Check for debris on rotor or shaft bend. Motor can run briefly — monitor bearing temp closely. Avoid sustained operation above 150% vibration baseline.'
  },
  phase_loss:{
    name:'PHASE LOSS',
    desc:'Single-phase supply failure — motor running 2-phase, extreme overcurrent on remaining windings.',
    components:['Winding A','Terminal Box','Rotor'],
    pattern:'RPM dropped SEVERELY. CURR surged on remaining phases. VIB moderate (2× line freq torque ripple). TEMP rising. Electrical supply fault — not mechanical. Check incoming supply FIRST.',
    action:'EMERGENCY STOP immediately. Inspect supply, contactors, and fuses before ANY restart. Measure phase-to-phase voltages. Check winding insulation resistance. Do not restart until phase continuity confirmed.'
  },
  cooling_failure:{
    name:'COOLING FAILURE',
    desc:'Cooling system inoperative — heat cannot dissipate, temperature rising unchecked.',
    components:['Cooling Fins','Housing','Winding A','Winding B','Winding C'],
    pattern:'TEMP rising RAPIDLY. All other parameters nominal. Pure thermal isolation — no mechanical or electrical signatures. Fan blocked, belt broken, or ambient temperature anomaly. Exclusive thermal path fault.',
    action:'Reduce load to 50% immediately. Inspect cooling fan and ventilation path. Check for blocked fins or high ambient. Allow 30min thermal cool-down. Restart only after cooling restored.'
  }
};

/* ═══════════════════════════════════════════════════
   FAULT SIGNATURE RADAR — pure canvas polar chart
═══════════════════════════════════════════════════ */
function drawFaultRadar(temp,vib,rpm,cur,pres){
  const canvas=document.getElementById('a-sig-radar');
  if(!canvas)return;
  const W=canvas.offsetWidth||340,H=218;
  if(canvas.width!==W)canvas.width=W;
  canvas.height=H;
  const ctx=canvas.getContext('2d');
  ctx.clearRect(0,0,W,H);
  const cx=W/2,cy=H*0.48,R=Math.min(W,H)*0.36;
  const aT=getAlarmT(),aV=getAlarmV(),aC=getAlarmCur();
  // Deviation: how far from baseline relative to alarm threshold (0=baseline, 1=alarm)
  const devTemp =Math.max(0,(temp-45)/Math.max(1,aT-45));
  const devVib  =Math.max(0,(vib-0.30)/Math.max(0.01,aV-0.30));
  const devCur  =Math.max(0,(cur-4.2)/Math.max(0.1,aC-4.2));
  const devPres =Math.min(1.5,Math.abs(pres-1013)/200);
  const devs=[devTemp,devVib,devCur,devPres];
  const labels=['TEMP','VIB','CURR','PRES'];
  const N=4;
  const baseAngle=-Math.PI/2;
  const angles=Array.from({length:N},(_,i)=>baseAngle+(i/N)*Math.PI*2);
  const maxDev=Math.max(...devs);
  // Draw web rings: 25%, 50%, 75%, 100% of alarm threshold
  [1,0.75,0.5,0.25].forEach(frac=>{
    const r=R*frac;
    const isAlarm=frac===1,isWarn=frac===0.5;
    ctx.beginPath();
    angles.forEach((ang,i)=>{
      const x=cx+Math.cos(ang)*r,y=cy+Math.sin(ang)*r;
      i===0?ctx.moveTo(x,y):ctx.lineTo(x,y);
    });
    ctx.closePath();
    ctx.strokeStyle=isAlarm?'rgba(248,113,113,0.22)':isWarn?'rgba(251,191,36,0.22)':'rgba(167,139,250,0.1)';
    ctx.lineWidth=isAlarm||isWarn?1:0.7;
    if(isAlarm||isWarn)ctx.setLineDash([3,4]);
    ctx.stroke();ctx.setLineDash([]);
    // Ring label at top
    if(isAlarm||isWarn){
      ctx.save();ctx.font='6.5px Montserrat,sans-serif';
      ctx.fillStyle=isAlarm?'rgba(248,113,113,0.45)':'rgba(251,191,36,0.45)';
      ctx.textAlign='center';ctx.fillText(isAlarm?'ALARM':'WARN',cx,cy-r-4);ctx.restore();
    }
  });
  // Draw axis spokes + labels
  angles.forEach((ang,i)=>{
    ctx.save();ctx.beginPath();ctx.moveTo(cx,cy);
    ctx.lineTo(cx+Math.cos(ang)*R,cy+Math.sin(ang)*R);
    ctx.strokeStyle='rgba(167,139,250,0.18)';ctx.lineWidth=0.8;ctx.stroke();ctx.restore();
    const lx=cx+Math.cos(ang)*(R+20),ly=cy+Math.sin(ang)*(R+20);
    const d=devs[i];
    ctx.save();ctx.font='bold 7.5px Montserrat,sans-serif';
    ctx.fillStyle=d>0.75?'#f87171':d>0.4?'#fbbf24':d>0.1?'rgba(167,139,250,0.9)':'rgba(167,139,250,0.45)';
    ctx.textAlign='center';ctx.textBaseline='middle';ctx.fillText(labels[i],lx,ly);ctx.restore();
    // Dev % value near axis tip
    if(d>0.05){
      const pct=Math.round(d*100)+'%';
      const px=cx+Math.cos(ang)*Math.min(1.4,d)*R*0.82;
      const py=cy+Math.sin(ang)*Math.min(1.4,d)*R*0.82;
      ctx.save();ctx.font='bold 7px Orbitron,sans-serif';
      ctx.fillStyle=d>0.75?'#f87171':d>0.4?'#fbbf24':'#a78bfa';
      ctx.textAlign='center';ctx.textBaseline='middle';ctx.shadowColor=ctx.fillStyle;ctx.shadowBlur=4;
      ctx.fillText(pct,px,py);ctx.restore();
    }
  });
  // Fill polygon — current state
  const clampedDevs=devs.map(d=>Math.min(1.4,d));
  ctx.beginPath();
  angles.forEach((ang,i)=>{
    const x=cx+Math.cos(ang)*clampedDevs[i]*R,y=cy+Math.sin(ang)*clampedDevs[i]*R;
    i===0?ctx.moveTo(x,y):ctx.lineTo(x,y);
  });
  ctx.closePath();
  const fillCol=maxDev>0.75?'rgba(248,113,113,0.14)':maxDev>0.4?'rgba(251,191,36,0.12)':'rgba(167,139,250,0.09)';
  const strokeCol=maxDev>0.75?'rgba(248,113,113,0.85)':maxDev>0.4?'rgba(251,191,36,0.85)':'rgba(167,139,250,0.55)';
  ctx.fillStyle=fillCol;ctx.fill();
  ctx.strokeStyle=strokeCol;ctx.lineWidth=2;
  if(maxDev>0.75){ctx.shadowColor='rgba(248,113,113,0.4)';ctx.shadowBlur=10;}
  else if(maxDev>0.4){ctx.shadowColor='rgba(251,191,36,0.3)';ctx.shadowBlur=8;}
  ctx.stroke();ctx.shadowBlur=0;
  // Dot at each axis tip
  angles.forEach((ang,i)=>{
    const r2=clampedDevs[i]*R;
    if(r2<4)return;
    const x=cx+Math.cos(ang)*r2,y=cy+Math.sin(ang)*r2;
    const col=devs[i]>0.75?'#f87171':devs[i]>0.4?'#fbbf24':'#a78bfa';
    ctx.beginPath();ctx.arc(x,y,3.5,0,Math.PI*2);
    ctx.fillStyle=col;ctx.shadowColor=col;ctx.shadowBlur=8;ctx.fill();ctx.shadowBlur=0;
  });
  // Centre dot
  ctx.beginPath();ctx.arc(cx,cy,3,0,Math.PI*2);
  ctx.fillStyle='rgba(167,139,250,0.3)';ctx.fill();
}

/* ═══════════════════════════════════════════════════
   UPDATE ALERT CENTER — KPIs, radar, evolution, diagnosis
═══════════════════════════════════════════════════ */
function updateAlertCenter(r,fp,isAn,isWrn){
  const aT=getAlarmT(),aV=getAlarmV(),aC=getAlarmCur();
  // % deviation from baseline (relative to alarm threshold)
  const devTemp =Math.max(0,(r.temp-45)/Math.max(1,aT-45))*100;
  const devVib  =Math.max(0,(r.vib-0.30)/Math.max(0.01,aV-0.30))*100;
  const devCur  =Math.max(0,(r.current-4.2)/Math.max(0.1,aC-4.2))*100;
  const devPres =Math.min(150,Math.abs(r.pressure-1013)/200*100);
  const maxDev  =Math.max(devTemp,devVib,devCur,devPres);
  const paramNames=[['TEMP',devTemp],['VIB',devVib],['CURR',devCur],['PRES',devPres]];
  const worst=paramNames.reduce((a,b)=>b[1]>a[1]?b:a);

  // Push to evolution buffers
  [['temp',devTemp],['vib',devVib],['cur',devCur],['pres',devPres]].forEach(([k,v])=>{
    aDevBufs[k].push(+v.toFixed(1));
    if(aDevBufs[k].length>A_BUF_MAX)aDevBufs[k].shift();
  });
  // Update evolution chart
  if(aEvoChart){
    [aDevBufs.temp,aDevBufs.vib,aDevBufs.cur,aDevBufs.pres].forEach((buf,i)=>{
      aDevBufs[Object.keys(aDevBufs)[i]];
      aEvoChart.data.datasets[i].data=[...buf];
    });
    aEvoChart.update('none');
  }
  // Draw fault signature radar
  drawFaultRadar(r.temp,r.vib,0,r.current,r.pressure);

  // ── KPI: Fault Hypothesis ──
  const ft=faultType!=='none'?faultType.replace(/_/g,' ').toUpperCase():(customInjActive?'MULTI-PARAM':null);
  const hypEl=document.getElementById('a-hyp-val');
  const confEl=document.getElementById('a-hyp-conf');
  if(hypEl){
    hypEl.textContent=ft||(isAn?'ANOMALY':isWrn?'DEGRADING':'NONE');
    hypEl.style.color=isAn?'var(--red)':isWrn?'var(--yellow)':'var(--green)';
    hypEl.style.fontSize=ft&&ft.length>12?'0.62rem':'0.78rem';
  }
  if(confEl)confEl.textContent=isAn?`${fp}% model confidence`:isWrn?'degrading — watch closely':'awaiting fault signal';

  // ── KPI: Cascade Stage ──
  const ticks=faultOnset>=0?twinStep-faultOnset:0;
  const casEl=document.getElementById('a-cascade-val'),casSubEl=document.getElementById('a-cascade-sub');
  if(casEl){
    if(!isAn&&!isWrn){casEl.textContent='NOMINAL';casEl.style.color='var(--green)';}
    else if(isWrn||(isAn&&ticks<12)){casEl.textContent='EARLY';casEl.style.color='var(--yellow)';}
    else if(isAn&&ticks<35){casEl.textContent='BUILDING';casEl.style.color='var(--orange)';}
    else if(isAn&&ticks<70){casEl.textContent='CRITICAL';casEl.style.color='var(--red)';}
    else if(isAn){casEl.textContent='SEVERE';casEl.style.color='#ff3333';}
    if(casSubEl)casSubEl.textContent=isAn?`T+${ticks} ticks · ${fp}% conf`:isWrn?'onset detected':'all params in range';
  }

  // ── KPI: Worst Deviation ──
  const peakEl=document.getElementById('a-peak-dev'),peakPEl=document.getElementById('a-peak-param');
  if(peakEl){
    peakEl.textContent=`+${maxDev.toFixed(0)}%`;
    peakEl.style.color=maxDev>75?'var(--red)':maxDev>40?'var(--yellow)':'var(--lavender)';
  }
  if(peakPEl)peakPEl.textContent=`${worst[0]} leading deviation`;


  // ── Diagnosis Panel ──
  const d=faultType!=='none'&&FAULT_DIAGNOSIS[faultType]?FAULT_DIAGNOSIS[faultType]:null;
  const fnEl=document.getElementById('diag-fault-name'),fdEl=document.getElementById('diag-fault-desc');
  const fcEl=document.getElementById('diag-components'),fpEl=document.getElementById('diag-pattern'),faEl=document.getElementById('diag-action');
  const chipRed=c=>`<span style="font-size:0.62rem;color:#f87171;background:rgba(248,113,113,0.08);border:1px solid rgba(248,113,113,0.25);border-radius:5px;padding:2px 8px;font-weight:700;">${c}</span>`;
  const chipYel=c=>`<span style="font-size:0.62rem;color:#fbbf24;background:rgba(251,191,36,0.07);border:1px solid rgba(251,191,36,0.22);border-radius:5px;padding:2px 8px;font-weight:700;">${c}</span>`;

  if(d&&isAn){
    if(fnEl){fnEl.textContent=d.name;fnEl.style.color='#f87171';}
    if(fdEl)fdEl.textContent=d.desc;
    if(fcEl)fcEl.innerHTML=d.components.map(chipRed).join('');
    if(fpEl)fpEl.textContent=d.pattern;
    if(faEl)faEl.textContent=d.action;
  } else if(customInjActive&&isAn){
    const mechOnly=devVib>50&&devCur<30,elecOnly=devCur>50&&devVib<30,thermalOnly=devTemp>50&&devVib<20&&devCur<20;
    const hyp=mechOnly?'MECHANICAL FAULT':elecOnly?'ELECTRICAL FAULT':thermalOnly?'COOLING FAILURE':'COMPOUND FAULT';
    if(fnEl){fnEl.textContent=hyp;fnEl.style.color='#f87171';}
    if(fdEl)fdEl.textContent='Custom injection active — cross-correlating parameter deviations to classify fault category.';
    const comps=[];
    if(devTemp>40)comps.push('Thermal Path');if(devVib>40)comps.push('Rotating Assembly');
    if(devCur>40)comps.push('Electrical Windings');if(devRpm>30)comps.push('Drive Shaft');
    if(fcEl)fcEl.innerHTML=comps.length?comps.map(chipYel).join(''):`<span style="font-size:0.64rem;color:var(--muted);font-style:italic;">Analyzing...</span>`;
    if(fpEl)fpEl.textContent=mechOnly?'VIB elevated without CURR surge → mechanical origin. Rules out: overload, phase loss.':
      elecOnly?'CURR elevated without VIB → electrical origin. Check supply, windings, insulation.':
      thermalOnly?'TEMP isolated, all others nominal → cooling path fault or ambient anomaly.':
      'Multiple parameters deviating — compound fault or rapid cascade. Prioritize highest-deviation parameter.';
    if(faEl)faEl.textContent=mechOnly?'Inspect bearings, rotor balance, shaft alignment.':
      elecOnly?'Check power supply and phase continuity. Measure winding resistance before restart.':
      thermalOnly?'Inspect cooling fan and ventilation. Reduce load to 60%.':
      'Full inspection protocol. Prioritize by deviation magnitude. Consider scheduled shutdown.';
  } else {
    if(fnEl){fnEl.textContent='— NO FAULT —';fnEl.style.color='var(--muted)';}
    if(fdEl)fdEl.textContent='Motor operating within normal parameters.';
    if(fcEl)fcEl.innerHTML='<span style="font-size:0.64rem;color:var(--muted);font-style:italic;">None identified</span>';
    if(fpEl)fpEl.textContent='Awaiting fault signal to begin differential analysis.';
    if(faEl)faEl.textContent='System normal — continue standard monitoring cycle.';
  }
}

/* ═══ PAGE 5 (HISTORY) ═══ */
const H24=h24();
const hArea=new Chart(document.getElementById('h-area'),{type:'line',
  data:{labels:[...H24],datasets:[ds('Max Temp',H24.map(()=>+(850+Math.random()*40).toFixed(0)),'rgb(248,113,113)'),ds('Avg Temp',H24.map(()=>+(830+Math.random()*20).toFixed(0)),'rgb(232,121,249)',true),ds('Min Temp',H24.map(()=>+(810+Math.random()*15).toFixed(0)),'rgb(167,139,250)')]},
  options:{animation:false,responsive:true,maintainAspectRatio:false,scales:{x:ax,y:ax},plugins:{legend:{labels:{color:tc,font:{family:F,size:10},boxWidth:12}}}}});
const hVibBar=new Chart(document.getElementById('h-vibBar'),{type:'bar',
  data:{labels:H24.filter((_,i)=>i%3===0),datasets:[{label:'Peak Vib m/s²',data:Array.from({length:8},()=>+(9.5+Math.random()*2).toFixed(2)),backgroundColor:'rgba(167,139,250,0.7)',borderRadius:5},{label:'Avg Vib m/s²',data:Array.from({length:8},()=>+(9.3+Math.random()).toFixed(2)),backgroundColor:'rgba(124,58,237,0.5)',borderRadius:5}]},
  options:{animation:false,responsive:true,maintainAspectRatio:false,scales:{x:ax,y:ax},plugins:{legend:{labels:{color:tc,font:{family:F,size:10},boxWidth:12}}}}});
const hBubble=new Chart(document.getElementById('h-bubble'),{type:'bubble',
  data:{datasets:[{label:'Normal Op',data:Array.from({length:20},()=>({x:+(810+Math.random()*70).toFixed(0),y:+(18+Math.random()*5).toFixed(1),r:Math.random()*5+3})),backgroundColor:'rgba(167,139,250,0.5)'},{label:'Anomaly',data:[],backgroundColor:'rgba(248,113,113,0.7)'}]},
  options:{animation:false,responsive:true,maintainAspectRatio:false,scales:{x:{...ax,title:{display:true,text:'Temperature (°C)',color:tc,font:{family:F,size:10}}},y:{...ax,title:{display:true,text:'Current (A)',color:tc,font:{family:F,size:10}}}},plugins:{legend:{labels:{color:tc,font:{family:F,size:10},boxWidth:12}}}}});
const hBody=document.getElementById('histBody');
for(let i=23;i>=0;i--){
  const a=Math.random()<0.15?Math.floor(Math.random()*3)+1:0;
  const st=a>1?'<span class="badge b-red">FAULT</span>':a===1?'<span class="badge b-yellow">WARN</span>':'<span class="badge b-green">OK</span>';
  hBody.innerHTML+=`<tr><td>${String(i).padStart(2,'0')}:00</td><td>${(840+Math.random()*30).toFixed(1)}</td><td>${(9.5+Math.random()*1.5).toFixed(2)}</td><td>${(20+Math.random()*3).toFixed(1)}</td><td>${(1010+Math.random()*8).toFixed(0)}</td><td style="color:${a>0?'var(--red)':'var(--green)'};font-weight:700;">${a}</td><td>${st}</td></tr>`;
}

/* ═══ VOICE NARRATION ENGINE ═══
═══════════════════════════════════════════════════ */
const VOICE_SCRIPTS=[
  {id:'intro',label:'🏭 Introduction',text:`Welcome to SteelGuard AI — a smart predictive maintenance system for steel plants. This dashboard shows you the health of a blast furnace in real time. Think of it like a doctor keeping an eye on a patient, but instead of a human, we are monitoring a giant furnace that runs at over 800 degrees Celsius! The goal is simple: catch problems before they happen, saving the plant from expensive breakdowns.`},
  {id:'problem',label:'❓ The Problem',text:`Here is the real-world problem this solves. Imagine a steel plant is running at full capacity. Suddenly, a bearing in the rolling mill fails. The entire production line stops. Every hour of downtime can cost 10 to 50 lakh rupees. Traditional maintenance means either checking machines too early — which wastes money — or too late — when the machine has already broken. Our system predicts failures 24 to 72 hours in advance, giving engineers time to fix it before disaster strikes.`},
  {id:'sensors',label:'📡 The Sensors',text:`We use 6 sensors, all connected to a tiny ESP32 microcontroller that costs around 300 rupees. First, a K-Type Thermocouple measures the furnace temperature up to 1250 degrees. Second, an ADXL345 accelerometer detects vibration — when a bearing is failing, the machine starts shaking more than usual. Third, an ACS712 sensor measures electric current — a motor drawing too much or too little current is a warning sign. Fourth, BMP280 monitors pressure. Fifth, MQ-2 detects toxic gases. And sixth, DS18B20 measures the ambient temperature.`},
  {id:'twin',label:'⚡ Motor Digital Twin',text:`The Motor Digital Twin is the live simulation engine. It models a 3-phase induction motor with real physics — temperature ramp, vibration signatures, RPM drop, and current surge. You can inject faults like bearing wear, rotor imbalance, phase loss, or cooling failure. Watch the arc gauges react and the motor anatomy highlight exactly which components are affected in real time. This demonstrates how a digital twin bridges the gap between physical hardware and software intelligence.`},
  {id:'cost',label:'💰 Cost & Impact',text:`The entire hardware setup costs only around 6 thousand 700 rupees — less than a single hour of downtime in a real steel plant. Our system detected anomalies with 97.3 percent accuracy in testing. The mean time between failures improved from 200 hours to 342 hours. And the estimated cost saved this month alone is 4.2 lakh rupees in prevented downtime. For a hackathon project built with beginner-friendly components, this demonstrates a real, deployable, high-impact solution for the steel industry.`}
];
let voiceSynth=window.speechSynthesis,voiceUtter=null,voicePlaying=false,voiceCurrentIdx=0,voiceSpeed=1;
const speeds=[0.8,1,1.2,1.5];let speedIdx=1,voiceTimer=null,voiceElapsed=0,voiceEstDuration=0;
function buildVoiceSections(){const w=document.getElementById('voiceSections');if(!w)return;w.innerHTML=VOICE_SCRIPTS.map((s,i)=>`<button class="voice-section-btn${i===0?' active':''}" onclick="jumpVoice(${i})">${s.label}</button>`).join('');}
buildVoiceSections();
function setVoiceActive(idx){document.querySelectorAll('.voice-section-btn').forEach((b,i)=>b.classList.toggle('active',i===idx));}
function highlightText(text){const kw=['predictive','maintenance','anomaly','fault','vibration','temperature','current','pressure','ESP32','Raspberry Pi','MQTT','steel plant','digital twin'];let h=text;kw.forEach(k=>{const re=new RegExp('\\b('+k.replace(/[.*+?^${}()|[\]\\]/g,'\\$&')+'s?)\\b','gi');h=h.replace(re,'<span class="voice-highlight">$1</span>');});return h;}
function fmtTime(s){return`${Math.floor(s/60)}:${String(s%60).padStart(2,'0')}`;}
function speakScript(idx){if(voiceUtter)voiceSynth.cancel();clearInterval(voiceTimer);voiceCurrentIdx=idx;setVoiceActive(idx);const sc=VOICE_SCRIPTS[idx];const td=document.getElementById('voiceTextDisplay');if(td)td.innerHTML=`<em style="color:var(--lavender);font-size:0.75rem;">Now playing:</em> ${highlightText(sc.text)}`;voiceUtter=new SpeechSynthesisUtterance(sc.text);voiceUtter.rate=voiceSpeed;voiceUtter.pitch=1.05;voiceUtter.volume=1;voiceEstDuration=Math.ceil(sc.text.split(' ').length/(voiceSpeed*2.5));voiceElapsed=0;const vd=document.getElementById('voiceDuration');if(vd)vd.textContent=fmtTime(voiceEstDuration);voiceUtter.onend=()=>{clearInterval(voiceTimer);voicePlaying=false;const pb=document.getElementById('voicePlayBtn');if(pb)pb.textContent='▶';const vp=document.getElementById('voiceProgress');if(vp)vp.style.width='100%';if(voiceCurrentIdx<VOICE_SCRIPTS.length-1)setTimeout(()=>{if(!voicePlaying)speakScript(voiceCurrentIdx+1);},800);};voiceSynth.speak(voiceUtter);voicePlaying=true;const pb=document.getElementById('voicePlayBtn');if(pb)pb.textContent='⏸';voiceTimer=setInterval(()=>{voiceElapsed=Math.min(voiceElapsed+1,voiceEstDuration);const pct=voiceEstDuration>0?(voiceElapsed/voiceEstDuration*100):0;const vp=document.getElementById('voiceProgress');if(vp)vp.style.width=pct+'%';const vt=document.getElementById('voiceTime');if(vt)vt.textContent=fmtTime(voiceElapsed);},1000);}
function toggleVoice(){if(voicePlaying){voiceSynth.pause();clearInterval(voiceTimer);voicePlaying=false;const pb=document.getElementById('voicePlayBtn');if(pb)pb.textContent='▶';}else{if(voiceSynth.paused){voiceSynth.resume();voicePlaying=true;const pb=document.getElementById('voicePlayBtn');if(pb)pb.textContent='⏸';voiceTimer=setInterval(()=>{voiceElapsed=Math.min(voiceElapsed+1,voiceEstDuration);const pct=voiceEstDuration>0?(voiceElapsed/voiceEstDuration*100):0;const vp=document.getElementById('voiceProgress');if(vp)vp.style.width=pct+'%';const vt=document.getElementById('voiceTime');if(vt)vt.textContent=fmtTime(voiceElapsed);},1000);}else{speakScript(voiceCurrentIdx);}}}
function restartVoice(){voicePlaying=false;speakScript(voiceCurrentIdx);}
function jumpVoice(idx){voicePlaying=false;speakScript(idx);}
function cycleSpeed(){speedIdx=(speedIdx+1)%speeds.length;voiceSpeed=speeds[speedIdx];const sb=document.getElementById('voiceSpeedBtn');if(sb)sb.textContent=voiceSpeed+'×';if(voicePlaying){voicePlaying=false;speakScript(voiceCurrentIdx);}}
function seekVoice(e){const rect=e.currentTarget.getBoundingClientRect();const pct=(e.clientX-rect.left)/rect.width;voiceElapsed=Math.floor(pct*voiceEstDuration);const vp=document.getElementById('voiceProgress');if(vp)vp.style.width=(pct*100)+'%';}

/* ═══════════════════════════════════════════════════
   ARC GAUGE RENDERER  (from JARVIS)
═══════════════════════════════════════════════════ */
function drawGauge(canvasId,opts){
  const canvas=document.getElementById(canvasId);
  if(!canvas)return;
  const rect=canvas.getBoundingClientRect();
  const W=canvas.width&&canvas.width>10?canvas.width:(rect.width>10?Math.round(rect.width):(canvas.offsetWidth||180));
  const H=canvas.height||170;
  if(canvas.width!==W&&W>10)canvas.width=W;
  const ctx=canvas.getContext('2d');
  ctx.clearRect(0,0,W,H);
  const{value,max,warn,alarm,color,label,unit}=opts;
  const cx=W/2,cy=H*0.48,R=Math.min(W,H)*0.38,p=Math.min(1,Math.max(0,value/max));
  let accentCol=color;
  const isAlarm=alarm&&value>=alarm,isWarn=!isAlarm&&warn&&value>=warn;
  if(isAlarm)accentCol='#f87171';else if(isWarn)accentCol='#fbbf24';
  const START=Math.PI*0.75,SWEEP=Math.PI*1.5;
  // Tick ring
  for(let i=0;i<=60;i++){const frac=i/60,ang=START+SWEEP*frac,isLong=i%10===0,isMed=i%5===0,r1=R+5,r2=R+(isLong?16:isMed?11:7);let tCol;if(alarm&&frac>=alarm/max)tCol=`rgba(248,113,113,${isLong?0.8:0.4})`;else if(warn&&frac>=warn/max)tCol=`rgba(251,191,36,${isLong?0.7:0.35})`;else tCol=`rgba(167,139,250,${isLong?0.6:isMed?0.35:0.2})`;ctx.strokeStyle=tCol;ctx.lineWidth=isLong?2:1;ctx.beginPath();ctx.moveTo(cx+Math.cos(ang)*r1,cy+Math.sin(ang)*r1);ctx.lineTo(cx+Math.cos(ang)*r2,cy+Math.sin(ang)*r2);ctx.stroke();}
  // Arc track bg
  ctx.save();ctx.strokeStyle='rgba(255,255,255,0.06)';ctx.lineWidth=4;ctx.lineCap='round';ctx.beginPath();ctx.arc(cx,cy,R,START,START+SWEEP);ctx.stroke();ctx.restore();
  // Warn zone
  if(warn){const wF=warn/max,wS=START+SWEEP*wF,wE=alarm?START+SWEEP*(alarm/max):START+SWEEP;ctx.save();ctx.strokeStyle='rgba(251,191,36,0.18)';ctx.lineWidth=4;ctx.lineCap='round';ctx.beginPath();ctx.arc(cx,cy,R,wS,wE);ctx.stroke();ctx.restore();}
  // Alarm zone
  if(alarm){const aF=alarm/max;ctx.save();ctx.strokeStyle='rgba(248,113,113,0.18)';ctx.lineWidth=4;ctx.lineCap='round';ctx.beginPath();ctx.arc(cx,cy,R,START+SWEEP*aF,START+SWEEP);ctx.stroke();ctx.restore();}
  // Value arc
  if(p>0.005){ctx.save();ctx.strokeStyle=accentCol;ctx.lineWidth=4;ctx.lineCap='round';ctx.shadowColor=accentCol;ctx.shadowBlur=12;ctx.beginPath();ctx.arc(cx,cy,R,START,START+SWEEP*p);ctx.stroke();ctx.lineWidth=1.5;ctx.shadowBlur=18;ctx.globalAlpha=0.45;ctx.beginPath();ctx.arc(cx,cy,R+2,START,START+SWEEP*p);ctx.stroke();ctx.restore();
  // Glowing tip
  const tA=START+SWEEP*p;ctx.save();ctx.shadowColor=accentCol;ctx.shadowBlur=20;ctx.fillStyle='#ffffff';ctx.beginPath();ctx.arc(cx+Math.cos(tA)*R,cy+Math.sin(tA)*R,4,0,Math.PI*2);ctx.fill();ctx.shadowBlur=8;ctx.fillStyle=accentCol;ctx.beginPath();ctx.arc(cx+Math.cos(tA)*R,cy+Math.sin(tA)*R,2.5,0,Math.PI*2);ctx.fill();ctx.restore();}
  // Inner deco rings
  [R*0.72,R*0.52].forEach((r,i)=>{ctx.save();ctx.strokeStyle=`rgba(167,139,250,${0.06+i*0.03})`;ctx.lineWidth=0.7;ctx.beginPath();ctx.arc(cx,cy,r,0,Math.PI*2);ctx.stroke();ctx.restore();});
  // Value text
  const dv=value>=1000?Math.round(value).toString():value>=100?value.toFixed(0):value>=10?value.toFixed(1):value.toFixed(2);
  ctx.save();ctx.font=`bold ${value>=1000?22:26}px Orbitron,sans-serif`;ctx.fillStyle=accentCol;ctx.textAlign='center';ctx.shadowColor=accentCol;ctx.shadowBlur=12;ctx.fillText(dv,cx,cy+9);ctx.restore();
  ctx.save();ctx.font='9px Montserrat,sans-serif';ctx.fillStyle='rgba(196,181,253,0.5)';ctx.textAlign='center';ctx.fillText(unit,cx,cy+24);ctx.restore();
  ctx.save();ctx.font='700 8px Montserrat,sans-serif';ctx.fillStyle='rgba(167,139,250,0.45)';ctx.textAlign='center';ctx.fillText(label.toUpperCase(),cx,H-12);ctx.restore();
  // HUD corner brackets
  const bS=8,bP=5;ctx.save();ctx.strokeStyle='rgba(167,139,250,0.22)';ctx.lineWidth=1;[[bP,bP,1,1],[W-bP,bP,-1,1],[bP,H-bP,1,-1],[W-bP,H-bP,-1,-1]].forEach(([x,y,dx,dy])=>{ctx.beginPath();ctx.moveTo(x+dx*bS,y);ctx.lineTo(x,y);ctx.lineTo(x,y+dy*bS);ctx.stroke();});ctx.restore();
  // Spin arc
  const now=performance.now()/1000;ctx.save();ctx.strokeStyle='rgba(167,139,250,0.2)';ctx.lineWidth=1.5;const ss=now*1.5;ctx.beginPath();ctx.arc(cx,cy,R*0.62,ss,ss+Math.PI*0.6);ctx.stroke();ctx.restore();
}

/* ═══════════════════════════════════════════════════
   MOTOR SIMULATOR CORE  (from JARVIS)
═══════════════════════════════════════════════════ */
let twinStep=0,twinMode='normal',faultType='none',faultSeverity=0.9,faultOnset=-1;
let tempState=45,twinAlertCount=0,peakTemp=45,peakVib=0.3,tickInterval=700,tickTimer=null;
let lastTwinReading=null; // caches last reading so tab-switches can redraw with live values
const twinBuffers={temp:[],vib:[],cur:[]};

const faultEffects={
  bearing_wear:{temp:25,vibMul:4.5,rpm:-80,cur:1.2},
  overload:{temp:35,vibMul:1.3,rpm:-120,cur:3.8},
  rotor_imbalance:{temp:10,vibMul:7.0,rpm:-20,cur:0.6},
  phase_loss:{temp:20,vibMul:2.0,rpm:-300,cur:5.0},
  cooling_failure:{temp:45,vibMul:1.1,rpm:-10,cur:0.3},
};
const faultDescs={
  bearing_wear:'Progressive bearing wear — elevated vibration, thermal buildup, slight RPM loss.',
  overload:'Motor beyond rated load — high current draw, temperature spike, RPM reduction.',
  rotor_imbalance:'Uneven rotor mass — extreme vibration signature, minimal thermal impact.',
  phase_loss:'Single phase lost — severe RPM drop, overcurrent on remaining phases.',
  cooling_failure:'Cooling system failed — extreme temperature rise, minimal other effects.',
};

function sigmoid(x){return 1/(1+Math.exp(-10*(x-0.5)));}
function randn(s){let u=0,v=0;while(!u)u=Math.random();while(!v)v=Math.random();return Math.sqrt(-2*Math.log(u))*Math.cos(2*Math.PI*v)*s;}
function getNoise(){return parseFloat(document.getElementById('cfg-noise-temp')?.value)||0.30;}
function getAlarmT(){return parseFloat(document.getElementById('cfg-alarm-temp')?.value)||80;}
function getAlarmV(){return parseFloat(document.getElementById('cfg-alarm-vib')?.value)||1.5;}
function getRamp(){return parseFloat(document.getElementById('cfg-ramp')?.value)||80;}

function getTwinReading(){
  twinStep++;
  let rT,rV,rR,rC,rP;
  if(customInjActive){
    // Use noise-buffered injected values; fall back to baseline if that param is OFF
    rT = getInjVal('temp') ?? 45;
    rV = getInjVal('vib')  ?? 0.30;
    rR = 1500;
    rC = getInjVal('cur')  ?? 4.2;
    rP = getInjVal('pres') ?? 1013;
  } else {
    let fx={temp:0,vibMul:1,rpm:0,cur:0};
    if(faultType!=='none'&&faultOnset>=0){
      const eff=faultEffects[faultType]||{};
      const prog=Math.min(1,(twinStep-faultOnset)/getRamp());
      const s=sigmoid(prog)*faultSeverity;
      fx.temp=(eff.temp||0)*s;fx.vibMul=1+((eff.vibMul||1)-1)*s;fx.rpm=(eff.rpm||0)*s;fx.cur=(eff.cur||0)*s;
    }
    if(twinMode==='normal'){rT=45;rV=0.30;rR=1500;rC=4.2;rP=1013;}
    else if(twinMode==='degrading'||twinMode==='fault'){
      tempState+=(1/300)*(45+fx.temp-tempState);
      rT=tempState;rV=0.30*fx.vibMul;rR=1500+fx.rpm;rC=4.2+fx.cur;rP=1013;
    } else if(twinMode==='recovering'){
      tempState+=(1/210)*(45-tempState);
      rT=tempState;rV=0.30;rR=1500*Math.min(1,(twinStep%300)/200);rC=4.2*Math.min(1,(twinStep%300)/200);rP=1013;
    } else {rT=45;rV=0.30;rR=1500;rC=4.2;rP=1013;}
  }
  // Dynamic clamps: when injection is active allow values up to 3× their threshold
  // so injected values above nominal threshold are never wrongly cut off
  const tMax = customInjActive ? Math.max(200, getThreshTemp() * 3) : 150;
  const vMax = customInjActive ? Math.max(20,  getThreshVib()  * 3) : 20;
  const cMax = customInjActive ? Math.max(20,  getThreshCur()  * 3) : 20;
  const pMax = customInjActive ? Math.max(3000,getThreshPres() * 3) : 3000;
  // When injection is active, do NOT add extra noise — the injected buffer value IS the value
  const noiseScale = customInjActive ? 0 : 1;
  const temp    =Math.max(20, Math.min(tMax, rT+randn(getNoise()*noiseScale)));
  const vib     =Math.max(0,  Math.min(vMax, rV+randn(0.015*noiseScale)));
  const rpm     =Math.max(0,  Math.min(3000, rR+randn(8*noiseScale)));
  const current =Math.max(0,  Math.min(cMax, rC+randn(0.08*noiseScale)));
  const pressure=Math.max(200,Math.min(pMax, rP+randn(1.5*noiseScale)));
  if(temp>peakTemp)peakTemp=temp;if(vib>peakVib)peakVib=vib;
  const aT=getAlarmT(),aV=getAlarmV();
  const aP=getThreshPres();
  const tA=temp>aT,vA=vib>aV,pA=pressure>aP*1.05||pressure<aP*0.92;
  const anomaly=tA||vA||pA||customInjActive||(faultType!=='none'&&twinStep-faultOnset>30);
  const hint=anomaly?'anomaly':(twinMode==='degrading'?'warning':'normal');
  return{temp,vib,rpm,current,pressure,anomaly_hint:hint,tempAlarm:tA,vibAlarm:vA,presAlarm:pA};
}

function updateTwinCards(r){
  const aT=getAlarmT(),aV=getAlarmV();
  drawGauge('gauge-temp',{value:r.temp,max:100,warn:aT*0.82,alarm:aT,color:'#f87171',label:'Temperature',unit:'°C'});
  drawGauge('gauge-vib',{value:r.vib,max:2,warn:aV*0.55,alarm:aV,color:'#a78bfa',label:'Vibration',unit:'g'});
  drawGauge('gauge-cur',{value:r.current,max:12,warn:7.5,alarm:10,color:'#34d399',label:'Current',unit:'A'});
  const setCard=(id,alarm,warn)=>{const el=document.getElementById(id);if(!el)return;el.classList.toggle('alarm',alarm);el.classList.toggle('warning',warn&&!alarm);};
  setCard('card-temp',r.tempAlarm,r.temp>aT*0.8);
  setCard('card-vib',r.vibAlarm,r.vib>aV*0.55);
  setCard('card-cur',r.current>10,r.current>7.5);
  // Stats
  const set=(id,v)=>{const el=document.getElementById(id);if(el)el.textContent=v;};
  set('ana-steps',twinStep);
  set('ana-anomalies',twinAlertCount);
  set('ana-peak-temp',peakTemp.toFixed(1));
  set('ana-peak-vib',peakVib.toFixed(3));
  const bp=document.getElementById('bar-steps');if(bp)bp.style.width=Math.min(100,twinStep/10)+'%';
  const ba=document.getElementById('bar-anomalies');if(ba)ba.style.width=Math.min(100,twinAlertCount*2)+'%';
  const bt=document.getElementById('bar-peak-temp');if(bt)bt.style.width=Math.min(100,(peakTemp/80)*100)+'%';
  const bv=document.getElementById('bar-peak-vib');if(bv)bv.style.width=Math.min(100,(peakVib/1.5)*100)+'%';
  // Inject tab
  const af=faultType!=='none'?faultType.replace(/_/g,' ').toUpperCase():'NONE';
  set('active-fault-display',af);
  const afd=document.getElementById('active-fault-since');
  if(afd)afd.textContent=faultOnset>=0?`injected step ${faultOnset} · ${twinStep-faultOnset} ticks ago`:'—';
  // sim label
  const sl=document.getElementById('sim-mode-label');
  if(sl)sl.textContent='MODE: '+twinMode.toUpperCase()+(faultType!=='none'?' · '+faultType.replace(/_/g,' ').toUpperCase():'');
}

function addTwinAlert(r){
  if(r.anomaly_hint==='normal')return;
  twinAlertCount++;
  const aCount=document.getElementById('alert-count');if(aCount)aCount.textContent=twinAlertCount+' anomalies';
  const now=new Date().toTimeString().slice(0,8);
  const aT=getAlarmT(),aV=getAlarmV();
  const msg=r.tempAlarm?`TEMP CRITICAL ${r.temp.toFixed(1)}°C > ${aT}°C`:r.vibAlarm?`VIB HIGH ${r.vib.toFixed(3)}g > ${aV}g`:`ANOMALY · mode=${twinMode} · fault=${faultType}`;
  const col=r.anomaly_hint==='anomaly'?'var(--red)':r.anomaly_hint==='warning'?'var(--yellow)':'var(--green)';
  const row=document.createElement('div');
  row.className='alert-row '+(r.anomaly_hint==='anomaly'?'crit':'warn');
  row.innerHTML=`<span class="at">${now}</span><span style="color:${col};font-size:0.68rem;font-weight:700;min-width:72px;">${r.anomaly_hint.toUpperCase()}</span><span style="font-size:0.68rem;color:var(--muted);">${msg}</span>`;
  const list=document.getElementById('alert-list');
  if(list){list.insertBefore(row,list.firstChild);if(list.children.length>14)list.removeChild(list.lastChild);}
}

/* ═══════════════════════════════════════════════════
   TWIN CHARTS  (raw canvas, no Chart.js)
═══════════════════════════════════════════════════ */
let twinChartCanvas,twinChartCtx,twinTempCanvas,twinTempCtx,twinVCCanvas,twinVCCtx;

function initTwinCharts(){
  twinChartCanvas=document.getElementById('chart');
  twinTempCanvas=document.getElementById('chart-temp');
  twinVCCanvas=document.getElementById('chart-vib-cur');
  if(twinChartCanvas)twinChartCtx=twinChartCanvas.getContext('2d');
  if(twinTempCanvas)twinTempCtx=twinTempCanvas.getContext('2d');
  if(twinVCCanvas)twinVCCtx=twinVCCanvas.getContext('2d');
}
initTwinCharts();

function resizeTwinChartCanvases(){
  [twinChartCanvas,twinTempCanvas,twinVCCanvas].forEach(c=>{
    if(!c)return;
    c.width=c.offsetWidth||c.parentElement?.offsetWidth||600;
    c.height=c.offsetHeight||150;
  });
}

function pushTwinBuffer(key,val,min,max){
  twinBuffers[key].push((val-min)/(max-min));
  const maxBuf=parseInt(document.getElementById('cfg-buf')?.value)||300;
  if(twinBuffers[key].length>maxBuf)twinBuffers[key].shift();
}

function drawTwinGrid(ctx,cw,ch){
  ctx.save();ctx.strokeStyle='rgba(167,139,250,0.06)';ctx.lineWidth=0.5;
  for(let i=1;i<8;i++){const x=(i/8)*cw;ctx.beginPath();ctx.moveTo(x,0);ctx.lineTo(x,ch);ctx.stroke();}
  for(let i=0;i<=4;i++){const y=(i/4)*ch;ctx.beginPath();ctx.moveTo(0,y);ctx.lineTo(cw,y);ctx.stroke();}
  for(let i=0;i<=4;i++){const y=(i/4)*ch;ctx.fillStyle='rgba(167,139,250,0.18)';ctx.font='7px Montserrat,sans-serif';ctx.textAlign='left';ctx.fillText(Math.round((1-i/4)*100)+'%',3,y+8);}
  ctx.restore();
}

function drawTwinLine(ctx,buf,color,cw,ch,n,glowR){
  if(buf.length<2)return;
  ctx.save();ctx.shadowColor=color;ctx.shadowBlur=glowR||6;ctx.strokeStyle=color;ctx.lineWidth=1.5;ctx.globalAlpha=0.9;ctx.lineCap='round';ctx.lineJoin='round';
  ctx.beginPath();
  buf.forEach((v,i)=>{const x=(i/(n-1))*cw,y=ch-v*ch*0.85-ch*0.05;i===0?ctx.moveTo(x,y):ctx.lineTo(x,y);});
  ctx.stroke();
  ctx.globalAlpha=0.04;ctx.shadowBlur=0;ctx.lineTo(cw,ch);ctx.lineTo(0,ch);ctx.closePath();ctx.fillStyle=color;ctx.fill();
  ctx.restore();
}

function drawTwinChart(){
  if(twinChartCtx){
    const cw=twinChartCanvas.width,ch=twinChartCanvas.height;
    twinChartCtx.clearRect(0,0,cw,ch);drawTwinGrid(twinChartCtx,cw,ch);
    const n=twinBuffers.temp.length||1;
    drawTwinLine(twinChartCtx,twinBuffers.cur,'#34d399',cw,ch,n,4);
    drawTwinLine(twinChartCtx,twinBuffers.vib,'#a78bfa',cw,ch,n,5);
    drawTwinLine(twinChartCtx,twinBuffers.temp,'#f87171',cw,ch,n,6);
  }
  if(twinTempCtx){
    const tw=twinTempCanvas.width,th=twinTempCanvas.height;
    twinTempCtx.clearRect(0,0,tw,th);drawTwinGrid(twinTempCtx,tw,th);
    const n=twinBuffers.temp.length||1;
    drawTwinLine(twinTempCtx,twinBuffers.temp,'#f87171',tw,th,n,6);
    const aN=(getAlarmT()-20)/130;const ty=th-aN*th*0.85-th*0.05;
    twinTempCtx.save();twinTempCtx.strokeStyle='rgba(167,139,250,0.35)';twinTempCtx.lineWidth=1;twinTempCtx.setLineDash([6,4]);twinTempCtx.beginPath();twinTempCtx.moveTo(0,ty);twinTempCtx.lineTo(tw,ty);twinTempCtx.stroke();twinTempCtx.setLineDash([]);twinTempCtx.fillStyle='rgba(167,139,250,0.4)';twinTempCtx.font='8px Montserrat,sans-serif';twinTempCtx.textAlign='right';twinTempCtx.fillText('ALARM',tw-4,ty-3);twinTempCtx.restore();
  }
  if(twinVCCtx){
    const vw=twinVCCanvas.width,vh=twinVCCanvas.height;
    twinVCCtx.clearRect(0,0,vw,vh);drawTwinGrid(twinVCCtx,vw,vh);
    const n=twinBuffers.temp.length||1;
    drawTwinLine(twinVCCtx,twinBuffers.vib,'#a78bfa',vw,vh,n,5);
    drawTwinLine(twinVCCtx,twinBuffers.cur,'#34d399',vw,vh,n,4);
  }
}

/* ═══════════════════════════════════════════════════
   MOTOR ANATOMY SYSTEM  (from JARVIS, SteelGuard theme)
═══════════════════════════════════════════════════ */
const PART_METADATA=[
  {id:'housing',label:'Frame/Housing'},{id:'cooling-fins',label:'Cooling Fins'},
  {id:'stator-core',label:'Stator Core'},{id:'winding-a',label:'Phase A'},
  {id:'winding-b',label:'Phase B'},{id:'winding-c',label:'Phase C'},
  {id:'air-gap',label:'Air Gap'},{id:'rotor',label:'Rotor'},
  {id:'shaft',label:'Shaft'},{id:'front-bearing',label:'Front Bearing'},
  {id:'rear-bearing',label:'Rear Bearing'},{id:'terminal-box',label:'Terminal Box'},
];
const FAULT_ALERT_PARTS={
  bearing_wear:['front-bearing','rear-bearing','shaft','rotor'],
  overload:['winding-a','winding-b','winding-c','terminal-box','stator-core'],
  rotor_imbalance:['rotor','shaft','front-bearing','rear-bearing'],
  phase_loss:['winding-a','terminal-box','rotor'],
  cooling_failure:['cooling-fins','housing','winding-a','winding-b','winding-c'],
};
const SENSOR_ALERT_PARTS={
  temp:['winding-a','winding-b','winding-c','cooling-fins','stator-core'],
  vib:['front-bearing','rear-bearing','shaft','rotor'],
  cur:['winding-a','winding-b','winding-c','terminal-box'],
  rpm:['rotor','shaft'],
};
let anatomyAlertParts=new Set(),anatomyWarnParts=new Set(),anatomyAnimTime=0;

function computeAnatomyParts(r){
  const alert=new Set(),warn=new Set();
  if(faultType!=='none'&&FAULT_ALERT_PARTS[faultType]&&faultOnset>=0&&(twinStep-faultOnset)>5)
    FAULT_ALERT_PARTS[faultType].forEach(p=>alert.add(p));
  if(r){
    const aT=getAlarmT(),aV=getAlarmV();
    if(r.tempAlarm)SENSOR_ALERT_PARTS.temp.forEach(p=>alert.add(p));
    else if(r.temp>aT*0.78)SENSOR_ALERT_PARTS.temp.forEach(p=>warn.add(p));
    if(r.vibAlarm)SENSOR_ALERT_PARTS.vib.forEach(p=>alert.add(p));
    else if(r.vib>aV*0.55)SENSOR_ALERT_PARTS.vib.forEach(p=>warn.add(p));
    if(r.current>9)SENSOR_ALERT_PARTS.cur.forEach(p=>alert.add(p));
    else if(r.current>7)SENSOR_ALERT_PARTS.cur.forEach(p=>warn.add(p));
    if(r.rpm<1100)SENSOR_ALERT_PARTS.rpm.forEach(p=>alert.add(p));
    else if(r.rpm<1350)SENSOR_ALERT_PARTS.rpm.forEach(p=>warn.add(p));
    // Pressure fault → housing and cooling system parts
    if(r.presAlarm){['housing','cooling-fins','stator-core'].forEach(p=>alert.add(p));}
  }
  alert.forEach(p=>warn.delete(p));
  anatomyAlertParts=alert;anatomyWarnParts=warn;
}

function updateAnatomyChips(){
  PART_METADATA.forEach(pm=>{
    const chip=document.getElementById('chip-'+pm.id);
    if(!chip)return;
    chip.classList.remove('part-alert','part-warn');
    if(anatomyAlertParts.has(pm.id))chip.classList.add('part-alert');
    else if(anatomyWarnParts.has(pm.id))chip.classList.add('part-warn');
  });
}

function updateAnatomyBanners(r){
  const fb=document.getElementById('anatomy-fault-banner');
  const wb=document.getElementById('anatomy-warn-banner');
  const hasAlert=anatomyAlertParts.size>0;
  const hasWarn=!hasAlert&&anatomyWarnParts.size>0;
  fb?.classList.toggle('active',hasAlert);
  wb?.classList.toggle('active',hasWarn);
  if(hasAlert&&faultType!=='none'){const bt=document.getElementById('anatomy-banner-text');if(bt)bt.textContent=`FAULT: ${faultType.replace(/_/g,' ').toUpperCase()} — ${anatomyAlertParts.size} component(s) critical`;}
  if(hasWarn&&r){const wt=document.getElementById('anatomy-warn-text');if(wt)wt.textContent=`DEGRADED: ${anatomyWarnParts.size} component(s) approaching limits`;}
}

function buildPartsStatusGrid(){
  const grid=document.getElementById('parts-status-grid');if(!grid)return;
  grid.innerHTML='';
  PART_METADATA.forEach(pm=>{
    const chip=document.createElement('div');
    chip.className='part-chip-sg';chip.id='chip-'+pm.id;chip.title=pm.label;
    chip.innerHTML=`<div class="part-dot-sg"></div><div class="part-name-sg">${pm.label}</div>`;
    grid.appendChild(chip);
  });
}

// Anatomy drawing helpers
function partFill(id,n,a,w){if(anatomyAlertParts.has(id))return a||'rgba(248,113,113,0.5)';if(anatomyWarnParts.has(id))return w||'rgba(251,191,36,0.4)';return n;}
function partStroke(id,n){if(anatomyAlertParts.has(id))return '#f87171';if(anatomyWarnParts.has(id))return '#fbbf24';return n;}
function partGlow(ctx,id){if(anatomyAlertParts.has(id)){const p=0.5+0.5*Math.sin(anatomyAnimTime*5);ctx.shadowColor=`rgba(248,113,113,${0.6+0.4*p})`;ctx.shadowBlur=8+6*p;}else if(anatomyWarnParts.has(id)){ctx.shadowColor='rgba(251,191,36,0.5)';ctx.shadowBlur=6;}else{ctx.shadowColor='transparent';ctx.shadowBlur=0;}}
function drawArcSector(ctx,cx,cy,r1,r2,s,e){const sa=s*Math.PI/180,ea=e*Math.PI/180;ctx.beginPath();ctx.arc(cx,cy,r1,sa,ea,false);ctx.arc(cx,cy,r2,ea,sa,true);ctx.closePath();}
function drawAnLabel(ctx,text,x,y,col,size){ctx.save();ctx.font=`${size||9}px Montserrat,sans-serif`;ctx.fillStyle=col||'rgba(167,139,250,0.5)';ctx.textAlign='center';ctx.shadowBlur=0;ctx.fillText(text,x,y);ctx.restore();}
function drawLabelLine(ctx,x1,y1,x2,y2,label,alignLeft,alertPart){const col=alertPart&&anatomyAlertParts.has(alertPart)?'rgba(248,113,113,0.6)':alertPart&&anatomyWarnParts.has(alertPart)?'rgba(251,191,36,0.55)':'rgba(167,139,250,0.3)';ctx.save();ctx.strokeStyle=col;ctx.lineWidth=0.7;ctx.setLineDash([3,4]);ctx.beginPath();ctx.moveTo(x1,y1);ctx.lineTo(x2,y2);ctx.stroke();ctx.setLineDash([]);ctx.font='8px Montserrat,sans-serif';ctx.fillStyle=col;ctx.textAlign=alignLeft?'left':'right';ctx.fillText(label,alignLeft?x2+4:x2-4,y2+3);ctx.restore();}

function drawCrossSection(canvas){
  const W=canvas.width,H=canvas.height,ctx=canvas.getContext('2d');
  const cx=W/2,cy=H/2+10,S=Math.min(W,H)/420;
  ctx.clearRect(0,0,W,H);
  drawAnLabel(ctx,'END VIEW — CROSS SECTION',cx,14,'rgba(167,139,250,0.35)',8);
  ctx.save();partGlow(ctx,'housing');ctx.beginPath();ctx.arc(cx,cy,182*S,0,Math.PI*2);ctx.fillStyle=partFill('housing','#0a051a','rgba(248,113,113,0.18)','rgba(251,191,36,0.12)');ctx.strokeStyle=partStroke('housing','rgba(124,58,237,0.35)');ctx.lineWidth=1.5;ctx.fill();ctx.stroke();ctx.restore();
  ctx.save();const finAlert=anatomyAlertParts.has('cooling-fins'),finWarn=anatomyWarnParts.has('cooling-fins');if(finAlert){ctx.shadowColor='rgba(248,113,113,0.7)';ctx.shadowBlur=5+4*Math.sin(anatomyAnimTime*5);}else if(finWarn){ctx.shadowColor='rgba(251,191,36,0.5)';ctx.shadowBlur=4;}for(let i=0;i<16;i++){const ang=(i/16)*Math.PI*2,x1=cx+Math.cos(ang)*162*S,y1=cy+Math.sin(ang)*162*S,x2=cx+Math.cos(ang)*182*S,y2=cy+Math.sin(ang)*182*S;ctx.beginPath();ctx.moveTo(x1,y1);ctx.lineTo(x2,y2);ctx.strokeStyle=finAlert?'rgba(248,113,113,0.8)':finWarn?'rgba(251,191,36,0.7)':'rgba(124,58,237,0.45)';ctx.lineWidth=finAlert||finWarn?3:2;ctx.lineCap='round';ctx.stroke();}ctx.restore();
  ctx.save();partGlow(ctx,'stator-core');ctx.beginPath();ctx.arc(cx,cy,160*S,0,Math.PI*2,false);ctx.arc(cx,cy,108*S,0,Math.PI*2,true);ctx.fillStyle=partFill('stator-core','#100825','rgba(248,113,113,0.35)','rgba(251,191,36,0.25)');ctx.strokeStyle=partStroke('stator-core','rgba(124,58,237,0.4)');ctx.lineWidth=1;ctx.fill('evenodd');ctx.stroke();ctx.restore();
  ctx.save();ctx.globalAlpha=0.1;ctx.strokeStyle='#a78bfa';ctx.lineWidth=0.5;for(let i=0;i<20;i++){const r=(108+i*(160-108)/20)*S;ctx.beginPath();ctx.arc(cx,cy,r,0,Math.PI*2);ctx.stroke();}ctx.restore();
  const phaseMap=['winding-a','winding-c','winding-b','winding-a','winding-c','winding-b','winding-a','winding-c','winding-b','winding-a','winding-c','winding-b'];
  const phaseColors={'winding-a':'#f97316','winding-b':'#3b82f6','winding-c':'#22c55e'};
  for(let i=0;i<12;i++){const cDeg=-90+(i/12)*360,slotH=10.5,toothH=4,pid=phaseMap[i];ctx.save();drawArcSector(ctx,cx,cy,108*S,91*S,cDeg-toothH,cDeg+toothH);ctx.fillStyle='#0d0620';ctx.strokeStyle='rgba(124,58,237,0.3)';ctx.lineWidth=0.5;ctx.fill();ctx.stroke();ctx.restore();ctx.save();partGlow(ctx,pid);drawArcSector(ctx,cx,cy,107*S,92*S,cDeg+toothH,cDeg+slotH+toothH);ctx.fillStyle=anatomyAlertParts.has(pid)?'rgba(248,113,113,0.75)':anatomyWarnParts.has(pid)?'rgba(251,191,36,0.65)':phaseColors[pid]+'cc';ctx.strokeStyle=partStroke(pid,'rgba(255,255,255,0.07)');ctx.lineWidth=0.5;ctx.fill();ctx.stroke();ctx.restore();}
  ctx.save();partGlow(ctx,'air-gap');ctx.beginPath();ctx.arc(cx,cy,91*S,0,Math.PI*2,false);ctx.arc(cx,cy,87*S,0,Math.PI*2,true);ctx.fillStyle=partFill('air-gap','rgba(14,8,24,0.8)');ctx.fill('evenodd');ctx.restore();
  ctx.save();partGlow(ctx,'rotor');ctx.beginPath();ctx.arc(cx,cy,87*S,0,Math.PI*2);ctx.fillStyle=partFill('rotor','#0c0520','rgba(248,113,113,0.3)','rgba(251,191,36,0.2)');ctx.strokeStyle=partStroke('rotor','rgba(124,58,237,0.4)');ctx.lineWidth=1;ctx.fill();ctx.stroke();ctx.restore();
  for(let i=0;i<16;i++){const ang=(i/16)*Math.PI*2-Math.PI/2,bH=Math.PI/32;ctx.save();partGlow(ctx,'rotor');drawArcSector(ctx,cx,cy,81*S,62*S,(ang-bH)*180/Math.PI,(ang+bH)*180/Math.PI);ctx.fillStyle=anatomyAlertParts.has('rotor')?'rgba(248,113,113,0.5)':anatomyWarnParts.has('rotor')?'rgba(251,191,36,0.4)':'#120620';ctx.strokeStyle=partStroke('rotor','rgba(124,58,237,0.25)');ctx.lineWidth=0.5;ctx.fill();ctx.stroke();ctx.restore();}
  ctx.save();ctx.beginPath();ctx.arc(cx,cy,60*S,0,Math.PI*2);ctx.fillStyle=anatomyAlertParts.has('rotor')?'rgba(248,113,113,0.2)':anatomyWarnParts.has('rotor')?'rgba(251,191,36,0.15)':'#080315';ctx.fill();ctx.restore();
  ctx.save();partGlow(ctx,'front-bearing');ctx.beginPath();ctx.arc(cx,cy,34*S,0,Math.PI*2,false);ctx.arc(cx,cy,24*S,0,Math.PI*2,true);ctx.fillStyle=partFill('front-bearing','#14082c','rgba(248,113,113,0.55)','rgba(251,191,36,0.45)');ctx.strokeStyle=partStroke('front-bearing','rgba(167,139,250,0.55)');ctx.lineWidth=1;ctx.fill('evenodd');ctx.stroke();ctx.restore();
  for(let i=0;i<6;i++){const ang=(i/6)*Math.PI*2,bx=cx+Math.cos(ang)*29*S,by=cy+Math.sin(ang)*29*S;ctx.save();ctx.beginPath();ctx.arc(bx,by,3*S,0,Math.PI*2);ctx.fillStyle=anatomyAlertParts.has('front-bearing')?'rgba(248,113,113,0.8)':anatomyWarnParts.has('front-bearing')?'rgba(251,191,36,0.7)':'#2d1060';ctx.fill();ctx.restore();}
  ctx.save();partGlow(ctx,'shaft');ctx.beginPath();ctx.arc(cx,cy,22*S,0,Math.PI*2);ctx.fillStyle=partFill('shaft','#160830','rgba(248,113,113,0.6)','rgba(251,191,36,0.5)');ctx.strokeStyle=partStroke('shaft','rgba(167,139,250,0.5)');ctx.lineWidth=2;ctx.fill();ctx.stroke();ctx.restore();
  const LX=W-10;
  drawLabelLine(ctx,cx+164*S,cy-60*S,LX,cy-120*S,'HOUSING',true,'housing');
  drawLabelLine(ctx,cx+140*S,cy+100*S,LX,cy+100*S,'COOLING FINS',true,'cooling-fins');
  drawLabelLine(ctx,cx+115*S,cy-30*S,LX,cy-80*S,'STATOR',true,'stator-core');
  drawLabelLine(ctx,cx+100*S,cy+55*S,LX,cy+55*S,'WINDINGS',true,'winding-a');
  drawLabelLine(ctx,cx+88*S,cy+12*S,LX,cy+18*S,'AIR GAP',true,'air-gap');
  drawLabelLine(ctx,cx+60*S,cy-40*S,LX,cy-40*S,'ROTOR',true,'rotor');
  drawLabelLine(ctx,cx+35*S,cy+22*S,LX,cy+140*S,'BEARING',true,'front-bearing');
  drawLabelLine(ctx,cx+10*S,cy,LX,cy+170*S,'SHAFT',true,'shaft');
  const lcx=12,lcy=H-32;
  [['#f97316','A'],['#3b82f6','B'],['#22c55e','C']].forEach(([col,lbl],i)=>{ctx.save();ctx.fillStyle=col;ctx.globalAlpha=0.75;ctx.fillRect(lcx+i*50,lcy,8,8);ctx.globalAlpha=1;ctx.font='8px Montserrat,sans-serif';ctx.fillStyle='rgba(167,139,250,0.4)';ctx.textAlign='left';ctx.fillText('Phase '+lbl,lcx+i*50+11,lcy+7);ctx.restore();});
}

function drawSideView(canvas){
  const W=canvas.width,H=canvas.height,ctx=canvas.getContext('2d');
  ctx.clearRect(0,0,W,H);
  drawAnLabel(ctx,'LONGITUDINAL CUTAWAY — SIDE VIEW',W/2,13,'rgba(167,139,250,0.35)',8);
  const pad=28,hx0=pad,hx1=W-pad,hy0=28,hy1=H-22,hw=hx1-hx0,hh=hy1-hy0;
  const midY=hy0+hh/2,capW=hw*0.10,stX0=hx0+capW,stX1=hx1-capW;
  const rotH=hh*0.55,rotY0=midY-rotH/2,rotY1=midY+rotH/2;
  const brH=rotH*1.15,brY0=midY-brH/2;
  // Cooling fins
  ctx.save();const finC=anatomyAlertParts.has('cooling-fins')?'rgba(248,113,113,0.7)':anatomyWarnParts.has('cooling-fins')?'rgba(251,191,36,0.6)':'rgba(124,58,237,0.3)';if(anatomyAlertParts.has('cooling-fins')){ctx.shadowColor='rgba(248,113,113,0.6)';ctx.shadowBlur=4+3*Math.sin(anatomyAnimTime*5);}for(let i=0;i<14;i++){const fx=stX0+i*(stX1-stX0)/14+4;ctx.strokeStyle=finC;ctx.lineWidth=anatomyAlertParts.has('cooling-fins')||anatomyWarnParts.has('cooling-fins')?2:1;ctx.beginPath();ctx.moveTo(fx,hy0-8);ctx.lineTo(fx,hy0);ctx.stroke();ctx.beginPath();ctx.moveTo(fx,hy1);ctx.lineTo(fx,hy1+8);ctx.stroke();}ctx.restore();
  // Housing
  ctx.save();partGlow(ctx,'housing');const hg=ctx.createLinearGradient(hx0,hy0,hx0,hy1);if(anatomyAlertParts.has('housing')){hg.addColorStop(0,'rgba(248,113,113,0.25)');hg.addColorStop(1,'rgba(180,10,20,0.15)');}else if(anatomyWarnParts.has('housing')){hg.addColorStop(0,'rgba(251,191,36,0.2)');hg.addColorStop(1,'rgba(180,100,0,0.12)');}else{hg.addColorStop(0,'#100820');hg.addColorStop(0.5,'#0a0518');hg.addColorStop(1,'#100820');}ctx.fillStyle=hg;ctx.strokeStyle=partStroke('housing','rgba(124,58,237,0.4)');ctx.lineWidth=1.5;ctx.beginPath();ctx.rect(hx0,hy0,hw,hh);ctx.fill();ctx.stroke();ctx.restore();
  // End caps
  ['left','right'].forEach(side=>{const ex=side==='left'?hx0:hx1-capW;ctx.save();ctx.fillStyle='#140926';ctx.strokeStyle='rgba(124,58,237,0.35)';ctx.lineWidth=1;ctx.fillRect(ex,hy0,capW,hh);ctx.strokeRect(ex,hy0,capW,hh);ctx.restore();});
  // Stator
  ctx.save();partGlow(ctx,'stator-core');const sc=ctx.createLinearGradient(stX0,hy0,stX0,hy1);if(anatomyAlertParts.has('stator-core')){sc.addColorStop(0,'rgba(248,113,113,0.35)');sc.addColorStop(1,'rgba(200,10,20,0.2)');}else{sc.addColorStop(0,'#160b30');sc.addColorStop(1,'#0e0620');}ctx.fillStyle=sc;ctx.strokeStyle=partStroke('stator-core','rgba(124,58,237,0.3)');ctx.lineWidth=1;ctx.fillRect(stX0,hy0+4,stX1-stX0,hh-8);ctx.strokeRect(stX0,hy0+4,stX1-stX0,hh-8);ctx.globalAlpha=0.07;ctx.strokeStyle='#a78bfa';ctx.lineWidth=0.5;for(let i=1;i<20;i++){const lx=stX0+i*(stX1-stX0)/20;ctx.beginPath();ctx.moveTo(lx,hy0+4);ctx.lineTo(lx,hy1-4);ctx.stroke();}ctx.restore();
  // Winding coil ends
  ['a','b','c'].forEach((ph,pi)=>{const pid='winding-'+ph,cols=['#f97316','#3b82f6','#22c55e'],yO=(pi-1)*(hh*0.14);ctx.save();partGlow(ctx,pid);[stX0+8,stX1-8].forEach(rx=>{ctx.beginPath();ctx.ellipse(rx,midY+yO,8,hh*0.1,0,0,Math.PI*2);ctx.fillStyle=anatomyAlertParts.has(pid)?'rgba(248,113,113,0.7)':anatomyWarnParts.has(pid)?'rgba(251,191,36,0.6)':cols[pi]+'99';ctx.fill();});ctx.restore();});
  // Rotor
  ctx.save();partGlow(ctx,'rotor');const rg=ctx.createLinearGradient(stX0,rotY0,stX0,rotY1);if(anatomyAlertParts.has('rotor')){rg.addColorStop(0,'rgba(248,113,113,0.3)');rg.addColorStop(0.5,'rgba(180,10,20,0.18)');rg.addColorStop(1,'rgba(248,113,113,0.3)');}else{rg.addColorStop(0,'#1a0d3a');rg.addColorStop(0.5,'#0f0620');rg.addColorStop(1,'#1a0d3a');}ctx.fillStyle=rg;ctx.strokeStyle=partStroke('rotor','rgba(167,139,250,0.35)');ctx.lineWidth=1;ctx.fillRect(stX0,rotY0,stX1-stX0,rotH);ctx.strokeRect(stX0,rotY0,stX1-stX0,rotH);for(let i=0;i<16;i++){const bx=stX0+(i+0.5)*(stX1-stX0)/16;ctx.strokeStyle=anatomyAlertParts.has('rotor')?'rgba(248,113,113,0.3)':'rgba(124,58,237,0.2)';ctx.lineWidth=1.5;ctx.beginPath();ctx.moveTo(bx,rotY0+3);ctx.lineTo(bx,rotY1-3);ctx.stroke();}ctx.restore();
  // Shaft
  ctx.save();partGlow(ctx,'shaft');ctx.fillStyle=partFill('shaft','#1e1040','rgba(248,113,113,0.6)','rgba(251,191,36,0.5)');ctx.strokeStyle=partStroke('shaft','rgba(167,139,250,0.45)');ctx.lineWidth=1;ctx.fillRect(hx0-8,midY-3,hw+16,6);ctx.strokeRect(hx0-8,midY-3,hw+16,6);ctx.restore();
  // Bearings
  const fbX=hx0+capW*0.15,fbW=capW*0.7,rbX=hx1-capW*0.85,rbW=capW*0.7;
  [['front-bearing',fbX,fbW],['rear-bearing',rbX,rbW]].forEach(([id,bx,bw])=>{ctx.save();partGlow(ctx,id);ctx.fillStyle=partFill(id,'#1a0e38','rgba(248,113,113,0.5)','rgba(251,191,36,0.4)');ctx.strokeStyle=partStroke(id,'rgba(167,139,250,0.45)');ctx.lineWidth=1.5;ctx.fillRect(bx,brY0,bw,brH);ctx.strokeRect(bx,brY0,bw,brH);ctx.fillStyle=anatomyAlertParts.has(id)?'rgba(200,20,30,0.4)':'rgba(14,8,24,0.6)';ctx.fillRect(bx+3,midY-3,bw-6,6);ctx.restore();});
  // Terminal box
  ctx.save();partGlow(ctx,'terminal-box');const tbW=hw*0.16,tbH=hh*0.26,tbX=hx0+(hw-tbW)/2,tbY=hy0-tbH;ctx.fillStyle=partFill('terminal-box','#160b30','rgba(248,113,113,0.45)','rgba(251,191,36,0.35)');ctx.strokeStyle=partStroke('terminal-box','rgba(167,139,250,0.45)');ctx.lineWidth=1.5;ctx.fillRect(tbX,tbY,tbW,tbH+2);ctx.strokeRect(tbX,tbY,tbW,tbH+2);for(let i=0;i<3;i++){const tx=tbX+tbW*0.2+i*tbW*0.3;ctx.strokeStyle=anatomyAlertParts.has('terminal-box')?'rgba(248,113,113,0.7)':anatomyWarnParts.has('terminal-box')?'rgba(251,191,36,0.6)':['#f97316','#3b82f6','#22c55e'][i]+'99';ctx.lineWidth=1.5;ctx.beginPath();ctx.moveTo(tx,tbY+4);ctx.lineTo(tx,tbY+tbH-4);ctx.stroke();}ctx.restore();
  drawLabelLine(ctx,fbX+fbW/2,brY0,fbX+fbW/2,hy0-4,'FRONT BRG',false,'front-bearing');
  drawLabelLine(ctx,rbX+rbW/2,brY0,rbX+rbW/2,hy0-4,'REAR BRG',false,'rear-bearing');
  drawLabelLine(ctx,tbX+tbW/2,tbY,tbX+tbW/2,tbY-8,'TERMINAL',false,'terminal-box');
  drawLabelLine(ctx,stX0+16,rotY0,stX0-4,hy0+8,'ROTOR',false,'rotor');
  drawLabelLine(ctx,hx0-6,midY,hx0-18,midY,'SHAFT ►',false,'shaft');
  ctx.save();ctx.globalAlpha=0.2+0.12*Math.sin(anatomyAnimTime*2);ctx.strokeStyle='#a78bfa';ctx.lineWidth=1.5;const sax=stX0+(stX1-stX0)*0.5,say=rotY0-8,sar=12;ctx.beginPath();ctx.arc(sax,say,sar,-Math.PI*0.8,Math.PI*0.1,false);ctx.stroke();ctx.restore();
}

function resizeAnatomyCanvases(){
  const cc=document.getElementById('canvas-cross'),cs=document.getElementById('canvas-side');
  if(cc)cc.width=cc.offsetWidth||cc.parentElement?.offsetWidth||600;
  if(cs)cs.width=cs.offsetWidth||cs.parentElement?.offsetWidth||600;
  if(engine3d&&engine3d.resize)engine3d.resize();
}
let _anatLastT = 0;
function animateAnatomy(ts){
  const dtAnat = ts - _anatLastT;
  if(dtAnat >= 16){ // ~60fps cap
    _anatLastT = ts;
    anatomyAnimTime += 0.016;
    const cc=document.getElementById('canvas-cross'),cs=document.getElementById('canvas-side');
    if(cc&&cc.width>0)drawCrossSection(cc);
    if(cs&&cs.width>0)drawSideView(cs);
  }
  requestAnimationFrame(animateAnatomy);
}

/* ═══════════════════════════════════════════════════
   DAMAGE PINS OVERLAY
═══════════════════════════════════════════════════ */
const PIN_COORDS={
  cross:{'housing':{x:50,y:10},'stator-core':{x:50,y:20},'winding-a':{x:50,y:30},'rotor':{x:50,y:50},'front-bearing':{x:50,y:50},'shaft':{x:50,y:50},'cooling-fins':{x:90,y:20}},
  side:{'housing':{x:50,y:15},'stator-core':{x:45,y:30},'winding-a':{x:30,y:35},'terminal-box':{x:50,y:5},'rotor':{x:50,y:50},'shaft':{x:85,y:50},'front-bearing':{x:20,y:50},'rear-bearing':{x:80,y:50},'cooling-fins':{x:45,y:5}}
};
function updateDamagePins(){
  ['cross','side'].forEach(view=>{
    const c=document.getElementById(`canvas-${view}`),cont=document.getElementById(`damage-pins-${view}`);
    if(!c||!cont)return;
    cont.innerHTML='';
    const w=c.offsetWidth,h=c.offsetHeight;if(w===0||h===0)return;
    const drawn=new Set();
    const addPin=(id,isWarn)=>{
      if(drawn.has(id)||!PIN_COORDS[view][id])return;
      drawn.add(id);
      const pos=PIN_COORDS[view][id],px=(pos.x/100)*w,py=(pos.y/100)*h;
      const pin=document.createElement('div');pin.className='damage-pin';pin.style.left=px+'px';pin.style.top=py+'px';
      const pClass=isWarn?'warn':'';
      const label=PART_METADATA.find(p=>p.id===id)?.label||id.toUpperCase();
      pin.innerHTML=`<div class="damage-pin-ring ${pClass}"></div><div class="damage-pin-dot ${pClass}"></div><div class="damage-label ${pClass}">${label} [${isWarn?'WARN':'CRIT'}]</div>`;
      cont.appendChild(pin);
    };
    anatomyAlertParts.forEach(id=>addPin(id,false));
    anatomyWarnParts.forEach(id=>addPin(id,true));
    // Update badges (SteelGuard uses view-badge-sg class)
    const updateBadge=(bid,parts,labels)=>{
      const bd=document.getElementById(bid);if(!bd)return;
      const isAlert=parts.some(p=>anatomyAlertParts.has(p));
      const isWarn=!isAlert&&parts.some(p=>anatomyWarnParts.has(p));
      bd.className='view-badge-sg'+(isAlert?' alert':isWarn?' warn-badge':'');
      bd.textContent=labels[isAlert?0:isWarn?1:2];
    };
    if(view==='cross'){
      updateBadge('badge-cross-status',['housing','stator-core','rotor'],['STRUCTURAL COMPROMISE','STRUCTURAL STRESS','NOMINAL']);
      updateBadge('badge-cross-phase',['winding-a','winding-b','winding-c'],['PHASE FAULT','PHASE IMBALANCE','PHASE A/B/C: OK']);
      updateBadge('badge-cross-bearing',['front-bearing'],['BRG CRITICAL','BRG WEAR','BEARINGS: OK']);
    }else{
      updateBadge('badge-side-status',['terminal-box','housing'],['SYS FAIL','SYS DEGRADED','SYS NOMINAL']);
      updateBadge('badge-side-shaft',['shaft','rotor'],['SHAFT CRITICAL','SHAFT VIB','SHAFT: OK']);
      updateBadge('badge-side-thermal',['cooling-fins','stator-core'],['THERMAL RUNAWAY','ELEVATED TEMP','THERMAL: OK']);
    }
  });
}

/* ═══════════════════════════════════════════════════
   3D MOTOR ENGINE  (from JARVIS)
═══════════════════════════════════════════════════ */
const engine3d={
  canvas:null,ctx:null,w:0,h:0,
  pitch:0.3,yaw:0.5,dist:350,
  autoRotate:true,explode:0,wireframe:false,
  isDragging:false,lastX:0,lastY:0,parts:[],
  init(){
    this.canvas=document.getElementById('canvas-3d');if(!this.canvas)return;
    this.ctx=this.canvas.getContext('2d');this.resize();this.buildGeometry();
    const wrap=document.getElementById('motor3d-wrap');
    if(wrap){
      wrap.addEventListener('mousedown',e=>{this.isDragging=true;this.lastX=e.clientX;this.lastY=e.clientY;this.autoRotate=false;document.getElementById('btn3d-rotate')?.classList.remove('active');});
      window.addEventListener('mouseup',()=>this.isDragging=false);
      window.addEventListener('mousemove',e=>{if(!this.isDragging)return;this.yaw+=(e.clientX-this.lastX)*0.01;this.pitch+=(e.clientY-this.lastY)*0.01;this.pitch=Math.max(-Math.PI/2,Math.min(Math.PI/2,this.pitch));this.lastX=e.clientX;this.lastY=e.clientY;});
      wrap.addEventListener('wheel',e=>{e.preventDefault();this.dist+=e.deltaY*0.5;this.dist=Math.max(150,Math.min(600,this.dist));},{passive:false});
    }
    window.addEventListener('resize',()=>this.resize());
    this.renderLoop();
  },
  resize(){if(!this.canvas)return;this.w=this.canvas.width=this.canvas.offsetWidth;this.h=this.canvas.height=this.canvas.offsetHeight;},
  buildGeometry(){
    this.parts=[
      {id:'housing',type:'cylinder',r:80,l:200,z:0,col:'#0a0520',stroke:'rgba(124,58,237,0.4)',exZ:0},
      {id:'cooling-fins',type:'fins',r:80,l:180,z:0,col:'#12082e',stroke:'rgba(167,139,250,0.5)',exZ:0},
      {id:'rear-bearing',type:'cylinder',r:78,l:20,z:110,col:'#0e0626',stroke:'rgba(167,139,250,0.4)',exZ:40},
      {id:'front-bearing',type:'cylinder',r:78,l:20,z:-110,col:'#0e0626',stroke:'rgba(167,139,250,0.4)',exZ:-40},
      {id:'shaft',type:'cylinder',r:12,l:280,z:-20,col:'#160840',stroke:'rgba(167,139,250,0.6)',exZ:-140},
      {id:'rotor',type:'cylinder',r:45,l:140,z:0,col:'#120630',stroke:'rgba(124,58,237,0.5)',exZ:-100,hideOpx:true},
      {id:'stator-core',type:'cylinder-hollow',r:74,rIn:48,l:160,z:0,col:'#0f0528',stroke:'rgba(124,58,237,0.3)',exZ:0,hideOpx:true},
      {id:'terminal-box',type:'box',w:40,h:40,d:50,y:-80,z:0,col:'#130830',stroke:'rgba(167,139,250,0.5)',exZ:40},
    ];
  },
  project(x,y,z){
    const sY=Math.sin(this.yaw),cY=Math.cos(this.yaw);
    const x1=x*cY-z*sY,z1=z*cY+x*sY;
    const sX=Math.sin(this.pitch),cX=Math.cos(this.pitch);
    const y2=y*cX-z1*sX,z2=z1*cX+y*sX;
    const f=800/(800+z2+this.dist);
    return{x:x1*f+this.w/2,y:y2*f+this.h/2,s:f,z:z2};
  },
  renderLoop(ts){
    const dtR = (ts||0) - (this._lastRenderT||0);
    if(dtR >= 16){ this._lastRenderT = ts; if(this.autoRotate)this.yaw-=0.005; this.render(); }
    requestAnimationFrame(t=>this.renderLoop(t));
  },
  render(){
    if(!this.ctx)return;
    this.ctx.clearRect(0,0,this.w,this.h);
    const zIdx=this.parts.map((p,i)=>{
      const exAmt=this.explode/100,dz=p.z+p.exZ*exAmt;
      let pZ=dz*Math.cos(this.yaw)*Math.cos(this.pitch);
      if(p.type==='box')pZ+=p.y*Math.sin(this.pitch);
      let isCrit=false,isWarn=false;
      if(anatomyAlertParts&&anatomyAlertParts.has(p.id))isCrit=true;
      else if(anatomyWarnParts&&anatomyWarnParts.has(p.id))isWarn=true;
      let fill=p.col,stroke=p.stroke,gR=0,gCol='transparent';
      if(isCrit){stroke='rgba(248,113,113,0.8)';fill='rgba(150,10,30,0.4)';gR=15;gCol='rgba(248,113,113,0.6)';}
      else if(isWarn){stroke='rgba(251,191,36,0.6)';fill='rgba(100,50,0,0.4)';gR=8;gCol='rgba(251,191,36,0.4)';}
      if(p.hideOpx&&this.explode<20&&!this.wireframe)pZ=99999;
      let alpha=1;
      if((p.id==='housing'||p.id==='cooling-fins')&&this.explode>10&&!this.wireframe)alpha=Math.max(0.1,1-(this.explode-10)/30);
      return{i,pZ,dz,fill,stroke,gR,gCol,alpha,isCrit,isWarn};
    });
    zIdx.sort((a,b)=>b.pZ-a.pZ);
    zIdx.forEach(item=>{
      if(item.pZ>90000)return;
      const p=this.parts[item.i];
      this.ctx.save();this.ctx.globalAlpha=item.alpha;
      if(this.wireframe){this.ctx.fillStyle='transparent';if(item.alpha<1)this.ctx.globalAlpha=0.4;}
      else{this.ctx.fillStyle=item.fill;}
      this.ctx.strokeStyle=item.stroke;this.ctx.lineWidth=this.wireframe?1:1.5;
      if(item.gR>0){this.ctx.shadowColor=item.gCol;this.ctx.shadowBlur=item.gR;}
      if(p.type.includes('cylinder')||p.type==='fins'){
        const p1=this.project(0,0,item.dz-p.l/2),p2=this.project(0,0,item.dz+p.l/2);
        const dx=p2.x-p1.x,dy=p2.y-p1.y,ang=Math.atan2(dy,dx),r1=p.r*p1.s,r2=p.r*p2.s;
        this.ctx.beginPath();
        this.ctx.moveTo(p1.x+Math.cos(ang+Math.PI/2)*r1,p1.y+Math.sin(ang+Math.PI/2)*r1);
        this.ctx.lineTo(p2.x+Math.cos(ang+Math.PI/2)*r2,p2.y+Math.sin(ang+Math.PI/2)*r2);
        this.ctx.arc(p2.x,p2.y,r2,ang+Math.PI/2,ang-Math.PI/2,true);
        this.ctx.lineTo(p1.x+Math.cos(ang-Math.PI/2)*r1,p1.y+Math.sin(ang-Math.PI/2)*r1);
        this.ctx.arc(p1.x,p1.y,r1,ang-Math.PI/2,ang+Math.PI/2,false);
        this.ctx.fill();this.ctx.stroke();
        if(p.type==='fins'){this.ctx.save();this.ctx.strokeStyle=this.wireframe?'rgba(167,139,250,0.1)':'rgba(0,0,0,0.6)';this.ctx.lineWidth=1;for(let i=0;i<12;i++){const fa=i*Math.PI/6-this.pitch,x1b=p1.x+Math.cos(ang+Math.PI/2)*r1*Math.sin(fa),y1b=p1.y+Math.sin(ang+Math.PI/2)*r1*Math.sin(fa)+Math.cos(fa)*r1*0.3,x2b=p2.x+Math.cos(ang+Math.PI/2)*r2*Math.sin(fa),y2b=p2.y+Math.sin(ang+Math.PI/2)*r2*Math.sin(fa)+Math.cos(fa)*r2*0.3;if(Math.cos(fa)>-0.2){this.ctx.beginPath();this.ctx.moveTo(x1b,y1b);this.ctx.lineTo(x2b,y2b);this.ctx.stroke();}}this.ctx.restore();}
        const frontFace=item.dz<0||Math.abs(this.yaw)>Math.PI/2,cP=frontFace?p1:p2,cR=frontFace?r1:r2;
        this.ctx.beginPath();this.ctx.arc(cP.x,cP.y,cR,0,Math.PI*2);this.ctx.fill();this.ctx.stroke();
        if(p.type==='cylinder-hollow'){const ir=p.rIn*cP.s;this.ctx.fillStyle='#06020f';this.ctx.beginPath();this.ctx.arc(cP.x,cP.y,ir,0,Math.PI*2);this.ctx.fill();this.ctx.stroke();}
      }else if(p.type==='box'){
        const bp=this.project(0,p.y,item.dz),bw=p.w*bp.s,bh=p.h*bp.s;
        this.ctx.fillRect(bp.x-bw/2,bp.y-bh/2,bw,bh);this.ctx.strokeRect(bp.x-bw/2,bp.y-bh/2,bw,bh);
      }
      this.ctx.restore();
    });
  }
};
function toggle3DRotate(btn){engine3d.autoRotate=!engine3d.autoRotate;btn.classList.toggle('active',engine3d.autoRotate);}
function toggle3DExplode(btn){const bar=document.getElementById('explode-bar-wrap');const active=btn.classList.toggle('active');bar.style.display=active?'flex':'none';if(!active){document.getElementById('explode-slider').value=0;setExplode(0);}else{document.getElementById('explode-slider').value=60;setExplode(60);}}
function toggle3DWire(btn){engine3d.wireframe=!engine3d.wireframe;btn.classList.toggle('active',engine3d.wireframe);}
function reset3DView(){engine3d.pitch=0.3;engine3d.yaw=0.5;engine3d.dist=350;engine3d.explode=0;engine3d.autoRotate=true;engine3d.wireframe=false;document.getElementById('btn3d-rotate')?.classList.add('active');document.getElementById('btn3d-explode')?.classList.remove('active');document.getElementById('btn3d-wire')?.classList.remove('active');document.getElementById('explode-bar-wrap').style.display='none';document.getElementById('explode-slider').value=0;}
function setExplode(val){engine3d.explode=parseFloat(val);}

/* ═══════════════════════════════════════════════════
   FAULT INJECTION — MULTI-PARAMETER BUFFER ENGINE
═══════════════════════════════════════════════════ */
let customInjActive = false;
const INJ_BUF_SIZE = 24;
// Each channel holds a 24-sample noise buffer and a cycling index
const injBuffers = {
  temp: { buf: [], idx: 0, active: false },
  cur:  { buf: [], idx: 0, active: false },
  pres: { buf: [], idx: 0, active: false },
  vib:  { buf: [], idx: 0, active: false },
};

// Build a 24-sample noise buffer around a target value ±3% jitter
// Tight band keeps displayed values very close to the user-specified target
function buildInjBuf(target) {
  const lo = target * 0.97, hi = target * 1.03;
  return Array.from({ length: INJ_BUF_SIZE }, () =>
    +(lo + Math.random() * (hi - lo)).toFixed(3)
  );
}

// Returns next buffered value for a channel (cycling), or null if inactive
function getInjVal(key) {
  const ch = injBuffers[key];
  if (!ch || !ch.active || ch.buf.length === 0) return null;
  const v = ch.buf[ch.idx % ch.buf.length];
  ch.idx = (ch.idx + 1) % ch.buf.length;
  return v;
}

// Threshold helpers
function getThreshTemp()  { return parseFloat(document.getElementById('cfg-alarm-temp')?.value) || 80; }
function getThreshCur()   { return parseFloat(document.getElementById('cfg-alarm-cur')?.value)  || 10; }
function getThreshPres()  { return parseFloat(document.getElementById('cfg-alarm-pres')?.value) || 1013; }
function getThreshVib()   { return parseFloat(document.getElementById('cfg-alarm-vib')?.value)  || 1.5; }

// Fired on every slider move — updates labels, status badges, preview rows
function updateInjPreview() {
  const params = [
    {
      key: 'temp', pctId: 'inj-temp-pct', dispId: 'inj-temp-pct-disp',
      statusId: 'inj-temp-status', previewId: 'inj-temp-preview', refId: 'inj-temp-ref',
      rangeId: 'prev-temp-range', badgeId: 'prev-temp-badge', rowId: 'inj-row-temp',
      thresh: getThreshTemp(), unit: '°C', label: 'Temperature',
      unitFmt: v => v.toFixed(1) + '°C',
    },
    {
      key: 'cur', pctId: 'inj-cur-pct', dispId: 'inj-cur-pct-disp',
      statusId: 'inj-cur-status', previewId: 'inj-cur-preview', refId: 'inj-cur-ref',
      rangeId: 'prev-cur-range', badgeId: 'prev-cur-badge', rowId: 'inj-row-cur',
      thresh: getThreshCur(), unit: 'A', label: 'Current',
      unitFmt: v => v.toFixed(2) + ' A',
    },
    {
      key: 'pres', pctId: 'inj-pres-pct', dispId: 'inj-pres-pct-disp',
      statusId: 'inj-pres-status', previewId: 'inj-pres-preview', refId: 'inj-pres-ref',
      rangeId: 'prev-pres-range', badgeId: 'prev-pres-badge', rowId: 'inj-row-pres',
      thresh: getThreshPres(), unit: 'hPa', label: 'Pressure',
      unitFmt: v => Math.round(v) + ' hPa',
    },
    {
      key: 'vib', pctId: 'inj-vib-pct', dispId: 'inj-vib-pct-disp',
      statusId: 'inj-vib-status', previewId: 'inj-vib-preview', refId: 'inj-vib-ref',
      rangeId: 'prev-vib-range', badgeId: 'prev-vib-badge', rowId: 'inj-row-vib',
      thresh: getThreshVib(), unit: 'g', label: 'Vibrational Imbalance',
      unitFmt: v => v.toFixed(3) + ' g',
    },
  ];

  params.forEach(p => {
    const slider = document.getElementById(p.pctId);
    if (!slider) return;
    const pct = parseFloat(slider.value) || 0;
    const target = (pct / 100) * p.thresh;
    const lo = target * 0.97, hi = target * 1.03;
    const isActive = pct > 0;
    const isOver = pct >= 100;
    const isWarn = pct >= 70 && pct < 100;

    // Update threshold reference label
    const refEl = document.getElementById(p.refId);
    if (refEl) {
      const label = p.key === 'rpm' ? 'Nominal' : 'Threshold';
      refEl.textContent = `${label}: ${p.unitFmt ? p.unitFmt(p.thresh) : p.thresh + ' ' + p.unit}`;
    }

    // Slider display label
    const dispEl = document.getElementById(p.dispId);
    if (dispEl) dispEl.textContent = isActive ? pct + '%' : 'OFF';

    // Status badge on slider row
    const statusEl = document.getElementById(p.statusId);
    if (statusEl) {
      if (!isActive) {
        statusEl.textContent = 'OFF';
        statusEl.style.cssText = 'color:var(--muted);border-color:rgba(167,139,250,0.15);background:rgba(255,255,255,0.04);';
      } else if (isOver) {
        statusEl.textContent = '⚠ OVER';
        statusEl.style.cssText = 'color:var(--red);border-color:rgba(248,113,113,0.5);background:rgba(248,113,113,0.08);';
      } else if (isWarn) {
        statusEl.textContent = '▲ WARN';
        statusEl.style.cssText = 'color:var(--yellow);border-color:rgba(251,191,36,0.5);background:rgba(251,191,36,0.06);';
      } else {
        statusEl.textContent = '● ACTIVE';
        statusEl.style.cssText = 'color:var(--green);border-color:rgba(52,211,153,0.4);background:rgba(52,211,153,0.08);';
      }
    }

    // Preview text under slider
    const prevEl = document.getElementById(p.previewId);
    if (prevEl) {
      if (!isActive) {
        prevEl.textContent = `Not injecting — motor simulation uses natural ${p.label.toLowerCase()} model`;
        prevEl.style.color = 'var(--muted)';
      } else {
        const loFmt = p.unitFmt(lo), hiFmt = p.unitFmt(hi), tFmt = p.unitFmt(target);
        prevEl.textContent = `Injecting ${pct}% of threshold (${tFmt}) · 24-sample buffer stays within ±3% of target (${loFmt} → ${hiFmt})`;
        prevEl.style.color = isOver ? 'var(--red)' : isWarn ? 'var(--yellow)' : 'var(--lavender)';
      }
    }

    // Row highlight
    const rowEl = document.getElementById(p.rowId);
    if (rowEl) {
      rowEl.style.borderColor = !isActive ? '' : isOver ? 'rgba(248,113,113,0.4)' : isWarn ? 'rgba(251,191,36,0.35)' : 'rgba(52,211,153,0.3)';
    }

    // Preview panel (right card)
    const rangeEl = document.getElementById(p.rangeId);
    if (rangeEl) {
      rangeEl.textContent = isActive
        ? `${p.unitFmt(lo)} → ${p.unitFmt(hi)}  (target: ${p.unitFmt(target)})`
        : '— not active';
    }
    const badgeEl = document.getElementById(p.badgeId);
    if (badgeEl) {
      if (!isActive) {
        badgeEl.textContent = 'OFF';
        badgeEl.style.cssText = 'color:var(--muted);border-color:rgba(167,139,250,0.15);background:rgba(255,255,255,0.04);';
      } else if (isOver) {
        badgeEl.textContent = '⚠ OVER';
        badgeEl.style.cssText = 'color:var(--red);border-color:rgba(248,113,113,0.5);background:rgba(248,113,113,0.08);';
      } else {
        badgeEl.textContent = pct + '%';
        badgeEl.style.cssText = isWarn
          ? 'color:var(--yellow);border-color:rgba(251,191,36,0.45);background:rgba(251,191,36,0.06);'
          : 'color:var(--green);border-color:rgba(52,211,153,0.4);background:rgba(52,211,153,0.08);';
      }
    }
  });
  // Keep RUL page in sync with injection sliders
  updateRULPage();
}

// Called when "Inject All Active Parameters" is clicked
function injectCustomParams() {
  const configs = [
    { key: 'temp', pctId: 'inj-temp-pct', thresh: getThreshTemp() },
    { key: 'cur',  pctId: 'inj-cur-pct',  thresh: getThreshCur()  },
    { key: 'pres', pctId: 'inj-pres-pct', thresh: getThreshPres() },
    { key: 'vib',  pctId: 'inj-vib-pct',  thresh: getThreshVib()  },
  ];

  let activeCount = 0;
  const activeLabels = [];

  configs.forEach(cfg => {
    const slider = document.getElementById(cfg.pctId);
    const pct = parseFloat(slider?.value) || 0;
    const ch = injBuffers[cfg.key];
    if (pct > 0) {
      const target = (pct / 100) * cfg.thresh;
      ch.buf = buildInjBuf(target);
      ch.idx = 0;
      ch.active = true;
      activeCount++;
      activeLabels.push(cfg.key.toUpperCase() + '@' + pct + '%');
    } else {
      ch.buf = [];
      ch.idx = 0;
      ch.active = false;
    }
  });

  customInjActive = activeCount > 0;

  // Update the status bar
  const afd = document.getElementById('active-fault-display');
  if (afd) afd.textContent = activeCount > 0 ? activeLabels.join(' · ') : 'NONE';
  const afs = document.getElementById('active-fault-since');
  if (afs) afs.textContent = activeCount > 0 ? new Date().toLocaleTimeString() : '—';

  if (activeCount > 0) {
    twinMode = 'fault';
    faultType = 'none';
    addLog(`⚡ Fault injected — ${activeCount} channel(s): ${activeLabels.join(', ')}`,'crit');
    // Clear chart history so old furnace-scale data doesn't mix with injected motor values
    clearChartHistoryForInjection();
    // Switch to Motor Anatomy to observe
    const anEl = document.querySelector('.nav-item[onclick*="anatomy"]');
    goPage('anatomy', anEl);
  }
}

/* ═══════════════════════════════════════════════════
   MAIN TWIN TICK + CONTROLS
   (twinTick and resetSim defined after updateAllTabsFromTwin below)
═══════════════════════════════════════════════════ */

function setMode(m,evt){
  twinMode=m;
  if(m==='normal'){
    faultType='none';faultOnset=-1;faultSeverity=0;
    resetAllTabsToBaseline();
  } else {
    // Clear stale furnace-scale chart data before injection takes over
    clearChartHistoryForInjection();
  }
  document.querySelectorAll('.twin-btn').forEach(b=>b.classList.remove('active'));
  if(evt&&evt.target)evt.target.classList.add('active');
  const sl=document.getElementById('sim-mode-label');
  if(sl)sl.textContent='MODE: '+m.toUpperCase()+(faultType!=='none'?' · '+faultType.replace(/_/g,' ').toUpperCase():'');
  // Immediately propagate non-normal state to all tabs
  if(m!=='normal'){const r=getTwinReading();twinStep--;updateAllTabsFromTwin(r);}
}

function injectFaultFromTab(){
  const sel=document.getElementById('fault-select-main')?.value;
  if(!sel||sel==='none')return;
  faultType=sel;
  faultSeverity=parseFloat(document.getElementById('severity-slider')?.value)||0.9;
  faultOnset=twinStep;twinMode='degrading';
  document.querySelectorAll('.twin-btn').forEach(b=>b.classList.remove('active'));
  document.querySelector('.twin-btn.warn-btn')?.classList.add('active');
  // Navigate to anatomy page
  const anEl=document.querySelector('.nav-item[onclick*="anatomy"]');
  goPage('anatomy',anEl);
}

function updateTickInterval(val){
  tickInterval=parseInt(val);
  const cv=document.getElementById('cfg-tick-val');if(cv)cv.textContent=val+'ms';
  startTicker();
}

function updateFaultPreview(){
  const sel=document.getElementById('fault-select-main')?.value;
  const desc=document.getElementById('fault-description');
  const eff=faultEffects[sel];
  if(!eff||sel==='none'){
    if(desc)desc.textContent='Select a fault type to preview expected sensor responses.';
    ['fstat-temp','fstat-vib','fstat-rpm','fstat-cur'].forEach(id=>{const el=document.getElementById(id);if(el)el.textContent='—';});
    return;
  }
  if(desc)desc.textContent=faultDescs[sel]||'';
  const ft=document.getElementById('fstat-temp');if(ft)ft.textContent='+'+eff.temp+'°C';
  const fv=document.getElementById('fstat-vib');if(fv)fv.textContent=eff.vibMul+'x';
  const fr=document.getElementById('fstat-rpm');if(fr)fr.textContent=eff.rpm+' RPM';
  const fc=document.getElementById('fstat-cur');if(fc)fc.textContent='+'+eff.cur+' A';
}

function startTicker(){
  if(tickTimer)clearInterval(tickTimer);
  tickTimer=setInterval(twinTick,tickInterval);
}

function resizeGaugeCanvases(){
  ['gauge-temp','gauge-vib','gauge-cur',
   'ov-gauge-temp','ov-gauge-vib','ov-gauge-cur','ov-gauge-fault','ov-gauge-pres'].forEach(id=>{
    const c=document.getElementById(id);
    if(c)c.width=c.offsetWidth||c.parentElement?.offsetWidth||200;
  });
}
window.addEventListener('resize',()=>{resizeGaugeCanvases();resizeTwinChartCanvases();drawTwinChart();resizeOvGauges();});
function resizeOvGauges(){
  ['ov-gauge-temp','ov-gauge-vib','ov-gauge-cur','ov-gauge-fault','ov-gauge-pres'].forEach(id=>{
    const c=document.getElementById(id);
    if(!c)return;
    const w=Math.round(c.getBoundingClientRect().width||c.parentElement?.getBoundingClientRect().width||200);
    if(w>10)c.width=w;
  });
}
function drawOvGauges(temp,vib,cur,fp,pres,rpm){
  pres = (pres===undefined||pres===null) ? 1013 : pres;
  rpm  = (rpm===undefined||rpm===null)   ? 1500 : rpm;
  const setOvCard=(id,alarm,warn)=>{const el=document.getElementById(id);if(!el)return;el.classList.toggle('alarm',alarm);el.classList.toggle('warning',warn&&!alarm);};
  // When injection/fault is active, use motor-scale so gauges show EXACTLY what is injected
  const injMode=typeof customInjActive!=='undefined'&&(customInjActive||(typeof twinMode!=='undefined'&&twinMode!=='normal'));
  if(injMode){
    const aT=typeof getAlarmT==='function'?getAlarmT():80;
    const aV=typeof getAlarmV==='function'?getAlarmV():1.5;
    const aC=typeof getAlarmCur==='function'?getAlarmCur():10;
    const aP=typeof getThreshPres==='function'?getThreshPres():1013;
    const nomRpm=typeof getThreshRpm==='function'?getThreshRpm():1500;
    // Max = 2.5× threshold or current value + 20%, whichever is larger — keeps needle readable
    const tMax=Math.max(aT*2.5, temp*1.25, aT+5);
    const vMax=Math.max(aV*3,   vib*1.25,  aV+0.5);
    const cMax=Math.max(aC*2.5, cur*1.25,  aC+2);
    const pMax=Math.max(aP*2,   pres*1.25, aP+200);
    const rMax=Math.max(nomRpm*2, rpm*1.25, nomRpm+500);
    drawGauge('ov-gauge-temp',{value:temp,max:tMax,warn:aT*0.8,alarm:aT,color:'#f87171',label:'Int. Temp',unit:'°C'});
    drawGauge('ov-gauge-cur', {value:cur, max:cMax,warn:aC*0.75,alarm:aC, color:'#fbbf24',label:'Int. Current',  unit:'A'});
    drawGauge('ov-gauge-pres',{value:pres,max:pMax,warn:aP*0.9, alarm:aP, color:'#22d3ee',label:'Int. Pressure',unit:'hPa'});
    drawGauge('ov-gauge-vib', {value:vib, max:vMax,warn:aV*0.7, alarm:aV, color:'#a78bfa',label:'Vib. Imbalance', unit:'g'});
    drawGauge('ov-gauge-fault',{value:fp, max:100, warn:40,     alarm:70,  color:'#e879f9',label:'Fault Prob', unit:'%'});
    setOvCard('ov-card-temp', temp>aT,    temp>aT*0.8);
    setOvCard('ov-card-cur',  cur>aC,     cur>aC*0.75);
    setOvCard('ov-card-pres', pres>aP,    pres>aP*0.9);
    setOvCard('ov-card-vib',  vib>aV,     vib>aV*0.7);
    setOvCard('ov-card-fault',fp>70,      fp>40);
  } else {
    // Normal mode: furnace-scale
    drawGauge('ov-gauge-temp',{value:temp,max:1100,warn:880,alarm:1000,color:'#f87171',label:'Furnace Temp',unit:'°C'});
    drawGauge('ov-gauge-cur', {value:cur, max:35,  warn:25,  alarm:31,  color:'#fbbf24',label:'Motor Current',unit:'A'});
    drawGauge('ov-gauge-pres',{value:pres,max:1200,warn:1050,alarm:1100,color:'#22d3ee',label:'Int. Pressure',unit:'hPa'});
    drawGauge('ov-gauge-vib', {value:vib, max:50,  warn:30,  alarm:45,  color:'#a78bfa',label:'Vibration',   unit:'m/s²'});
    drawGauge('ov-gauge-fault',{value:fp, max:100, warn:40,  alarm:70,  color:'#e879f9',label:'Fault Prob',  unit:'%'});
    setOvCard('ov-card-temp', temp>1000, temp>880);
    setOvCard('ov-card-cur',  cur>31,   cur>25);
    setOvCard('ov-card-pres', pres>1100,pres>1050);
    setOvCard('ov-card-vib',  vib>4.5,  vib>3);
    setOvCard('ov-card-fault',fp>70,    fp>40);
  }
}

/* ═══════════════════════════════════════════════════
   LIVE SIMULATION  (original website CSV tick)
═══════════════════════════════════════════════════ */
let reads=0,critCnt=0,warnCnt=0,anomalyCnt=0;
const t0=Date.now();
let alertLog=[
  {time:'00:00',msg:'✅ System initialized — All 6 sensors online',cls:'ok'},
  {time:'00:10',msg:'✅ Baseline calibration complete',cls:'ok'},
];
function ts(){return new Date().toLocaleTimeString('en-IN',{hour:'2-digit',minute:'2-digit',second:'2-digit'});}
function pushC(chart,val,di=0,max=60){chart.data.datasets[di].data.push(val);chart.data.labels.push('');if(chart.data.datasets[di].data.length>max){chart.data.datasets[di].data.shift();chart.data.labels.shift();}}
function addLog(msg,cls,tag){alertLog.unshift({time:ts(),msg,cls,tag:tag||null});if(alertLog.length>60)alertLog.pop();renderFeed();if(cls==='crit'){critCnt++;const ce=document.getElementById('a-crit');if(ce)ce.textContent=critCnt;}if(cls==='warn'){warnCnt++;const we=document.getElementById('a-warn');if(we)we.textContent=warnCnt;}const te=document.getElementById('a-total');if(te)te.textContent=alertLog.length;const badge=document.getElementById('alertBadge');const tot=critCnt+warnCnt;if(badge){badge.textContent=tot;badge.classList.toggle('show',tot>0);badge.style.background=critCnt?'var(--red)':'var(--yellow)';}}
function renderFeed(){
  const af=document.getElementById('alertFeed');
  if(!af)return;
  af.innerHTML=alertLog.slice(0,25).map(a=>{
    const tagCls=a.cls==='crit'?'alert-tag-crit':a.cls==='warn'?'alert-tag-warn':a.cls==='ok'?'alert-tag-ok':'alert-tag-info';
    const tagTxt=a.tag||(a.cls==='crit'?'FAULT':a.cls==='warn'?'WARN':a.cls==='ok'?'OK':'INFO');
    return `<div class="alert-row ${a.cls}"><span class="at">${a.time}</span><span class="${tagCls}">${tagTxt}</span><span style="font-size:0.68rem;color:${a.cls==='crit'?'rgba(248,113,113,0.9)':a.cls==='warn'?'rgba(251,191,36,0.9)':a.cls==='ok'?'rgba(52,211,153,0.85)':'rgba(167,139,250,0.8)'};">${a.msg}</span></div>`;
  }).join('');
}
function setKPI(cardId,valId,barId,statusId,val,max,dec){
  if(document.getElementById(valId))document.getElementById(valId).textContent=val.toFixed(dec);
  const pct=Math.min((val/max)*100,100);
  const bar=document.getElementById(barId);const card=document.getElementById(cardId);
  if(bar)bar.style.width=pct+'%';
  const sts=document.getElementById(statusId);
  if(pct>90){if(card)card.className='kpi crit';if(sts){sts.textContent='● Critical';sts.style.color='var(--red)';}}
  else if(pct>70){if(card)card.className='kpi warn';if(sts){sts.textContent='● Warning';sts.style.color='var(--yellow)';}}
  else{if(card)card.className='kpi';if(sts){sts.textContent='● Normal';sts.style.color='var(--green)';}}
}
function updateGauge(g,val,color){g.data.datasets[0].data=[val,100-val];g.data.datasets[0].backgroundColor[0]=color;g.update();}

async function liveTick(){
  reads++;
  // Always update uptime counter
  const el=Math.floor((Date.now()-t0)/1000);
  const mm=String(Math.floor(el/60)).padStart(2,'0'),ss=String(el%60).padStart(2,'0');
  const sup=document.getElementById('sys-up');if(sup)sup.textContent=`${mm}:${ss}`;
  const srd=document.getElementById('sys-rd');if(srd)srd.textContent=reads.toLocaleString();
  // Yield to injection engine when active — it drives all chart updates
  if(customInjActive||twinMode!=='normal')return;
  try{
    const response=await fetch('machine_data.csv');
    const csvText=await response.text();
    const rows=csvText.trim().split('\n');
    const lastRow=rows[rows.length-1].split(',');
    if(lastRow.length>=9&&lastRow[0]!=='Timestamp'){
      let amb=parseFloat(lastRow[1]);
      let gas=parseFloat(lastRow[3]);
      let vib=parseFloat(lastRow[4]);
      let temp=parseFloat(lastRow[5]);
      let cur=parseFloat(lastRow[6]);
      let pres=parseFloat(lastRow[7]);
      let statusText=lastRow[8];
      let isAn=statusText.includes('FAULT');
      let fp=isAn?95:5;
      if(isAn&&reads%3===0)addLog(`Multi-sensor anomaly detected — VIB:${vib.toFixed(2)} m/s² | CURR:${cur.toFixed(1)}A | TEMP:${temp.toFixed(1)}°C. Cross-check motor anatomy for affected components.`,'crit','SENSOR');
      setKPI('kpi-temp','ov-temp','bar-temp','ov-temp-s',temp,1100,0);
      setKPI('kpi-vib','ov-vib','bar-vib','ov-vib-s',vib,50,2);
      setKPI('kpi-cur','ov-cur','bar-cur','ov-cur-s',cur,35,1);
      setKPI('kpi-fault','ov-fault','bar-fault','ov-fault-s',fp,100,1);
      drawOvGauges(temp,vib,cur,fp,pres,0);
      const sv=(id,bid,v,max,d)=>{const e=document.getElementById(id);if(e)e.textContent=v.toFixed(d);const b=document.getElementById(bid);if(b)b.style.width=Math.min((v/max)*100,100)+'%';};
      sv('s-temp','sb-temp',temp,1100,0);sv('s-amb','sb-amb',amb,60,1);
      sv('s-vib','sb-vib',vib,50,2);sv('s-cur','sb-cur',cur,35,1);
      sv('s-pres','sb-pres',pres,1200,0);
      const st2=document.getElementById('mainStatus');if(isAn){st2.className='status-pill s-critical';st2.textContent='🔴 CRITICAL FAULT';}else{st2.className='status-pill s-normal';st2.textContent='✅ ALL NORMAL';}
      pushCFix(ovLine,temp,0);pushCFix(ovLine,+(vib*VIB_DISPLAY_SCALE).toFixed(1),1);ovLine.update('none');
      pushCFix(ovArea,fp,0);ovArea.update('none');
      pushCFix(sTempLine,temp,0);pushCFix(sTempLine,amb,1);sTempLine.update('none');
      pushCFix(sCurStep,cur,0);sCurStep.update('none');
      const aok=document.getElementById('a-ok');if(aok)aok.textContent=Math.max(0,reads-anomalyCnt);
      document.getElementById('lastSync').textContent=new Date().toLocaleTimeString();
    }
  }catch(err){console.log('Waiting for simulator data...',err);}
}

/* ═══════════════════════════════════════════════════
   VIB DISPLAY SCALE (defined before chart inits used it)
═══════════════════════════════════════════════════ */
// VIB_DISPLAY_SCALE is declared near chart inits above (= 3)
// It multiplies motor vib (m/s²) so it co-renders alongside furnace temp on ovLine

/* ═══════════════════════════════════════════════════
   FAULT INJECTION → ALL-TAB PROPAGATION
   Called from twinTick when injection is active.
   Maps motor simulator readings → furnace-equivalent
   display values and updates every tab's charts/KPIs.
═══════════════════════════════════════════════════ */
function getAlarmCur(){return parseFloat(document.getElementById('cfg-alarm-cur')?.value)||10;}

function updateAllTabsFromTwin(r){
  // Cache reading so Overview tab can redraw with correct values on tab switch
  lastTwinReading = r;
  // ── DIRECT pass-through — no furnace conversion ──
  // Every gauge, chart and KPI shows the EXACT motor values being injected.
  // The gauge scales are adjusted by drawOvGauges() based on configured thresholds.
  const aT=getAlarmT();
  const aV=getAlarmV();
  const aC=getAlarmCur();
  const nomRpm=1500;
  const aP=getThreshPres();

  const fTemp = r.temp;      // °C  — exactly what injection tab shows
  const fVib  = r.vib;       // g   — exactly what injection tab shows
  const fCur  = r.current;   // A   — exactly what injection tab shows
  const fPres = r.pressure;  // hPa
  const fRpm  = r.rpm;       // RPM
  const fAmb  = Math.max(20, Math.min(60, 30 + (r.temp - 45) * 0.2));

  // Fault probability: fraction of alarm thresholds exceeded
  const isAn =r.anomaly_hint==='anomaly';
  const isWrn=r.anomaly_hint==='warning';
  const tPct = Math.max(0, (fTemp - 45)   / Math.max(1,    aT - 45));
  const vPct = Math.max(0, (fVib  - 0.30) / Math.max(0.01, aV - 0.30));
  const cPct = Math.max(0, (fCur  - 4.2)  / Math.max(0.1,  aC - 4.2));
  const maxPct = Math.max(tPct, vPct, cPct, 0);
  const fp = isAn ? Math.min(95, Math.round(maxPct * 85 + 10)) : isWrn ? Math.max(30, Math.round(maxPct * 45)) : 5;
  if(lastTwinReading) lastTwinReading._fp = fp;

  // ── Injection-active banner (overview page) ──
  const injBanner=document.getElementById('inj-active-banner');
  if(injBanner){
    injBanner.style.display='flex';
    const lbl=document.getElementById('inj-banner-fault');
    if(lbl)lbl.textContent=faultType!=='none'?faultType.replace(/_/g,' ').toUpperCase():(customInjActive?'CUSTOM PARAMS':'DEGRADING');
  }

  // ── Global status pill ──
  const st=document.getElementById('mainStatus');
  if(st){
    if(isAn){st.className='status-pill s-critical';st.textContent='🔴 CRITICAL FAULT';}
    else if(isWrn){st.className='status-pill s-warning';st.textContent='⚠ DEGRADING';}
    else{st.className='status-pill s-normal';st.textContent='✅ ALL NORMAL';}
  }

  // ── Smart Diagnostic Log — cross-correlated fault analysis ──
  if(isAn&&twinStep%5===1){
    const ft=faultType,d=FAULT_DIAGNOSIS[ft]||null;
    const ticks=faultOnset>=0?twinStep-faultOnset:0;
    const tPct2=Math.max(0,(fTemp-45)/Math.max(1,getAlarmT()-45));
    const vPct2=Math.max(0,(fVib-0.30)/Math.max(0.01,getAlarmV()-0.30));
    const cPct2=Math.max(0,(fCur-4.2)/Math.max(0.1,getAlarmCur()-4.2));
    const rPct2=Math.max(0,(nomRpm-fRpm)/nomRpm);
    const dominant=tPct2>vPct2&&tPct2>cPct2&&tPct2>rPct2?'TEMP':vPct2>cPct2&&vPct2>rPct2?'VIB':cPct2>rPct2?'CURR':'RPM↓';
    let msg,tag;
    if(d&&ticks<8){
      // Onset — first confirmation
      const ruled=ft==='bearing_wear'||ft==='rotor_imbalance'?'overload/phase_loss (CURR nominal)':
        ft==='overload'?'bearing/rotor (VIB nominal)':
        ft==='phase_loss'?'thermal fault (RPM is key indicator)':
        ft==='cooling_failure'?'mechanical/electrical (VIB+CURR nominal)':'compound fault';
      msg=`ONSET [T+${ticks}] — ${d.name} signature emerging. ${dominant} is primary signal (+${Math.round(Math.max(tPct2,vPct2,cPct2,rPct2)*100)}% of alarm). Rules out: ${ruled}.`;
      tag='ONSET';
    } else if(d&&ticks%15===0){
      // Progression update with reasoning
      const devs=`TEMP:+${Math.round(tPct2*100)}% VIB:+${Math.round(vPct2*100)}% CURR:+${Math.round(cPct2*100)}% RPM:−${Math.round(rPct2*100)}%`;
      msg=`PROGRESSING [T+${ticks}] — ${d.name} at ${fp}% conf. Signature: ${devs}. Pattern: ${d.pattern.slice(0,80)}...`;
      tag='PROG';
    } else if(d&&ticks>30&&ticks%12===3){
      // Component risk + action
      msg=`COMPONENT RISK — ${d.components.slice(0,2).join(' & ')} under stress. ${d.action.slice(0,75)}...`;
      tag='ACTION';
    } else if(!d&&customInjActive){
      // Custom injection — infer fault category from pattern
      const mechOnly=vPct2>0.5&&cPct2<0.3,elecOnly=cPct2>0.5&&vPct2<0.3,thermalOnly=tPct2>0.5&&vPct2<0.2&&cPct2<0.2;
      const category=mechOnly?'MECHANICAL':elecOnly?'ELECTRICAL':thermalOnly?'THERMAL':'COMPOUND';
      const reason=mechOnly?'VIB dominant, CURR nominal → not electrical':
        elecOnly?'CURR dominant, VIB nominal → not mechanical':
        thermalOnly?'TEMP dominant, VIB+CURR nominal → cooling path':
        'multiple params deviate → complex or compound fault';
      msg=`ANOMALY [${fp}% conf] — Category: ${category}. ${reason}. Deviation: TEMP+${Math.round(tPct2*100)}% VIB+${Math.round(vPct2*100)}% CURR+${Math.round(cPct2*100)}%.`;
      tag='DIAG';
    } else {
      msg=`ANOMALY [${fp}% conf] — ${dominant} leads at +${Math.round(Math.max(tPct2,vPct2,cPct2,rPct2)*100)}% of alarm threshold.`;
      tag='ANOMALY';
    }
    addLog(msg,'crit',tag);
  } else if(isWrn&&twinStep%10===1){
    const tPctW=Math.max(0,(fTemp-45)/Math.max(1,getAlarmT()-45));
    const vPctW=Math.max(0,(fVib-0.30)/Math.max(0.01,getAlarmV()-0.30));
    const lead=tPctW>vPctW?`TEMP at ${Math.round(tPctW*100)}% of alarm`:`VIB at ${Math.round(vPctW*100)}% of alarm`;
    addLog(`DEGRADING — ${lead}. Parameters trending upward — fault may develop. Increase monitoring frequency.`,'warn','WATCH');
  }

  // ═══════════════════════════════════════════════
  // OVERVIEW PAGE
  // ═══════════════════════════════════════════════
  // Use alarm-threshold-based maxima so bars/status reflect motor-scale correctly
  // (e.g. 124°C with 80°C alarm → ~78% fill = WARN, not 11% fill = NORMAL from furnace scale)
  setKPI('kpi-temp','ov-temp','bar-temp','ov-temp-s',fTemp, Math.max(aT*2,  fTemp*1.3, 100), 1);
  setKPI('kpi-vib', 'ov-vib', 'bar-vib', 'ov-vib-s', fVib,  Math.max(aV*3,  fVib*1.3, 3),   3);
  setKPI('kpi-cur', 'ov-cur', 'bar-cur', 'ov-cur-s', fCur,  Math.max(aC*2,  fCur*1.3, 15),  2);
  setKPI('kpi-fault','ov-fault','bar-fault','ov-fault-s',fp,100, 1);
  // Draw arc gauges — always during injection so they're ready when user switches to overview
  drawOvGauges(fTemp,fVib,fCur,fp,fPres,fRpm);
  // Overview line — push both datasets sharing one label slot
  pushCFix(ovLine,Math.round(fTemp),0);
  pushCFix(ovLine,+(fVib*VIB_DISPLAY_SCALE).toFixed(1),1);
  ovLine.update('none');
  pushCFix(ovArea,fp,0);
  ovArea.update('none');
  // Hourly bar — update last bucket in-place (no push)
  if(ovBar){const d=ovBar.data.datasets[0].data;d[d.length-1]=Math.round(fTemp);ovBar.update('none');}
  // Radar — update live dataset in-place
  if(ovRadar){
    // Motor-scale health: 100% = at baseline, 0% = at/above alarm threshold
    const tH=Math.max(5,Math.round(100-Math.min(1,Math.max(0,(fTemp-20)/Math.max(1,aT-20)))*90));
    const vH=Math.max(5,Math.round(100-Math.min(1,Math.max(0,fVib/Math.max(0.01,aV)))*90));
    const cH=Math.max(5,Math.round(100-Math.min(1,Math.max(0,fCur/Math.max(0.1,aC)))*80));
    const pDev=Math.abs(fPres-1013)/300;
    const pH=Math.max(5,Math.round(100-pDev*70));
    ovRadar.data.datasets[0].data=[tH,vH,cH,pH,Math.round((tH+vH+cH+pH)/4)];
    ovRadar.update('none');
  }

  // ═══════════════════════════════════════════════
  // SENSORS PAGE — use motor-scale maxima so bars fill proportionally
  // ═══════════════════════════════════════════════
  const sv=(id,bid,v,max,d)=>{
    const e=document.getElementById(id);if(e)e.textContent=Math.max(0,v).toFixed(d);
    const b=document.getElementById(bid);if(b)b.style.width=Math.min(100,(Math.max(0,v)/max)*100)+'%';
  };
  // Bar maxima = 2.5× alarm so bars are readable (100% alarm = 40% bar fill)
  sv('s-temp','sb-temp',fTemp, Math.max(aT*2.5,  fTemp*1.2+1), 1);
  sv('s-amb', 'sb-amb', fAmb,  60, 1);
  sv('s-vib', 'sb-vib', fVib,  Math.max(aV*3,    fVib*1.2+0.1), 3);
  sv('s-cur', 'sb-cur', fCur,  Math.max(aC*2.5,  fCur*1.2+1),  1);
  sv('s-pres','sb-pres',fPres, Math.max(aP*1.5,1500), 0);
  // Multi-line charts — shared label slot per tick
  pushCFix(sTempLine,Math.round(fTemp),0);pushCFix(sTempLine,+fAmb.toFixed(1),1);
  sTempLine.update('none');
  pushCFix(sCurStep,fCur,0);
  sCurStep.update('none');
  // Scatter — add point to correct dataset
  if(sScatter){
    const jx=+(fVib*(0.88+Math.random()*0.24)).toFixed(2);
    const jy=+(fVib*(0.90+Math.random()*0.20)).toFixed(2);
    const di=isAn?1:0;
    sScatter.data.datasets[di].data.push({x:jx,y:jy});
    if(sScatter.data.datasets[di].data.length>(di===1?12:50))sScatter.data.datasets[di].data.shift();
    sScatter.update('none');
  }
  // Pressure chart
  if(sMixedChart){
    pushCFix(sMixedChart,Math.round(fPres),0,40);
    sMixedChart.update('none');
  }

  // ═══════════════════════════════════════════════
  // HISTORY PAGE  (throttled — every 10 ticks)
  // ═══════════════════════════════════════════════
  if(twinStep%10===0){
    if(hArea){
      // Push all 3 datasets + one label atomically
      const lbl=new Date().toLocaleTimeString('en-IN',{hour:'2-digit',minute:'2-digit'});
      hArea.data.labels.push(lbl);hArea.data.labels.shift();
      hArea.data.datasets[0].data.push(Math.round(fTemp+8));hArea.data.datasets[0].data.shift();
      hArea.data.datasets[1].data.push(Math.round(fTemp));  hArea.data.datasets[1].data.shift();
      hArea.data.datasets[2].data.push(Math.round(fTemp-8));hArea.data.datasets[2].data.shift();
      hArea.update('none');
    }
    if(hVibBar){
      const d=hVibBar.data.datasets[0].data;
      d[d.length-1]=+fVib.toFixed(2);
      hVibBar.data.datasets[1].data[hVibBar.data.datasets[1].data.length-1]=+(fVib*0.85).toFixed(2);
      hVibBar.update('none');
    }
    if(hBubble&&isAn){
      hBubble.data.datasets[1].data.push({x:Math.round(fTemp),y:+fCur.toFixed(1),r:6});
      if(hBubble.data.datasets[1].data.length>10)hBubble.data.datasets[1].data.shift();
      hBubble.update('none');
    }
    _addHistoryRow(fTemp,fVib,fCur,fPres,isAn,r.anomaly_hint);
  }

  // ═══════════════════════════════════════════════
  // ANALYTICS PAGE
  // ═══════════════════════════════════════════════
  if(anRadar){
    // Motor-scale health: consistent with Overview radar
    const tH2=Math.max(5,Math.round(100-Math.min(1,Math.max(0,(fTemp-20)/Math.max(1,aT-20)))*90));
    const vH2=Math.max(5,Math.round(100-Math.min(1,Math.max(0,fVib/Math.max(0.01,aV)))*90));
    const cH2=Math.max(5,Math.round(100-Math.min(1,Math.max(0,fCur/Math.max(0.1,aC)))*80));
    const pDev2=Math.abs(fPres-1013)/300;
    const pH2=Math.max(5,Math.round(100-pDev2*70));
    anRadar.data.datasets[0].data=[tH2,vH2,cH2,pH2,Math.round((tH2+vH2+cH2+pH2)/4)];
    anRadar.update('none');
  }



  // ═══════════════════════════════════════════════
  // ALERTS PAGE — fault signature radar, evolution chart, diagnosis panel
  // ═══════════════════════════════════════════════
  if(twinStep%2===0)updateAlertCenter(r,fp,isAn,isWrn);

  document.getElementById('lastSync').textContent=new Date().toLocaleTimeString();
}

/* Helper — prepend row to history table */
function _addHistoryRow(temp,vib,cur,pres,isAn,hint){
  const hb=document.getElementById('histBody');if(!hb)return;
  const t=new Date().toLocaleTimeString('en-IN',{hour:'2-digit',minute:'2-digit',second:'2-digit'});
  const st=isAn?'<span class="badge b-red">FAULT</span>':hint==='warning'?'<span class="badge b-yellow">WARN</span>':'<span class="badge b-green">OK</span>';
  const bgColor=isAn?'rgba(248,113,113,0.04)':hint==='warning'?'rgba(251,191,36,0.03)':'';
  hb.insertAdjacentHTML('afterbegin',`<tr style="background:${bgColor}"><td>${t}</td><td>${temp.toFixed(1)}</td><td>${vib.toFixed(2)}</td><td>${cur.toFixed(1)}</td><td>${pres.toFixed(0)}</td><td style="color:${isAn?'var(--red)':'var(--green)'};font-weight:700;">${isAn?1:0}</td><td>${st}</td></tr>`);
  while(hb.children.length>35)hb.removeChild(hb.lastChild);
}

/* Clear all time-series chart data when injection starts,
   so motor-scale values start on a clean canvas */
function clearChartHistoryForInjection(){
  const clearChart=(ch,nSets)=>{
    if(!ch)return;
    ch.data.labels=Array.from({length:60},()=>'');
    for(let i=0;i<nSets;i++){
      if(ch.data.datasets[i])ch.data.datasets[i].data=Array.from({length:60},()=>null);
    }
    ch.update('none');
  };
  const clearChart40=(ch,nSets)=>{
    if(!ch)return;
    ch.data.labels=Array.from({length:40},()=>'');
    for(let i=0;i<nSets;i++){
      if(ch.data.datasets[i])ch.data.datasets[i].data=Array.from({length:40},()=>null);
    }
    ch.update('none');
  };
  clearChart(ovLine,2);
  clearChart(ovArea,1);
  clearChart(sTempLine,2);
  clearChart(sCurStep,1);
  clearChart40(sMixedChart,1);

}

/* Reset all tabs to baseline */
function resetAllTabsToBaseline(){
  const bT=852,bV=9.81,bC=21.4,bFp=5;
  // Re-seed charts with furnace baseline values so they look correct after reset
  const furnaceSeed=(ch,v0,v1)=>{
    if(!ch)return;
    ch.data.labels=Array.from({length:60},()=>'');
    ch.data.datasets[0].data=Array.from({length:60},()=>+(v0+(Math.random()-.5)*v0*0.02).toFixed(0));
    if(v1!==undefined&&ch.data.datasets[1])
      ch.data.datasets[1].data=Array.from({length:60},()=>+(v1+(Math.random()-.5)*v1*0.05).toFixed(1));
    ch.update('none');
  };
  furnaceSeed(ovLine,852,bV*VIB_DISPLAY_SCALE);
  furnaceSeed(ovArea,5);
  furnaceSeed(sTempLine,852,37);
  furnaceSeed(sCurStep,21.4);
  if(sMixedChart){sMixedChart.data.labels=Array.from({length:40},()=>'');sMixedChart.data.datasets[0].data=Array.from({length:40},()=>1013);sMixedChart.update('none');}
  drawOvGauges(bT,bV,bC,bFp,1013,1500);
  const sv=(id,bid,v,max,d)=>{const e=document.getElementById(id);if(e)e.textContent=v.toFixed(d);const b=document.getElementById(bid);if(b)b.style.width=Math.min((v/max)*100,100)+'%';};
  sv('s-temp','sb-temp',bT,1100,0);sv('s-amb','sb-amb',37,60,1);
  sv('s-vib','sb-vib',bV,50,2);sv('s-cur','sb-cur',bC,35,1);sv('s-pres','sb-pres',1013,1200,0);
  if(ovRadar){ovRadar.data.datasets[0].data=[77,49,61,50,70];ovRadar.update('none');}
  if(anRadar){anRadar.data.datasets[0].data=[88,72,81,95,85];anRadar.update('none');}
  const injBanner=document.getElementById('inj-active-banner');
  if(injBanner)injBanner.style.display='none';
  const st=document.getElementById('mainStatus');
  if(st){st.className='status-pill s-normal';st.textContent='✅ ALL NORMAL';}
  lastTwinReading=null;
}

/* ═══════════════════════════════════════════════════
   TWIN TICK — wired to injection engine
═══════════════════════════════════════════════════ */
function twinTick(){
  const r=getTwinReading();
  updateTwinCards(r);
  addTwinAlert(r);
  pushTwinBuffer('temp',r.temp,20,100);
  pushTwinBuffer('vib',r.vib,0,2);
  pushTwinBuffer('cur',r.current,0,10);
  drawTwinChart();
  computeAnatomyParts(r);
  updateAnatomyChips();
  updateAnatomyBanners(r);
  updateDamagePins();
  // Propagate to all other tabs when injection or non-normal mode
  if(customInjActive||twinMode!=='normal'){
    updateAllTabsFromTwin(r);
  }
}

/* ═══════════════════════════════════════════════════
   RESET SIM — extended to restore all tabs
═══════════════════════════════════════════════════ */
function resetSim(){
  twinStep=0;twinMode='normal';faultType='none';faultOnset=-1;faultSeverity=0;
  tempState=45;twinAlertCount=0;peakTemp=45;peakVib=0.3;
  Object.keys(twinBuffers).forEach(k=>twinBuffers[k]=[]);
  customInjActive=false;
  Object.keys(injBuffers).forEach(k=>{injBuffers[k].buf=[];injBuffers[k].idx=0;injBuffers[k].active=false;});
  ['inj-temp-pct','inj-cur-pct','inj-pres-pct','inj-vib-pct'].forEach(id=>{const el=document.getElementById(id);if(el)el.value=0;});
  updateInjPreview();
  const ac=document.getElementById('alert-count');if(ac)ac.textContent='0 anomalies';
  document.querySelectorAll('.twin-btn').forEach(b=>b.classList.remove('active'));
  document.getElementById('tw-btn-normal')?.classList.add('active');
  const afd=document.getElementById('active-fault-display');if(afd)afd.textContent='NONE';
  const afs=document.getElementById('active-fault-since');if(afs)afs.textContent='—';
  const sl=document.getElementById('sim-mode-label');if(sl)sl.textContent='MODE: NORMAL';
  anatomyAlertParts=new Set();anatomyWarnParts=new Set();
  updateAnatomyChips();
  resetAllTabsToBaseline();
}

/* ═══════════════════════════════════════════════════
   CLOCK + INIT
═══════════════════════════════════════════════════ */
/* ═══════════════════════════════════════════════════
   RUL ANALYSIS ENGINE
   Logic: Health Index = max(0, 100 - injection_pct)
   where injection_pct is the slider % of threshold.
   If pct=50% → HI=50%, pct=100% → HI=0%, pct=0% → HI=100%
   MHI = equal average of all 4 HIs (25% each)
   RUL = (MHI/100) * MAX_RUL_HOURS
═══════════════════════════════════════════════════ */

const RUL_MAX_HOURS = 8760; // 1 year = max RUL when machine is fully healthy
const rulHistBuf = [];
const RUL_HIST_MAX = 60;

// Chart instances
let rulGaugeTemp=null, rulGaugeCur=null, rulGaugePres=null, rulGaugeVib=null;
let rulGaugeMhi=null, rulBarChart=null, rulHistChart=null, rulRadarChart=null;
let rulChartsInited = false;

function rulHiColor(hi) {
  if (hi >= 70) return '#34d399';
  if (hi >= 40) return '#fbbf24';
  return '#f87171';
}

function rulHiLabel(hi) {
  if (hi >= 80) return 'HEALTHY';
  if (hi >= 60) return 'GOOD';
  if (hi >= 40) return 'DEGRADED';
  if (hi > 5)   return 'CRITICAL';
  return 'FAILED';
}

function rulHiBadgeStyle(hi) {
  if (hi >= 70) return 'color:var(--green);border-color:rgba(52,211,153,0.4);background:rgba(52,211,153,0.08);';
  if (hi >= 40) return 'color:var(--yellow);border-color:rgba(251,191,36,0.45);background:rgba(251,191,36,0.07);';
  return 'color:var(--red);border-color:rgba(248,113,113,0.45);background:rgba(248,113,113,0.08);';
}

function rulMakeSemiGauge(id, val, color) {
  const el = document.getElementById(id);
  if (!el) return null;
  const v = Math.max(0, Math.min(100, val));
  return new Chart(el, {
    type: 'doughnut',
    data: { datasets: [{ data: [v, 100-v], backgroundColor: [color, 'rgba(255,255,255,0.05)'], borderWidth: 0, cutout: '76%' }] },
    options: {
      responsive: true, maintainAspectRatio: false,
      animation: { duration: 500 },
      circumference: 180, rotation: -90,
      plugins: { legend: { display: false }, tooltip: { enabled: false } }
    }
  });
}

function rulUpdateGauge(chart, val, color) {
  if (!chart) return;
  const v = Math.max(0, Math.min(100, val));
  chart.data.datasets[0].data = [v, 100 - v];
  chart.data.datasets[0].backgroundColor[0] = color;
  chart.update('none');
}

function initRULCharts() {
  if (rulChartsInited) return;
  rulChartsInited = true;

  rulGaugeTemp = rulMakeSemiGauge('rul-g-temp', 100, '#34d399');
  rulGaugeCur  = rulMakeSemiGauge('rul-g-cur',  100, '#34d399');
  rulGaugePres = rulMakeSemiGauge('rul-g-pres', 100, '#34d399');
  rulGaugeVib  = rulMakeSemiGauge('rul-g-vib',  100, '#34d399');
  rulGaugeMhi  = rulMakeSemiGauge('rul-g-mhi',  100, '#34d399');

  // Bar chart — 5 columns: 4 individual HIs + MHI
  const rulBarEl = document.getElementById('rul-bar-chart');
  if (rulBarEl) {
    rulBarChart = new Chart(rulBarEl, {
      type: 'bar',
      data: {
        labels: ['🌡 Temp', '⚡ Current', '🔵 Pressure', '📳 Vibration', '🧠 MHI'],
        datasets: [{
          label: 'Health Index (%)',
          data: [100, 100, 100, 100, 100],
          backgroundColor: [
            'rgba(248,113,113,0.75)', 'rgba(251,191,36,0.75)',
            'rgba(34,211,238,0.75)',  'rgba(167,139,250,0.75)',
            'rgba(52,211,153,0.9)'
          ],
          borderRadius: 8, borderSkipped: false
        }]
      },
      options: {
        animation: false, responsive: true, maintainAspectRatio: false,
        scales: {
          x: ax,
          y: { ...ax, min: 0, max: 100, ticks: { ...ax.ticks, callback: v => v + '%' } }
        },
        plugins: { legend: { display: false } }
      }
    });
  }

  // MHI history + RUL% dual line chart
  const rulHistEl = document.getElementById('rul-hist-chart');
  if (rulHistEl) {
    rulHistChart = new Chart(rulHistEl, {
      type: 'line',
      data: {
        labels: Array.from({ length: RUL_HIST_MAX }, () => ''),
        datasets: [
          { label: 'MHI (%)', data: [], borderColor: '#34d399', backgroundColor: 'rgba(52,211,153,0.08)', fill: true, tension: 0.4, pointRadius: 0, borderWidth: 2 },
          { label: 'RUL (% of max)', data: [], borderColor: '#a78bfa', backgroundColor: 'transparent', fill: false, tension: 0.4, pointRadius: 0, borderWidth: 1.5, borderDash: [4, 4] }
        ]
      },
      options: {
        animation: false, responsive: true, maintainAspectRatio: false,
        scales: {
          x: { ...ax, display: false },
          y: { ...ax, min: 0, max: 100, ticks: { ...ax.ticks, callback: v => v + '%' } }
        },
        plugins: { legend: { labels: { color: tc, font: { family: F, size: 10 }, boxWidth: 12, padding: 10 } } }
      }
    });
  }

  // Radar — 4 HIs
  const rulRadarEl = document.getElementById('rul-radar-chart');
  if (rulRadarEl) {
    rulRadarChart = new Chart(rulRadarEl, {
      type: 'radar',
      data: {
        labels: ['Temperature', 'Current', 'Pressure', 'Vibration'],
        datasets: [
          { label: 'Health Index', data: [100, 100, 100, 100], backgroundColor: 'rgba(52,211,153,0.14)', borderColor: '#34d399', pointBackgroundColor: '#34d399', pointRadius: 4, borderWidth: 2 },
          { label: 'Ideal (100%)', data: [100, 100, 100, 100], backgroundColor: 'rgba(167,139,250,0.04)', borderColor: 'rgba(167,139,250,0.18)', borderDash: [5,5], pointRadius: 0, borderWidth: 1 }
        ]
      },
      options: {
        animation: false, responsive: true, maintainAspectRatio: false,
        scales: {
          r: {
            min: 0, max: 100,
            ticks: { color: tc, font: { family: F, size: 9 }, backdropColor: 'transparent', stepSize: 25, callback: v => v + '%' },
            grid: { color: gc },
            pointLabels: { color: tc, font: { family: F, size: 11, weight: '700' } }
          }
        },
        plugins: { legend: { labels: { color: tc, font: { family: F, size: 10 }, boxWidth: 12, padding: 10 } } }
      }
    });
  }

  // Run an initial update pass
  updateRULPage();
}

function updateRULPage() {
  // Read injection slider percentages (0–200 range)
  const tPct = parseFloat(document.getElementById('inj-temp-pct')?.value) || 0;
  const cPct = parseFloat(document.getElementById('inj-cur-pct')?.value)  || 0;
  const pPct = parseFloat(document.getElementById('inj-pres-pct')?.value) || 0;
  const vPct = parseFloat(document.getElementById('inj-vib-pct')?.value)  || 0;

  const tThresh = getThreshTemp();
  const cThresh = getThreshCur();
  const pThresh = getThreshPres();
  const vThresh = getThreshVib();

  // ─── Health Index Computation ───────────────────
  // HI = max(0, 100 - injection_pct)
  // Example: pct=50% → HI=50%, pct=100% → HI=0% (at threshold)
  const hiTemp  = Math.max(0, 100 - tPct);
  const hiCur   = Math.max(0, 100 - cPct);
  const hiPres  = Math.max(0, 100 - pPct);
  const hiVib   = Math.max(0, 100 - vPct);

  // Master Health Index: equal 25% weighting
  const mhi = (hiTemp + hiCur + hiPres + hiVib) / 4;

  // RUL: linear mapping from MHI to hours
  const rulHours = (mhi / 100) * RUL_MAX_HOURS;
  const rulDays  = rulHours / 24;

  // ── Section 1: Parameter status cards ───────────
  const params = [
    { key: 'temp', pct: tPct, thresh: tThresh, fmt: v => v.toFixed(1), unit: '°C' },
    { key: 'cur',  pct: cPct, thresh: cThresh, fmt: v => v.toFixed(2), unit: 'A'  },
    { key: 'pres', pct: pPct, thresh: pThresh, fmt: v => Math.round(v).toString(), unit: 'hPa' },
    { key: 'vib',  pct: vPct, thresh: vThresh, fmt: v => v.toFixed(3), unit: 'g'  },
  ];

  params.forEach(p => {
    const isActive = p.pct > 0;
    const injVal   = (p.pct / 100) * p.thresh;
    const isOver   = p.pct >= 100;
    const isWarn   = p.pct >= 70 && p.pct < 100;
    const barW     = Math.min(100, p.pct);

    const vEl = document.getElementById(`rul-v-${p.key}`);
    const fillEl = document.getElementById(`rul-fill-${p.key}`);
    const pctEl  = document.getElementById(`rul-pct-${p.key}`);
    const sEl    = document.getElementById(`rul-s-${p.key}`);
    const rEl    = document.getElementById(`rul-ref-${p.key}`);

    if (rEl) rEl.textContent = `Threshold: ${p.fmt(p.thresh)} ${p.unit}`;
    if (vEl) { vEl.textContent = isActive ? p.fmt(injVal) : '—'; }
    if (fillEl) {
      fillEl.style.width = barW + '%';
      const barColor = isOver ? '#f87171' : isWarn ? '#fbbf24' :
        p.key === 'temp' ? '#f87171' : p.key === 'cur' ? '#fbbf24' :
        p.key === 'pres' ? '#22d3ee' : '#a78bfa';
      fillEl.style.background = barColor;
    }
    if (pctEl) pctEl.textContent = isActive ? `${p.pct}% of threshold · ${p.fmt(injVal)} ${p.unit}` : '0% of threshold · No injection — baseline';

    if (sEl) {
      if (!isActive)    { sEl.textContent = 'BASELINE'; sEl.style.cssText = 'color:var(--muted);border-color:rgba(167,139,250,0.15);background:rgba(255,255,255,0.04);'; }
      else if (isOver)  { sEl.textContent = '⚠ OVER';   sEl.style.cssText = 'color:var(--red);border-color:rgba(248,113,113,0.5);background:rgba(248,113,113,0.08);'; }
      else if (isWarn)  { sEl.textContent = '▲ WARN';   sEl.style.cssText = 'color:var(--yellow);border-color:rgba(251,191,36,0.5);background:rgba(251,191,36,0.06);'; }
      else              { sEl.textContent = '● ACTIVE'; sEl.style.cssText = 'color:var(--green);border-color:rgba(52,211,153,0.4);background:rgba(52,211,153,0.08);'; }
    }
  });

  // ── Section 2: Individual Health Index gauges ────
  const gaugeData = [
    { chart: rulGaugeTemp, hi: hiTemp, valId: 'rul-hi-temp-val', badgeId: 'rul-hi-temp-badge' },
    { chart: rulGaugeCur,  hi: hiCur,  valId: 'rul-hi-cur-val',  badgeId: 'rul-hi-cur-badge'  },
    { chart: rulGaugePres, hi: hiPres, valId: 'rul-hi-pres-val', badgeId: 'rul-hi-pres-badge' },
    { chart: rulGaugeVib,  hi: hiVib,  valId: 'rul-hi-vib-val',  badgeId: 'rul-hi-vib-badge'  },
  ];

  gaugeData.forEach(g => {
    const col = rulHiColor(g.hi);
    rulUpdateGauge(g.chart, g.hi, col);
    const vEl = document.getElementById(g.valId);
    if (vEl) { vEl.textContent = Math.round(g.hi) + '%'; vEl.style.color = col; }
    const bEl = document.getElementById(g.badgeId);
    if (bEl) { bEl.textContent = rulHiLabel(g.hi); bEl.style.cssText = rulHiBadgeStyle(g.hi); }
  });

  // ── Section 3: MHI ──────────────────────────────
  const mhiCol = rulHiColor(mhi);

  rulUpdateGauge(rulGaugeMhi, mhi, mhiCol);

  const mhiValEl = document.getElementById('rul-mhi-val');
  if (mhiValEl) { mhiValEl.textContent = mhi.toFixed(1) + '%'; mhiValEl.style.color = mhiCol; }

  const mhiBarEl = document.getElementById('rul-mhi-bar');
  if (mhiBarEl) {
    mhiBarEl.style.width = mhi + '%';
    mhiBarEl.style.background = mhi >= 70
      ? 'linear-gradient(90deg,#34d399,#22d3ee)'
      : mhi >= 40 ? 'linear-gradient(90deg,#fbbf24,#fb923c)'
      : 'linear-gradient(90deg,#f87171,#ef4444)';
  }

  const mhiStatusEl  = document.getElementById('rul-mhi-status-text');
  const mhiStatusBox = document.getElementById('rul-mhi-status-box');
  const mhiLabel = mhi >= 80 ? 'OPTIMAL' : mhi >= 60 ? 'GOOD' : mhi >= 40 ? 'DEGRADED' : mhi >= 20 ? 'CRITICAL' : 'FAILURE IMMINENT';
  if (mhiStatusEl) { mhiStatusEl.textContent = mhiLabel; mhiStatusEl.style.color = mhiCol; }
  if (mhiStatusBox) {
    const borderRgb = mhi >= 70 ? '52,211,153' : mhi >= 40 ? '251,191,36' : '248,113,113';
    mhiStatusBox.style.cssText = `width:100%;margin-top:14px;padding:11px 14px;background:rgba(${borderRgb},0.05);border:1px solid rgba(${borderRgb},0.22);border-radius:10px;text-align:center;transition:all 0.4s;`;
  }

  // ── Section 4: RUL display ───────────────────────
  let displayVal, displayUnit;
  if (rulHours >= 720)      { displayVal = Math.round(rulDays);         displayUnit = 'DAYS'; }
  else if (rulHours >= 1)   { displayVal = Math.round(rulHours);        displayUnit = 'HOURS'; }
  else                      { displayVal = Math.max(0, Math.round(rulHours * 60)); displayUnit = 'MINUTES'; }

  const rulValEl  = document.getElementById('rul-main-val');
  const rulUnitEl = document.getElementById('rul-main-unit');
  if (rulValEl)  { rulValEl.textContent = displayVal.toLocaleString();  rulValEl.style.color = mhiCol; }
  if (rulUnitEl) rulUnitEl.textContent = displayUnit;

  const bandEl = document.getElementById('rul-status-band');
  if (bandEl) {
    if (mhi >= 70)       { bandEl.textContent = '✅ MACHINE IN GOOD HEALTH';     bandEl.style.cssText = 'padding:7px 20px;border-radius:8px;font-size:0.7rem;font-weight:700;letter-spacing:1px;border:1px solid rgba(52,211,153,0.4);color:var(--green);background:rgba(52,211,153,0.08);'; }
    else if (mhi >= 40)  { bandEl.textContent = '⚠ SCHEDULE MAINTENANCE';       bandEl.style.cssText = 'padding:7px 20px;border-radius:8px;font-size:0.7rem;font-weight:700;letter-spacing:1px;border:1px solid rgba(251,191,36,0.45);color:var(--yellow);background:rgba(251,191,36,0.08);'; }
    else                 { bandEl.textContent = '🚨 CRITICAL — IMMEDIATE SHUTDOWN'; bandEl.style.cssText = 'padding:7px 20px;border-radius:8px;font-size:0.7rem;font-weight:700;letter-spacing:1px;border:1px solid rgba(248,113,113,0.5);color:var(--red);background:rgba(248,113,113,0.1);animation:critGlow 1s infinite;'; }
  }

  const hoursEl = document.getElementById('rul-hours');
  const daysEl  = document.getElementById('rul-days');
  const basisEl = document.getElementById('rul-mhi-basis');
  if (hoursEl) hoursEl.textContent = Math.round(rulHours).toLocaleString() + ' hrs';
  if (daysEl)  daysEl.textContent  = Math.round(rulDays).toLocaleString() + ' days';
  if (basisEl) { basisEl.textContent = mhi.toFixed(1) + '%'; basisEl.style.color = mhiCol; }

  const noteEl = document.getElementById('rul-note-text');
  if (noteEl) {
    if      (mhi >= 80) noteEl.textContent = 'All parameters within safe bounds. Machine is operating at peak health.';
    else if (mhi >= 60) noteEl.textContent = 'Minor stress on one or more parameters. Monitor closely — plan preventive maintenance soon.';
    else if (mhi >= 40) noteEl.textContent = 'Significant degradation detected. Schedule maintenance to prevent unplanned downtime.';
    else if (mhi >= 20) noteEl.textContent = 'CRITICAL — one or more parameters severely exceeded threshold. Immediate action required.';
    else                noteEl.textContent = 'FAILURE IMMINENT — Machine should be shut down immediately for full inspection.';
  }

  // ── Section 5: Charts ────────────────────────────

  // Bar chart: update health values
  if (rulBarChart) {
    const hiVals = [hiTemp, hiCur, hiPres, hiVib, mhi];
    rulBarChart.data.datasets[0].data = hiVals;
    const barCols = [
      rulHiColor(hiTemp) === '#34d399' ? 'rgba(248,113,113,0.75)' : rulHiColor(hiTemp) === '#fbbf24' ? 'rgba(251,191,36,0.8)' : 'rgba(248,113,113,0.85)',
      rulHiColor(hiCur)  === '#34d399' ? 'rgba(251,191,36,0.75)'  : rulHiColor(hiCur)  === '#fbbf24' ? 'rgba(251,191,36,0.8)' : 'rgba(248,113,113,0.85)',
      rulHiColor(hiPres) === '#34d399' ? 'rgba(34,211,238,0.75)'  : rulHiColor(hiPres) === '#fbbf24' ? 'rgba(251,191,36,0.8)' : 'rgba(248,113,113,0.85)',
      rulHiColor(hiVib)  === '#34d399' ? 'rgba(167,139,250,0.75)' : rulHiColor(hiVib)  === '#fbbf24' ? 'rgba(251,191,36,0.8)' : 'rgba(248,113,113,0.85)',
      mhiCol + 'cc'
    ];
    rulBarChart.data.datasets[0].backgroundColor = barCols;
    rulBarChart.update('none');
  }

  // History buffer: push new MHI value
  rulHistBuf.push({ mhi: +mhi.toFixed(1), rul: +mhi.toFixed(1) }); // RUL% same scale as MHI%
  if (rulHistBuf.length > RUL_HIST_MAX) rulHistBuf.shift();
  if (rulHistChart) {
    rulHistChart.data.datasets[0].data = rulHistBuf.map(d => d.mhi);
    rulHistChart.data.datasets[1].data = rulHistBuf.map(d => d.rul);
    // Dynamically color MHI line
    rulHistChart.data.datasets[0].borderColor = mhiCol;
    rulHistChart.data.datasets[0].backgroundColor = mhiCol === '#34d399' ? 'rgba(52,211,153,0.08)' : mhiCol === '#fbbf24' ? 'rgba(251,191,36,0.08)' : 'rgba(248,113,113,0.08)';
    rulHistChart.update('none');
  }

  // Radar: update HI data + color
  if (rulRadarChart) {
    rulRadarChart.data.datasets[0].data = [hiTemp, hiCur, hiPres, hiVib];
    const rc  = mhiCol;
    const rbg = mhiCol === '#34d399' ? 'rgba(52,211,153,0.14)' : mhiCol === '#fbbf24' ? 'rgba(251,191,36,0.14)' : 'rgba(248,113,113,0.14)';
    rulRadarChart.data.datasets[0].borderColor        = rc;
    rulRadarChart.data.datasets[0].backgroundColor    = rbg;
    rulRadarChart.data.datasets[0].pointBackgroundColor = rc;
    rulRadarChart.update('none');
  }
}

// Initialize RUL charts on load (deferred so canvas layout is computed)
setTimeout(initRULCharts, 350);


setInterval(liveTick,2000);
liveTick();

/* ═══════════════════════════════════════════════════
   MONETARY ANALYSIS — Financial & ESG Intelligence
═══════════════════════════════════════════════════ */

// Constants
const MON_BASELINE_AMPS  = 4.20;   // Healthy baseline current draw
const MON_VOLTAGE_PF     = 0.61;   // 3-phase 415V × Power Factor constant
const MON_RATE_KWH       = 9.50;   // ₹ per kWh — Dhanbad Commercial Rate
const MON_CO2_FACTOR     = 0.71;   // kg CO₂ per kWh (Indian grid avg)
// Component Failure Matrix — Cost References (Dhanbad Industrial)
const MON_COST_CONTACTOR  = 6500;  // ₹ 5,000–8,000 avg · Contactor/Switchgear
const MON_COST_OVERLOAD   = 12000; // ₹ 12,000 · Process Overload/Friction clearance
const MON_COST_STATOR_LOW = 250000;// ₹ 2,50,000 (lower) · Stator Rewind
const MON_COST_STATOR_HIGH= 400000;// ₹ 4,00,000 (upper) · Stator Rewind

// Gap chart: Baseline vs Live Current over last 60 ticks
const monGapLabels = Array.from({length:60},()=>'');
const monGapBaseline = Array.from({length:60},()=>MON_BASELINE_AMPS);
const monGapLive     = Array.from({length:60},()=>MON_BASELINE_AMPS);

const monGapChart = new Chart(document.getElementById('mon-gap-chart'),{
  type:'line',
  data:{
    labels: monGapLabels,
    datasets:[
      {
        label:'Baseline Current (A)',
        data:[...monGapBaseline],
        borderColor:'#34d399',
        borderDash:[6,4],
        borderWidth:2,
        pointRadius:0,
        fill:false,
        tension:0,
      },
      {
        label:'Live Current (A)',
        data:[...monGapLive],
        borderColor:'#f87171',
        borderWidth:2.5,
        pointRadius:0,
        fill:'-1',
        backgroundColor:'rgba(248,113,113,0.18)',
        tension:0.35,
      }
    ]
  },
  options:{
    animation:false,responsive:true,maintainAspectRatio:false,
    scales:{
      x:{display:false},
      y:{
        ticks:{color:'#7c6fa0',font:{family:'Montserrat',size:10,weight:'600'}},
        grid:{color:'rgba(167,139,250,0.08)'},
        title:{display:true,text:'Current (A)',color:'rgba(167,139,250,0.45)',font:{family:'Montserrat',size:9}},
        min:3,
      }
    },
    plugins:{legend:{display:false}}
  }
});

// (Cumulative 7-day chart removed — monetary analysis is live current-based only)

function updateMonetaryPage(currentAmps){
  const wastedAmps  = Math.max(0, currentAmps - MON_BASELINE_AMPS);
  const wastedKW    = wastedAmps * MON_VOLTAGE_PF;
  const hourlyLoss  = wastedKW * MON_RATE_KWH;
  const dailyLossRs = wastedKW * 24 * MON_RATE_KWH;
  const monthlyLoss = dailyLossRs * 30;
  const annualLoss  = dailyLossRs * 365;
  const dailyCO2    = wastedKW * 24 * MON_CO2_FACTOR;
  const annualCO2   = dailyCO2 * 365;

  // ── KPI: Daily Loss ──
  const bleedEl = document.getElementById('mon-bleed-val');
  if(bleedEl) bleedEl.textContent = '₹'+Math.round(dailyLossRs).toLocaleString('en-IN');
  const bleedBar = document.getElementById('mon-bleed-bar');
  if(bleedBar) bleedBar.style.width = Math.min(100,(dailyLossRs/1000)*100)+'%';
  const bleedStat = document.getElementById('mon-bleed-status');
  if(bleedStat) bleedStat.textContent = wastedAmps > 0 ? '⚠ ACTIVE BLEED' : '✓ NOMINAL';

  // ── KPI: Annual Loss ──
  const annEl = document.getElementById('mon-annual-val');
  if(annEl) annEl.textContent = '₹'+Math.round(annualLoss).toLocaleString('en-IN');
  const annBar = document.getElementById('mon-annual-bar');
  if(annBar) annBar.style.width = Math.min(100,(annualLoss/365000)*100)+'%';
  const annStat = document.getElementById('mon-annual-status');
  if(annStat) annStat.textContent = wastedAmps > 0 ? '⚠ PROJECTED' : '✓ NOMINAL';

  // ── KPI: Wasted Power ──
  const kwEl = document.getElementById('mon-kw-val');
  if(kwEl) kwEl.textContent = wastedKW.toFixed(3)+' kW';
  const kwBar = document.getElementById('mon-kw-bar');
  if(kwBar) kwBar.style.width = Math.min(100,(wastedKW/2)*100)+'%';
  const kwStat = document.getElementById('mon-kw-status');
  if(kwStat) kwStat.textContent = 'Δ '+wastedAmps.toFixed(2)+'A × 0.61';

  // ── Spike panel ──
  const spEl = document.getElementById('mon-spike-amps');
  if(spEl) spEl.textContent = (wastedAmps >= 0 ? '+' : '')+wastedAmps.toFixed(2)+' A';
  const skwEl = document.getElementById('mon-spike-kw');
  if(skwEl) skwEl.textContent = wastedKW.toFixed(3)+' kW';
  const hrEl = document.getElementById('mon-hourly-val');
  if(hrEl) hrEl.textContent = '₹'+hourlyLoss.toFixed(2);
  const d2El = document.getElementById('mon-daily2-val');
  if(d2El) d2El.textContent = '₹'+Math.round(dailyLossRs).toLocaleString('en-IN');
  const moEl = document.getElementById('mon-monthly-val');
  if(moEl) moEl.textContent = '₹'+Math.round(monthlyLoss).toLocaleString('en-IN');
  const an2El = document.getElementById('mon-annual2-val');
  if(an2El) an2El.textContent = '₹'+Math.round(annualLoss).toLocaleString('en-IN');

  // ── CO2 ──
  const co2El = document.getElementById('mon-co2-val');
  if(co2El) co2El.textContent = dailyCO2.toFixed(1)+' kg';
  const co2AEl = document.getElementById('mon-co2-annual');
  if(co2AEl) co2AEl.textContent = annualCO2.toFixed(0)+' kg';
  const co2Bar = document.getElementById('mon-co2-bar');
  if(co2Bar) co2Bar.style.width = Math.min(100,(dailyCO2/20)*100)+'%';

  // ── ROI headlines ──
  const rdb = document.getElementById('roi-daily-big');
  if(rdb) rdb.textContent = '₹'+Math.round(dailyLossRs).toLocaleString('en-IN');
  const rab = document.getElementById('roi-annual-big');
  if(rab) rab.textContent = '₹'+Math.round(annualLoss).toLocaleString('en-IN');

  // ── Component matrix ──
  // A: Contactor ₹5,000–8,000 (use avg ₹6,500)
  const contactorPayDays = dailyLossRs > 0 ? Math.ceil(MON_COST_CONTACTOR / dailyLossRs) : null;
  const rcm = document.getElementById('roi-c-monthly');
  if(rcm) rcm.textContent = '₹'+Math.round(monthlyLoss).toLocaleString('en-IN');
  const rcp = document.getElementById('roi-c-payback');
  if(rcp) rcp.textContent = contactorPayDays ? '~'+contactorPayDays+' days' : '— days';

  // B: Overload ₹12,000
  const overloadPayDays = dailyLossRs > 0 ? Math.ceil(MON_COST_OVERLOAD / dailyLossRs) : null;
  const rom = document.getElementById('roi-o-monthly');
  if(rom) rom.textContent = '₹'+Math.round(monthlyLoss).toLocaleString('en-IN');
  const rop = document.getElementById('roi-o-payback');
  if(rop) rop.textContent = overloadPayDays ? '~'+overloadPayDays+' days' : '— days';

  // C: Stator — show rolling 90-day loss as "loss till failure" + total exposure
  const loss90 = dailyLossRs * 90;
  const rsl = document.getElementById('roi-s-loss');
  if(rsl) rsl.textContent = '₹'+Math.round(loss90).toLocaleString('en-IN');
  const rst = document.getElementById('roi-s-total');
  if(rst) rst.textContent = '₹'+(Math.round(loss90+MON_COST_STATOR_LOW)).toLocaleString('en-IN')+'+';

  // ── ROI banner ──
  const rdEl = document.getElementById('mon-roi-daily');
  if(rdEl) rdEl.textContent = '₹'+Math.round(dailyLossRs).toLocaleString('en-IN');
  const rdsEl = document.getElementById('mon-roi-days');
  if(rdsEl) rdsEl.textContent = contactorPayDays ? '~'+contactorPayDays+' days' : '~0 days';
  const rmoEl = document.getElementById('mon-roi-monthly');
  if(rmoEl) rmoEl.textContent = '₹'+Math.round(monthlyLoss).toLocaleString('en-IN');
  const raoEl = document.getElementById('mon-roi-annual');
  if(raoEl) raoEl.textContent = '₹'+Math.round(annualLoss).toLocaleString('en-IN');
  const rpEl = document.getElementById('mon-roi-payback');
  if(rpEl) rpEl.textContent = contactorPayDays ? '~'+contactorPayDays+' days' : '— days';
  const rpoEl = document.getElementById('mon-roi-payback-o');
  if(rpoEl) rpoEl.textContent = overloadPayDays ? '~'+overloadPayDays+' days' : '— days';

  // ── Gap chart update ──
  monGapLive.push(+currentAmps.toFixed(3));
  if(monGapLive.length>60) monGapLive.shift();
  monGapChart.data.datasets[1].data = [...monGapLive];
  monGapChart.data.datasets[0].data = Array(monGapLive.length).fill(MON_BASELINE_AMPS);
  monGapChart.update('none');
}

// Hook into the live tick to update monetary page
const _origLiveTick = liveTick;
// We patch after liveTick by reading the current value from the DOM
function patchMonetary(){
  // Read live current from the RUL display (already computed by liveTick)
  const curEl = document.getElementById('rul-v-cur');
  if(!curEl) return;
  const curVal = parseFloat(curEl.textContent) || MON_BASELINE_AMPS;
  updateMonetaryPage(curVal);
}
setInterval(patchMonetary, 2000);
setTimeout(patchMonetary, 800);

// Live clock
setInterval(()=>{const c=document.getElementById('clock');if(c)c.textContent=new Date().toLocaleTimeString();},1000);
document.addEventListener('DOMContentLoaded',()=>{const c=document.getElementById('clock');if(c)c.textContent=new Date().toLocaleTimeString();});

function monGenerateWO(){
  const curEl=document.getElementById('rul-v-cur');
  const cur=parseFloat(curEl?.textContent)||5.2;
  const wastedAmps=Math.max(0,cur-MON_BASELINE_AMPS);
  const wastedKW=wastedAmps*MON_VOLTAGE_PF;
  const dailyLoss=wastedKW*24*MON_RATE_KWH;
  const annualLoss=dailyLoss*365;
  const contactorPay=dailyLoss>0?Math.ceil(MON_COST_CONTACTOR/dailyLoss):0;
  alert(
    '📋 WORK ORDER GENERATED\n\n'+
    'Asset: Furnace Motor — FURNACE_NODE_01\n'+
    'Location: Dhanbad Industrial Zone\n'+
    'Current Reading: '+cur.toFixed(2)+' A  (Baseline: '+MON_BASELINE_AMPS+' A)\n'+
    'Excess Current: +'+wastedAmps.toFixed(2)+' A\n'+
    'Wasted Power: '+wastedKW.toFixed(3)+' kW\n'+
    '─────────────────────────────\n'+
    'Daily Financial Loss  : ₹'+Math.round(dailyLoss).toLocaleString('en-IN')+'\n'+
    'Annual Financial Loss : ₹'+Math.round(annualLoss).toLocaleString('en-IN')+'\n'+
    '─────────────────────────────\n'+
    'PRIORITY ACTION (Fault A): Contactor/Switchgear Inspection\n'+
    'Estimated Cost : ₹5,000–₹8,000\n'+
    'Payback Period : ~'+contactorPay+' days\n'+
    'IF IGNORED → Stator rewind risk: ₹2,50,000–₹4,00,000\n'+
    '─────────────────────────────\n'+
    'Rate Applied: ₹9.50/kWh (Dhanbad Commercial)\n'+
    'Generated: '+new Date().toLocaleString('en-IN')
  );
}

function monExportReport(){
  const dailyEl=document.getElementById('mon-bleed-val');
  const annualEl=document.getElementById('mon-annual-val');
  const daily=dailyEl?.textContent||'₹0';
  const annual=annualEl?.textContent||'₹0';
  alert(
    '📤 ESG REPORT EXPORTED\n\n'+
    'SteelGuard AI — Financial & ESG Intelligence Report\n'+
    'Facility: Dhanbad Industrial · Rate: ₹9.50/kWh\n'+
    '─────────────────────────────\n'+
    'Daily Monetary Loss   : '+daily+'\n'+
    'Annual Monetary Loss  : '+annual+'\n'+
    'CO₂ Daily (wasted)    : '+( document.getElementById('mon-co2-val')?.textContent||'0 kg')+'\n'+
    '─────────────────────────────\n'+
    'Fault A — Contactor/Switchgear: ₹5,000–8,000 repair\n'+
    'Fault B — Overload/Friction   : ₹12,000 clearance\n'+
    'Fault C — Stator Risk         : ₹2,50,000–₹4,00,000\n'+
    '─────────────────────────────\n'+
    '(In production: exports as PDF/CSV to ERP)'
  );
}

// Init Motor Twin
buildPartsStatusGrid();
resizeAnatomyCanvases();
resizeGaugeCanvases();
resizeTwinChartCanvases();
resizeOvGauges();
animateAnatomy();
startTicker();
setTimeout(()=>engine3d.init(),150);
twinTick();
updateInjPreview();
// Defer overview gauge draw until DOM layout is computed
setTimeout(()=>{ resizeOvGauges(); drawOvGauges(852, 9.81, 21.4, 5.2, 1013, 0); }, 250);

/* ═══════════════════════════════════════════════════════
   3D DEPTH SYSTEM — Optimized Master Loop
   Single RAF drives: Particles · Cursor · (Grid is static/resize-only)
═══════════════════════════════════════════════════════ */
(function initSG3D(){

  /* ─── Custom Cursor ─── */
  const cursorEl  = document.getElementById('sg-cursor');
  const cursorDot = document.getElementById('sg-cursor-dot');
  let mX = -200, mY = -200;
  let cX = -200, cY = -200; // lerped reticle position

  document.addEventListener('mousemove', e => {
    mX = e.clientX; mY = e.clientY;
    // Both ring and dot follow immediately — no lag
    const pos = `translate(calc(${mX}px - 50%), calc(${mY}px - 50%))`;
    cursorEl.style.transform  = pos;
    cursorDot.style.transform = pos;
  }, {passive: true});

  document.addEventListener('mousedown', e => {
    cursorDot.classList.add('cursor-click');
    // Spawn a glow ripple at the exact click position
    const ripple = document.createElement('div');
    ripple.className = 'sg-click-glow';
    ripple.style.left = e.clientX + 'px';
    ripple.style.top  = e.clientY + 'px';
    document.body.appendChild(ripple);
    ripple.addEventListener('animationend', () => ripple.remove());
  }, {passive: true});

  document.addEventListener('mouseup', () => cursorDot.classList.remove('cursor-click'), {passive: true});

  /* ─── 1. Floating 3D Particles ─── */
  const pCanvas = document.createElement('canvas');
  pCanvas.id = 'sg-particles-3d';
  document.body.insertBefore(pCanvas, document.body.children[2]); // after cursor divs
  const pCtx = pCanvas.getContext('2d', {alpha:true, willReadFrequently: false});
  let pW = 0, pH = 0;

  function pResize(){
    pW = pCanvas.width  = window.innerWidth;
    pH = pCanvas.height = window.innerHeight;
  }
  pResize();

  const COLS = [
    [124,58,237],[147,51,234],[232,121,249],
    [167,139,250],[34,211,238],[196,181,253]
  ];
  // Reduced from 48 → 26 particles
  const pts = Array.from({length:26}, () => ({
    x  : Math.random() * window.innerWidth,
    y  : Math.random() * window.innerHeight,
    z  : Math.random() * 520 + 80,
    vx : (Math.random()-.5) * 0.14,
    vy : (Math.random()-.5) * 0.12,
    vz : (Math.random()-.5) * 0.38,
    col: COLS[Math.floor(Math.random()*COLS.length)]
  }));

  function proj(x,y,z){
    const fov = 520, s = fov/(fov+z);
    return { px:(x-pW/2)*s+pW/2, py:(y-pH/2)*s+pH/2, s };
  }

  /* ─── 2. Perspective Grid Floor (static — only redraws on resize) ─── */
  const gCanvas = document.createElement('canvas');
  gCanvas.id = 'sg-grid-3d';
  document.body.insertBefore(gCanvas, document.body.children[2]);
  const gCtx = gCanvas.getContext('2d');

  function drawGrid(){
    const W = gCanvas.width  = window.innerWidth;
    const H = gCanvas.height = Math.round(window.innerHeight * 0.44);
    gCtx.clearRect(0,0,W,H);
    const VP_X = W/2, VP_Y = -H*0.08;
    const nH=20, nV=24;
    for(let i=1; i<=nH; i++){
      const t=i/nH, y=H*(1-Math.pow(1-t,2.4)), a=0.05+t*0.22;
      gCtx.beginPath(); gCtx.moveTo(0,y); gCtx.lineTo(W,y);
      gCtx.strokeStyle=`rgba(124,58,237,${a})`; gCtx.lineWidth=0.7; gCtx.stroke();
    }
    for(let j=0; j<=nV; j++){
      const bx=(j/nV)*W, dist=Math.abs(bx-W/2)/(W/2), a=0.04+(1-dist)*0.13;
      gCtx.beginPath(); gCtx.moveTo(VP_X,VP_Y); gCtx.lineTo(bx,H);
      gCtx.strokeStyle=`rgba(167,139,250,${a})`; gCtx.lineWidth=0.5; gCtx.stroke();
    }
    const hg=gCtx.createLinearGradient(0,0,0,H*0.18);
    hg.addColorStop(0,'rgba(124,58,237,0.09)'); hg.addColorStop(1,'transparent');
    gCtx.fillStyle=hg; gCtx.fillRect(0,0,W,H*0.18);
  }
  drawGrid();

  // Debounced resize — redraws grid + resizes particle canvas once
  let resizeTimer;
  window.addEventListener('resize', () => {
    clearTimeout(resizeTimer);
    resizeTimer = setTimeout(() => { pResize(); drawGrid(); }, 120);
  }, {passive: true});

  /* ─── 3. Mouse-tracking 3D Tilt (excluded from anatomy + inject pages) ─── */
  function enableTilt(selector, maxDeg, zLift){
    // Build a selector that excludes elements inside anatomy/inject pages
    document.querySelectorAll(selector).forEach(el => {
      // Skip if inside motor anatomy or fault injection pages
      if(el.closest('#page-anatomy') || el.closest('#page-inject')) return;
      el.addEventListener('mousemove', e => {
        const r  = el.getBoundingClientRect();
        const dx = (e.clientX - r.left - r.width/2)  / (r.width/2);
        const dy = (e.clientY - r.top  - r.height/2) / (r.height/2);
        const rx = -dy*maxDeg, ry = dx*maxDeg;
        const gx = 50+(dx*30), gy = 50+(dy*30);
        el.style.transform = `perspective(700px) rotateX(${rx}deg) rotateY(${ry}deg) translateZ(${zLift}px)`;
        el.style.transition = 'transform 0.07s ease-out';
        el.style.backgroundImage = `radial-gradient(circle at ${gx}% ${gy}%,rgba(255,255,255,0.04) 0%,transparent 65%)`;
      }, {passive:true});
      el.addEventListener('mouseleave', () => {
        el.style.transform='';
        el.style.transition='all 0.5s cubic-bezier(0.4,0,0.2,1)';
        el.style.backgroundImage='';
      });
    });
  }

  enableTilt('.kpi',             7, 7);
  enableTilt('.card',            5, 5);
  enableTilt('.gauge-card-wrap', 6, 5);
  enableTilt('.glass-chart-wrap',4, 3);

  /* ─── 4. Master RAF loop — particles + cursor reticle lerp (throttled to ~30fps) ─── */
  const FRAME_INTERVAL = 1000 / 30; // 30 fps cap for background effects
  let lastFrameTime = 0;

  function masterLoop(now){
    requestAnimationFrame(masterLoop);
    const dt = now - lastFrameTime;
    if(dt < FRAME_INTERVAL) return; // throttle
    lastFrameTime = now - (dt % FRAME_INTERVAL);

    // Particles
    pCtx.clearRect(0, 0, pW, pH);
    for(let i = 0; i < pts.length; i++){
      const p = pts[i];
      p.x += p.vx; p.y += p.vy; p.z += p.vz;
      if(p.x < 0) p.x = pW; else if(p.x > pW) p.x = 0;
      if(p.y < 0) p.y = pH; else if(p.y > pH) p.y = 0;
      if(p.z < 80) p.z = 600; else if(p.z > 600) p.z = 80;
      const {px, py, s} = proj(p.x, p.y, p.z);
      const r = Math.max(0.3, s * 2.1);
      const a = s * 0.45;
      const [cr,cg,cb] = p.col;
      pCtx.beginPath();
      pCtx.arc(px, py, r, 0, Math.PI*2);
      pCtx.fillStyle = `rgba(${cr},${cg},${cb},${a})`;
      pCtx.fill();
    }
  }
  requestAnimationFrame(masterLoop);

})();

</script>
</body>
</html>
