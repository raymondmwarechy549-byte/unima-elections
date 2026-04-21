<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>DS Elections 2026 – University of Malawi</title>
<style>
*{margin:0;padding:0;box-sizing:border-box}
body{font-family:'Segoe UI',system-ui,sans-serif;min-height:100vh;overflow-x:hidden}
.page{display:none;min-height:100vh;flex-direction:column;position:relative}
.page.active{display:flex}
.bg-scene{position:fixed;inset:0;z-index:0}
.bg-scene .layer1{position:absolute;inset:0;background:linear-gradient(145deg,#050d1e 0%,#0a1628 40%,#0c2044 80%,#071229 100%)}
.bg-scene .orb{position:absolute;border-radius:50%;filter:blur(80px);opacity:.35;pointer-events:none}
.bg-scene .orb1{width:600px;height:600px;top:-100px;right:-150px;background:radial-gradient(circle,#0ea5e9,transparent)}
.bg-scene .orb2{width:500px;height:500px;bottom:-100px;left:-100px;background:radial-gradient(circle,#3b82f6,transparent)}
.bg-scene .orb3{width:300px;height:300px;top:40%;left:40%;background:radial-gradient(circle,#6366f1,transparent);opacity:.2}
.bg-scene .grid-overlay{position:absolute;inset:0;background-image:linear-gradient(rgba(14,165,233,.04) 1px,transparent 1px),linear-gradient(90deg,rgba(14,165,233,.04) 1px,transparent 1px);background-size:40px 40px}
.content-wrap{position:relative;z-index:2;flex:1;display:flex;flex-direction:column}
nav{height:68px;display:flex;align-items:center;justify-content:space-between;padding:0 2rem;border-bottom:1px solid rgba(255,255,255,.07);backdrop-filter:blur(20px);background:rgba(5,13,30,.6);position:sticky;top:0;z-index:100}
.nav-brand{display:flex;align-items:center;gap:12px}
.nav-logo{width:40px;height:40px;border-radius:10px;background:linear-gradient(135deg,#f59e0b,#d97706);display:flex;align-items:center;justify-content:center;font-weight:900;font-size:13px;color:#fff;letter-spacing:-.5px;box-shadow:0 0 20px rgba(245,158,11,.3),inset 0 1px 0 rgba(255,255,255,.2)}
.nav-title{font-size:1rem;font-weight:700;color:#fff;letter-spacing:.3px}
.nav-sub{font-size:.65rem;color:rgba(255,255,255,.45);text-transform:uppercase;letter-spacing:1px;margin-top:1px}
.nav-actions{display:flex;gap:.5rem;align-items:center}
.nbtn{padding:7px 16px;border-radius:8px;font-size:.82rem;font-weight:600;cursor:pointer;border:1px solid rgba(255,255,255,.15);color:rgba(255,255,255,.8);background:rgba(255,255,255,.06);transition:.2s;letter-spacing:.2px}
.nbtn:hover{background:rgba(255,255,255,.12);color:#fff}
.nbtn.primary{background:linear-gradient(135deg,#f59e0b,#d97706);border-color:#d97706;color:#fff;box-shadow:0 4px 14px rgba(245,158,11,.3)}
.nbtn.primary:hover{box-shadow:0 6px 20px rgba(245,158,11,.4)}
.hero{flex:1;display:flex;flex-direction:column;align-items:center;justify-content:center;padding:5rem 2rem 3rem;text-align:center}
.hero-pill{display:inline-flex;align-items:center;gap:8px;padding:6px 16px;border-radius:20px;background:rgba(14,165,233,.12);border:1px solid rgba(14,165,233,.25);color:#7dd3fc;font-size:.75rem;font-weight:700;letter-spacing:.8px;text-transform:uppercase;margin-bottom:2rem}
.hero-pill span{width:6px;height:6px;border-radius:50%;background:#22c55e;animation:pulse 2s infinite}
@keyframes pulse{0%,100%{opacity:1;transform:scale(1)}50%{opacity:.5;transform:scale(.8)}}
.hero h1{font-size:clamp(2rem,5vw,4rem);font-weight:900;color:#fff;line-height:1.05;margin-bottom:1rem;letter-spacing:-1px}
.hero h1 em{font-style:normal;background:linear-gradient(90deg,#38bdf8,#818cf8);-webkit-background-clip:text;-webkit-text-fill-color:transparent;background-clip:text}
.hero-desc{font-size:1rem;color:rgba(255,255,255,.55);max-width:520px;line-height:1.8;margin-bottom:2.5rem}
.hero-ctas{display:flex;gap:1rem;flex-wrap:wrap;justify-content:center}
.cta-btn{padding:14px 32px;border-radius:10px;font-size:.9rem;font-weight:700;cursor:pointer;border:none;letter-spacing:.3px;transition:.25s}
.cta-primary{background:linear-gradient(135deg,#0ea5e9,#0284c7);color:#fff;box-shadow:0 8px 24px rgba(14,165,233,.35)}
.cta-primary:hover{transform:translateY(-2px);box-shadow:0 12px 32px rgba(14,165,233,.45)}
.cta-ghost{background:rgba(255,255,255,.06);color:rgba(255,255,255,.85);border:1px solid rgba(255,255,255,.18)}
.cta-ghost:hover{background:rgba(255,255,255,.12)}
.hero-stats{display:flex;gap:3rem;margin-top:3rem;flex-wrap:wrap;justify-content:center}
.h-stat .num{font-size:2.2rem;font-weight:900;color:#fff;letter-spacing:-1px}
.h-stat .lbl{font-size:.7rem;color:rgba(255,255,255,.4);text-transform:uppercase;letter-spacing:.8px;margin-top:3px}
.polls-wrap{padding:2rem;max-width:1160px;margin:0 auto;width:100%}
.polls-top{text-align:center;margin-bottom:2rem}
.polls-top h2{font-size:1.5rem;font-weight:800;color:#fff;margin-bottom:.35rem}
.polls-top p{color:rgba(255,255,255,.5);font-size:.875rem}
.polls-grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(340px,1fr));gap:1.75rem}
.poll-card{background:rgba(255,255,255,.97);border-radius:20px;overflow:hidden;box-shadow:0 8px 40px rgba(0,0,0,.2);transition:.3s;border:1px solid rgba(255,255,255,.15)}
.poll-card:hover{transform:translateY(-4px);box-shadow:0 16px 50px rgba(0,0,0,.25)}
.poll-banner{width:100%;height:170px;object-fit:cover;display:block}
.poll-banner-ph{width:100%;height:170px;background:linear-gradient(135deg,#0c2044,#0369a1 60%,#0ea5e9);display:flex;align-items:center;justify-content:center;position:relative;overflow:hidden}
.poll-banner-icon{font-size:2.8rem;z-index:1;filter:drop-shadow(0 4px 12px rgba(0,0,0,.3))}
.poll-body{padding:1.25rem}
.poll-meta{display:flex;align-items:center;justify-content:space-between;margin-bottom:.85rem}
.status-badge{font-size:.68rem;padding:4px 10px;border-radius:20px;font-weight:700;text-transform:uppercase;letter-spacing:.5px}
.s-open{background:#dcfce7;color:#15803d}
.s-closed{background:#fee2e2;color:#b91c1c}
.poll-vtotal{font-size:.74rem;color:#64748b;font-weight:500}
.poll-title-text{font-size:1rem;font-weight:800;color:#0f172a;margin-bottom:.2rem}
.poll-desc-text{font-size:.8rem;color:#64748b;line-height:1.6;margin-bottom:1rem}
.pos-group{border:1.5px solid #e2e8f0;border-radius:14px;overflow:hidden;margin-bottom:.85rem}
.pos-head{padding:.55rem 1rem;display:flex;justify-content:space-between;align-items:center;background:linear-gradient(90deg,#0f172a,#1e3a5f)}
.pos-head-title{font-size:.75rem;font-weight:700;color:#fff;text-transform:uppercase;letter-spacing:.6px}
.pos-req{font-size:.68rem;color:#fbbf24;font-weight:700}
.pos-done .pos-head{background:linear-gradient(90deg,#14532d,#166534)}
.cands{padding:.5rem}
.cand-row{display:flex;align-items:center;gap:.75rem;padding:.65rem .75rem;border-radius:10px;cursor:pointer;transition:.2s;border:2px solid transparent;margin-bottom:.3rem;background:#f8fafc}
.cand-row:last-child{margin-bottom:0}
.cand-row:hover{border-color:#0ea5e9;background:#f0f9ff}
.cand-row.picked{border-color:#0ea5e9;background:linear-gradient(135deg,#e0f2fe,#f0f9ff);box-shadow:0 2px 10px rgba(14,165,233,.15)}
.cand-ava{width:46px;height:46px;border-radius:50%;flex-shrink:0;overflow:hidden;border:2.5px solid #e2e8f0;background:linear-gradient(135deg,#dbeafe,#bfdbfe);display:flex;align-items:center;justify-content:center;font-weight:800;color:#1d4ed8;font-size:.9rem}
.cand-row.picked .cand-ava{border-color:#0ea5e9}
.cand-ava img{width:100%;height:100%;object-fit:cover}
.cand-info{flex:1;min-width:0}
.cand-name{font-weight:700;font-size:.875rem;color:#0f172a;white-space:nowrap;overflow:hidden;text-overflow:ellipsis}
.cand-role{font-size:.72rem;color:#64748b;margin-top:1px}
.cand-yr{font-size:.68rem;background:#e0f2fe;color:#0369a1;font-weight:700;padding:2px 7px;border-radius:4px;display:inline-block;margin-top:3px}
.cand-bio{font-size:.7rem;color:#94a3b8;margin-top:3px;line-height:1.4;display:-webkit-box;-webkit-line-clamp:2;-webkit-box-orient:vertical;overflow:hidden}
.cand-tick{width:22px;height:22px;border-radius:50%;border:2px solid #e2e8f0;display:flex;align-items:center;justify-content:center;flex-shrink:0;font-size:.75rem;transition:.2s}
.cand-row.picked .cand-tick{background:#0ea5e9;border-color:#0ea5e9;color:#fff}
.res-bar{margin-top:5px;height:4px;background:#e2e8f0;border-radius:2px;overflow:hidden}
.res-fill{height:100%;background:linear-gradient(90deg,#0ea5e9,#0284c7);border-radius:2px;transition:width .8s}
.res-pct{font-size:.68rem;color:#94a3b8;margin-top:2px}
.vote-area{padding:.75rem 1.25rem 1.25rem}
.prog-row{display:flex;align-items:center;gap:6px;margin-bottom:.75rem;font-size:.72rem;color:#64748b}
.dot{width:7px;height:7px;border-radius:50%;background:#e2e8f0;flex-shrink:0}
.dot.done{background:#22c55e}
.vote-btn{width:100%;padding:12px;border-radius:10px;font-weight:700;font-size:.875rem;cursor:pointer;border:none;letter-spacing:.3px;transition:.2s}
.vote-btn.active{background:linear-gradient(135deg,#0ea5e9,#0284c7);color:#fff;box-shadow:0 4px 16px rgba(14,165,233,.3)}
.vote-btn.active:hover{transform:translateY(-1px);box-shadow:0 6px 22px rgba(14,165,233,.4)}
.vote-btn:disabled{background:#e2e8f0;color:#94a3b8;cursor:not-allowed}
.voted-box{background:linear-gradient(135deg,#f0fdf4,#dcfce7);border:1px solid #86efac;border-radius:10px;padding:11px 14px;text-align:center;font-size:.82rem;font-weight:700;color:#166534}
.warn-box{background:#fef3c7;border:1px solid #fcd34d;border-radius:8px;padding:8px 12px;font-size:.77rem;font-weight:600;color:#92400e;margin-bottom:.75rem;display:none}
.warn-box.show{display:block}
.auth-scene{flex:1;display:flex;align-items:center;justify-content:center;padding:2rem}
.auth-card{background:rgba(255,255,255,.98);backdrop-filter:blur(20px);border-radius:24px;padding:2.5rem;width:100%;max-width:420px;box-shadow:0 24px 64px rgba(0,0,0,.25);border:1px solid rgba(255,255,255,.1)}
.auth-logo{text-align:center;margin-bottom:1.75rem}
.auth-ring{width:68px;height:68px;border-radius:18px;background:linear-gradient(135deg,#0ea5e9,#0284c7);display:flex;align-items:center;justify-content:center;margin:0 auto .75rem;box-shadow:0 8px 24px rgba(14,165,233,.3)}
.auth-ring span{font-size:1.2rem;font-weight:900;color:#fff;letter-spacing:-1px}
.auth-name{font-size:1rem;font-weight:800;color:#0f172a}
.auth-uni{font-size:.68rem;color:#64748b;text-transform:uppercase;letter-spacing:.8px;margin-top:2px}
.auth-card h2{font-size:1.1rem;font-weight:800;text-align:center;color:#0f172a;margin-bottom:.5rem}
.auth-card .auth-sub{text-align:center;font-size:.8rem;color:#64748b;margin-bottom:1.25rem;line-height:1.6}
.fgrp{margin-bottom:.85rem}
.fgrp label{display:block;font-size:.75rem;font-weight:700;color:#334155;margin-bottom:.35rem;text-transform:uppercase;letter-spacing:.3px}
.fgrp input,.fgrp select{width:100%;padding:10px 14px;border:1.5px solid #e2e8f0;border-radius:9px;font-size:.875rem;background:#f8fafc;color:#0f172a;outline:none;transition:.2s}
.fgrp input:focus,.fgrp select:focus{border-color:#0ea5e9;background:#fff;box-shadow:0 0 0 3px rgba(14,165,233,.1)}
.fgrp input.err{border-color:#ef4444;background:#fff5f5}
.fgrp input.ok{border-color:#22c55e;background:#f0fdf4}
.email-hint{font-size:.72rem;margin-top:.35rem;padding:6px 10px;border-radius:6px;display:none}
.email-hint.show{display:block}
.email-hint.bad{background:#fee2e2;color:#991b1b}
.email-hint.good{background:#dcfce7;color:#166534}
.auth-btn{width:100%;padding:13px;border-radius:10px;background:linear-gradient(135deg,#0ea5e9,#0284c7);color:#fff;border:none;font-size:.9rem;font-weight:800;cursor:pointer;letter-spacing:.3px;transition:.2s;margin-top:.5rem;box-shadow:0 4px 16px rgba(14,165,233,.3)}
.auth-btn:hover{transform:translateY(-1px);box-shadow:0 6px 22px rgba(14,165,233,.4)}
.auth-note{text-align:center;font-size:.8rem;color:#64748b;margin-top:.85rem}
.auth-note span{color:#0ea5e9;cursor:pointer;font-weight:700}
.auth-err{padding:9px 13px;border-radius:8px;font-size:.8rem;font-weight:600;margin-bottom:.85rem;display:none}
.auth-err.e{background:#fee2e2;color:#991b1b;display:block}
.auth-err.s{background:#dcfce7;color:#166534;display:block}
footer{text-align:center;padding:1.25rem 2rem;color:rgba(255,255,255,.3);font-size:.75rem;background:rgba(0,0,0,.2);border-top:1px solid rgba(255,255,255,.06);letter-spacing:.3px}
footer strong{color:#fbbf24}
/* hide ref code subtly */
.sys-ref{color:rgba(255,255,255,.04);font-size:.55rem;user-select:none;letter-spacing:.5px}
.toast{position:fixed;bottom:1.75rem;right:1.75rem;padding:11px 18px;border-radius:12px;font-size:.84rem;font-weight:600;z-index:9999;opacity:0;pointer-events:none;transition:.3s;max-width:300px;box-shadow:0 8px 28px rgba(0,0,0,.25);border-left:3px solid #0ea5e9;background:#0f172a;color:#e2e8f0}
.toast.show{opacity:1}
.adm-layout{display:grid;grid-template-columns:240px 1fr;min-height:100vh;background:#070d1a}
.adm-side{background:#0d1525;border-right:1px solid #1a2540;display:flex;flex-direction:column}
.adm-side-top{padding:1.5rem;border-bottom:1px solid #1a2540}
.adm-side-top .atitle{font-size:1rem;font-weight:900;color:#fbbf24;letter-spacing:.3px}
.adm-side-top .asub{font-size:.65rem;color:#94a3b8;text-transform:uppercase;letter-spacing:.5px;margin-top:3px;line-height:1.5}
.adm-nav{flex:1;padding:.5rem 0}
.adm-nav-item{display:flex;align-items:center;gap:.75rem;padding:.7rem 1.25rem;color:#94a3b8;cursor:pointer;transition:.2s;border-left:3px solid transparent;font-size:.85rem}
.adm-nav-item:hover{background:rgba(14,165,233,.06);color:#7dd3fc;border-left-color:rgba(14,165,233,.2)}
.adm-nav-item.on{background:rgba(14,165,233,.1);color:#0ea5e9;border-left-color:#0ea5e9;font-weight:700}
.adm-nav-item .ico{font-size:.95rem;width:18px;text-align:center;flex-shrink:0}
.adm-foot{padding:1rem 1.25rem;border-top:1px solid #1a2540}
.adm-main{padding:2rem;overflow-y:auto;color:#cbd5e1}
.adm-panel{display:none}
.adm-panel.on{display:block}
.adm-ph{margin-bottom:1.75rem}
.adm-ph h1{font-size:1.35rem;font-weight:800;color:#f1f5f9}
.adm-ph p{font-size:.83rem;color:#94a3b8;margin-top:.3rem}
.stat-cards{display:grid;grid-template-columns:repeat(auto-fill,minmax(140px,1fr));gap:1rem;margin-bottom:2rem}
.sc{background:#0d1525;border:1px solid #1a2540;border-radius:14px;padding:1.2rem;position:relative;overflow:hidden}
.sc::after{content:'';position:absolute;top:0;left:0;right:0;height:2px;background:linear-gradient(90deg,#0ea5e9,#6366f1)}
.sc .sv{font-size:2rem;font-weight:900;color:#0ea5e9}
.sc .sl{font-size:.72rem;color:#94a3b8;text-transform:uppercase;letter-spacing:.4px;margin-top:.3rem}
.adm-box{background:#0d1525;border:1px solid #1a2540;border-radius:14px;padding:1.5rem;margin-bottom:1.5rem}
.adm-box h3{font-size:.9rem;font-weight:700;color:#f1f5f9;margin-bottom:1rem;display:flex;align-items:center;gap:.5rem}
.poll-row{background:#070d1a;border:1px solid #1a2540;border-radius:10px;padding:1rem;display:flex;align-items:center;gap:.85rem;margin-bottom:.75rem}
.poll-row .pt{flex:1;font-weight:600;font-size:.875rem;color:#e2e8f0}
.adm-btn{padding:6px 14px;border-radius:7px;font-size:.78rem;font-weight:700;cursor:pointer;border:none;transition:.2s}
.adm-btn.blue{background:rgba(14,165,233,.15);color:#38bdf8}
.adm-btn.red{background:rgba(239,68,68,.15);color:#f87171}
.adm-btn.green{background:linear-gradient(135deg,#0ea5e9,#0284c7);color:#fff;padding:9px 20px;border-radius:9px;font-size:.84rem}
.adm-btn:hover{opacity:.8}
.trend-bar{display:flex;align-items:center;gap:.75rem;margin-bottom:.75rem}
.trend-nm{width:140px;font-size:.82rem;color:#e2e8f0;white-space:nowrap;overflow:hidden;text-overflow:ellipsis;flex-shrink:0}
.trend-track{flex:1;background:rgba(255,255,255,.05);border-radius:4px;height:22px;overflow:hidden;border:1px solid #1a2540}
.trend-fill{height:100%;background:linear-gradient(90deg,#0ea5e9,#6366f1);border-radius:3px;display:flex;align-items:center;padding-left:7px;font-size:.7rem;color:#fff;font-weight:700;transition:width .8s;min-width:2px}
.trend-pct{width:38px;text-align:right;font-size:.8rem;color:#0ea5e9;font-weight:700}
.member-card{background:#070d1a;border:1px solid #1a2540;border-radius:12px;padding:1rem;display:flex;align-items:center;gap:1rem;margin-bottom:.75rem;transition:.2s}
.member-card:hover{border-color:#334155}
.m-ava{width:52px;height:52px;border-radius:50%;flex-shrink:0;overflow:hidden;border:2px solid #1e3a5f;background:linear-gradient(135deg,#1e3a5f,#0ea5e9);display:flex;align-items:center;justify-content:center;font-weight:800;color:#fff;font-size:.9rem}
.m-ava img{width:100%;height:100%;object-fit:cover}
.m-info{flex:1;min-width:0}
.m-name{font-weight:700;font-size:.9rem;color:#e2e8f0}
.m-pos{font-size:.75rem;color:#38bdf8;margin-top:2px;font-weight:600}
.m-yr{font-size:.7rem;color:#94a3b8;margin-top:2px}
.m-bio{font-size:.72rem;color:#94a3b8;margin-top:4px;line-height:1.4;display:-webkit-box;-webkit-line-clamp:2;-webkit-box-orient:vertical;overflow:hidden}
.modal-bg{position:fixed;inset:0;background:rgba(0,0,0,.75);z-index:1000;display:flex;align-items:flex-start;justify-content:center;padding:2rem 1rem;overflow-y:auto}
.modal{background:#fff;border-radius:20px;width:100%;max-width:600px;padding:2rem;margin:auto;max-height:90vh;overflow-y:auto}
.modal h2{font-size:1.1rem;font-weight:800;color:#0f172a;margin-bottom:1.5rem}
.modal-row{display:flex;gap:.5rem;margin-bottom:.85rem}
.modal-row .fgrp{flex:1;margin-bottom:0}
.modal-actions{display:flex;gap:.75rem;justify-content:flex-end;margin-top:1.5rem}
.m-cancel{background:#f1f5f9;color:#475569;border:none;padding:9px 20px;border-radius:8px;cursor:pointer;font-weight:600}
.m-save{background:linear-gradient(135deg,#0ea5e9,#0284c7);color:#fff;border:none;padding:9px 24px;border-radius:8px;cursor:pointer;font-weight:700}
.cand-edit-row{display:flex;gap:.6rem;align-items:center;margin-bottom:.6rem;background:#f8fafc;padding:.75rem;border-radius:10px;border:1.5px solid #e2e8f0}
.cand-edit-row input{padding:7px 10px;border:1.5px solid #e2e8f0;border-radius:7px;font-size:.82rem;outline:none;transition:.2s}
.cand-edit-row input:focus{border-color:#0ea5e9}
.cand-edit-row input.n{flex:2}
.cand-edit-row input.y{flex:1;min-width:80px}
.cand-edit-row input.b{flex:3}
.photo-edit{width:44px;height:44px;border-radius:50%;cursor:pointer;background:#e2e8f0;display:flex;align-items:center;justify-content:center;font-size:.6rem;color:#64748b;flex-shrink:0;overflow:hidden;border:2px dashed #94a3b8;transition:.2s;text-align:center;line-height:1.2}
.photo-edit:hover{border-color:#0ea5e9}
.rem-btn{background:#fee2e2;color:#dc2626;border:none;border-radius:6px;padding:6px 8px;cursor:pointer;font-size:.8rem;flex-shrink:0}
.upload-lbl{display:block;border:2px dashed rgba(14,165,233,.35);border-radius:10px;padding:.875rem;text-align:center;cursor:pointer;color:#0284c7;font-size:.82rem;transition:.2s;background:rgba(14,165,233,.03)}
.upload-lbl:hover{background:rgba(14,165,233,.07);border-color:#0ea5e9}
.section-div{font-size:.8rem;font-weight:700;color:#334155;text-transform:uppercase;letter-spacing:.4px;margin:1.25rem 0 .75rem;padding-bottom:.4rem;border-bottom:1.5px solid #e2e8f0}
.mem-photo-wrap{display:flex;flex-direction:column;align-items:center;gap:.75rem;margin-bottom:1.25rem}
.mem-photo-circle{width:88px;height:88px;border-radius:50%;overflow:hidden;border:3px solid #e2e8f0;background:linear-gradient(135deg,#dbeafe,#bfdbfe);display:flex;align-items:center;justify-content:center;font-size:1.6rem;font-weight:800;color:#1d4ed8;cursor:pointer;transition:.2s}
.mem-photo-circle:hover{border-color:#0ea5e9}
.mem-photo-circle img{width:100%;height:100%;object-fit:cover}
.adm-input{width:100%;padding:8px 12px;background:rgba(255,255,255,.05);color:#e2e8f0;border:1px solid #1a2540;border-radius:8px;font-size:.875rem;outline:none;transition:.2s}
.adm-input:focus{border-color:#0ea5e9}
.adm-lbl{display:block;font-size:.72rem;font-weight:700;color:#94a3b8;text-transform:uppercase;letter-spacing:.3px;margin-bottom:.35rem}
.parti-wrap{padding:2rem;max-width:1000px;margin:0 auto;width:100%}
.parti-top{text-align:center;margin-bottom:2rem}
.parti-top h2{font-size:1.5rem;font-weight:800;color:#fff;margin-bottom:.35rem}
.parti-top p{color:rgba(255,255,255,.5);font-size:.875rem}
.parti-filter{display:flex;gap:.5rem;flex-wrap:wrap;justify-content:center;margin-bottom:1.75rem}
.pfbtn{padding:7px 18px;border-radius:20px;font-size:.8rem;font-weight:700;cursor:pointer;border:1px solid rgba(255,255,255,.15);color:rgba(255,255,255,.7);background:rgba(255,255,255,.06);transition:.2s}
.pfbtn:hover,.pfbtn.on{background:rgba(14,165,233,.2);border-color:#0ea5e9;color:#7dd3fc}
.parti-grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(200px,1fr));gap:1.25rem}
.pcard{background:rgba(255,255,255,.97);border-radius:16px;overflow:hidden;box-shadow:0 4px 20px rgba(0,0,0,.15);transition:.3s}
.pcard:hover{transform:translateY(-3px);box-shadow:0 10px 32px rgba(0,0,0,.22)}
.pcard-photo{width:100%;height:160px;object-fit:cover;display:block}
.pcard-photo-ph{width:100%;height:160px;background:linear-gradient(135deg,#0c2044,#0369a1);display:flex;align-items:center;justify-content:center;font-size:2.5rem;font-weight:900;color:#fff}
.pcard-body{padding:1rem}
.pcard-name{font-size:.9rem;font-weight:800;color:#0f172a;margin-bottom:3px}
.pcard-pos{font-size:.75rem;font-weight:700;color:#0284c7;margin-bottom:3px}
.pcard-yr{font-size:.7rem;color:#64748b}
.pcard-bio{font-size:.72rem;color:#94a3b8;margin-top:.5rem;line-height:1.5;display:-webkit-box;-webkit-line-clamp:3;-webkit-box-orient:vertical;overflow:hidden}
.dev-row{display:flex;align-items:center;gap:.75rem;padding:.6rem .75rem;background:#070d1a;border:1px solid #1a2540;border-radius:8px;margin-bottom:.5rem}
.dev-row .did{color:#38bdf8;font-size:.84rem;flex:1;font-family:monospace}
.ea-rule-row{background:#070d1a;border:1px solid #1a2540;border-radius:10px;padding:.85rem 1rem;margin-bottom:.6rem;display:flex;align-items:center;gap:.75rem}
.ea-tag{padding:3px 10px;border-radius:12px;font-size:.7rem;font-weight:700;letter-spacing:.3px;flex-shrink:0}
.ea-tag.pattern{background:rgba(99,102,241,.15);color:#a5b4fc}
.ea-preview{margin-top:.75rem;padding:.75rem;border-radius:8px;font-size:.8rem;font-weight:600;display:none}
.ea-preview.show{display:block}
.ea-preview.ok{background:rgba(34,197,94,.1);border:1px solid rgba(34,197,94,.3);color:#4ade80}
.ea-preview.bad{background:rgba(239,68,68,.1);border:1px solid rgba(239,68,68,.3);color:#f87171}
.fmt-badge{display:inline-flex;align-items:center;background:rgba(14,165,233,.08);border:1px solid rgba(14,165,233,.2);border-radius:6px;padding:3px 9px;font-size:.72rem;color:#7dd3fc;font-family:monospace;margin:2px}
.key-display{background:rgba(245,158,11,.08);border:1px solid rgba(245,158,11,.25);border-radius:10px;padding:.85rem 1rem;margin-bottom:1rem;display:flex;align-items:center;gap:.75rem}
.key-val{flex:1;font-family:monospace;color:#fbbf24;font-size:.9rem;letter-spacing:2px}
.key-mask{filter:blur(5px);user-select:none;transition:.3s}
.key-mask.reveal{filter:none}
/* DB export panel */
.db-export-box{background:rgba(14,165,233,.05);border:1px solid rgba(14,165,233,.15);border-radius:10px;padding:1rem;margin-top:.75rem}
.db-code{background:#070d1a;border:1px solid #1a2540;border-radius:8px;padding:.75rem;font-family:monospace;font-size:.72rem;color:#94a3b8;max-height:200px;overflow-y:auto;word-break:break-all;line-height:1.6;margin:.5rem 0}
</style>
</head>
<body>
<div class="bg-scene">
  <div class="layer1"></div><div class="orb orb1"></div><div class="orb orb2"></div><div class="orb orb3"></div><div class="grid-overlay"></div>
</div>
<div class="toast" id="toast"></div>

<!-- HOME -->
<div class="page active" id="pg-home">
  <div class="content-wrap">
    <nav>
      <div class="nav-brand"><div class="nav-logo">DS</div><div><div class="nav-title">Demography Society</div><div class="nav-sub">University of Malawi · Official Elections</div></div></div>
      <div class="nav-actions">
        <button class="nbtn" onclick="go('pg-participants')">Candidates</button>
        <button class="nbtn" onclick="go('pg-polls')">Vote</button>
        <button class="nbtn" onclick="go('pg-login')">Login</button>
        <button class="nbtn primary" onclick="go('pg-register')">Register</button>
      </div>
    </nav>
    <div class="hero">
      <div class="hero-pill"><span></span>Elections Now Open</div>
      <h1>University of Malawi<br><em>Demography Society</em><br>Elections 2026</h1>
      <p class="hero-desc">Exercise your democratic right. Vote for the next generation of student leaders who will shape the future of our society.</p>
      <div class="hero-ctas">
        <button class="cta-btn cta-primary" onclick="go('pg-register')">Register &amp; Vote Now</button>
        <button class="cta-btn cta-ghost" onclick="go('pg-participants')">View Candidates</button>
      </div>
      <div class="hero-stats">
        <div class="h-stat"><div class="num" id="hs-p">0</div><div class="lbl">Active Polls</div></div>
        <div class="h-stat"><div class="num" id="hs-v">0</div><div class="lbl">Registered Voters</div></div>
        <div class="h-stat"><div class="num" id="hs-c">0</div><div class="lbl">Votes Cast</div></div>
      </div>
    </div>
    <footer>Designed &amp; Developed by <strong>Mwarechy Raymond Dzuwa</strong> &amp; <strong>Pempho Joel Kamanga</strong> &nbsp;·&nbsp; UNIMA Demography Society Elections &nbsp;·&nbsp; &copy; 2026 <span class="sys-ref">ref:DSE-2601-MRD-PJK·v2</span></footer>
  </div>
</div>

<!-- PARTICIPANTS -->
<div class="page" id="pg-participants">
  <div class="content-wrap">
    <nav><div class="nav-brand"><div class="nav-logo">DS</div><div><div class="nav-title">Demography Society</div><div class="nav-sub">Candidates</div></div></div><div class="nav-actions"><button class="nbtn" onclick="go('pg-home')">← Home</button><button class="nbtn primary" onclick="go('pg-register')">Register</button></div></nav>
    <div class="parti-wrap">
      <div class="parti-top"><h2>🎓 Meet the Candidates</h2><p>Official participants in the 2026 Demography Society Elections</p></div>
      <div class="parti-filter" id="parti-filter"></div>
      <div class="parti-grid" id="parti-grid"></div>
    </div>
    <footer>Designed &amp; Developed by <strong>Mwarechy Raymond Dzuwa</strong> &amp; <strong>Pempho Joel Kamanga</strong> &nbsp;·&nbsp; UNIMA Demography Society &nbsp;·&nbsp; &copy; 2026</footer>
  </div>
</div>

<!-- POLLS -->
<div class="page" id="pg-polls">
  <div class="content-wrap">
    <nav><div class="nav-brand"><div class="nav-logo">DS</div><div><div class="nav-title">Demography Society</div><div class="nav-sub">Vote</div></div></div><div class="nav-actions" id="polls-nav-acts"></div></nav>
    <div class="polls-wrap">
      <div class="polls-top"><h2>🗳️ Active Elections</h2><p id="polls-sub">Select your preferred candidates for each position</p></div>
      <div class="polls-grid" id="polls-grid"></div>
    </div>
    <footer>Platform developed for <strong>UNIMA Demography Society</strong> &nbsp;·&nbsp; &copy; 2026</footer>
  </div>
</div>

<!-- REGISTER -->
<div class="page" id="pg-register">
  <div class="content-wrap">
    <nav><div class="nav-brand"><div class="nav-logo">DS</div><div><div class="nav-title">Demography Society</div></div></div><div class="nav-actions"><button class="nbtn" onclick="go('pg-home')">← Back</button></div></nav>
    <div class="auth-scene">
      <div class="auth-card">
        <div class="auth-logo">
          <div class="auth-ring"><span>DS</span></div>
          <div class="auth-name">UNIMA Demography Society</div>
          <div class="auth-uni">Student Elections Portal · 2026</div>
        </div>
        <h2>Create Voter Account</h2>
        <p class="auth-sub" id="reg-hint-text">Only authorised <strong>@unima.ac.mw</strong> student emails are accepted.<br><small style="color:#94a3b8">Format: <code>bsoc/...@unima.ac.mw</code><br>e.g. bsoc/pps/02/22@unima.ac.mw or bsoc/03/23@unima.ac.mw</small></p>
        <div id="reg-alert" class="auth-err"></div>
        <div class="fgrp"><label>Full Name</label><input id="rn" placeholder="Your full name"></div>
        <div class="fgrp">
          <label>Institutional Email</label>
                        <input id="re" type="email" placeholder="e.g. bsoc/03/23@unima.ac.mw" oninput="liveEmailCheck(this.value)">
          <div class="email-hint" id="email-hint"></div>
        </div>
        <div class="fgrp"><label>Year of Study</label><select id="ry"><option value="">Select year</option><option>Year 1</option><option>Year 2</option><option>Year 3</option><option>Year 4</option><option>Postgraduate</option></select></div>
        <div class="fgrp"><label>Password</label><input id="rp" type="password" placeholder="Create a password"></div>
        <button class="auth-btn" onclick="doReg()">Register to Vote</button>
        <div class="auth-note">Already registered? <span onclick="go('pg-login')">Sign In</span></div>
      </div>
    </div>
    <footer>Platform developed for <strong>UNIMA Demography Society</strong> &nbsp;·&nbsp; &copy; 2026</footer>
  </div>
</div>

<!-- LOGIN -->
<div class="page" id="pg-login">
  <div class="content-wrap">
    <nav><div class="nav-brand"><div class="nav-logo">DS</div><div><div class="nav-title">Demography Society</div></div></div><div class="nav-actions"><button class="nbtn" onclick="go('pg-home')">← Back</button></div></nav>
    <div class="auth-scene">
      <div class="auth-card">
        <div class="auth-logo">
          <div class="auth-ring"><span>DS</span></div>
          <div class="auth-name">UNIMA Demography Society</div>
          <div class="auth-uni">Student Elections Portal · 2026</div>
        </div>
        <h2>Voter Sign In</h2>
        <div id="login-alert" class="auth-err"></div>
        <div class="fgrp"><label>Email Address</label><input id="le" type="email" placeholder="your@unima.ac.mw"></div>
        <div class="fgrp"><label>Password</label><input id="lp" type="password" placeholder="Your password"></div>
        <button class="auth-btn" onclick="doLogin()">Sign In to Vote</button>
        <div class="auth-note">No account? <span onclick="go('pg-register')">Register</span></div>
        <div class="auth-note" style="margin-top:.4rem"><span onclick="go('pg-adm-login')" style="color:#64748b;font-weight:600">⚙️ Admin Access</span></div>
      </div>
    </div>
    <footer>Platform developed for <strong>UNIMA Demography Society</strong> &nbsp;·&nbsp; &copy; 2026</footer>
  </div>
</div>

<!-- ADMIN LOGIN -->
<div class="page" id="pg-adm-login">
  <div class="content-wrap">
    <nav><div class="nav-brand"><div class="nav-logo" style="background:linear-gradient(135deg,#f59e0b,#d97706)">⚙️</div><div><div class="nav-title">Admin Access</div></div></div><div class="nav-actions"><button class="nbtn" onclick="go('pg-login')">← Back</button></div></nav>
    <div class="auth-scene">
      <div class="auth-card">
        <div class="auth-logo">
          <div class="auth-ring" style="background:linear-gradient(135deg,#f59e0b,#d97706)"><span>🔐</span></div>
          <div class="auth-name">Administrator Access</div>
          <div class="auth-uni">Restricted · Authorised Devices Only</div>
        </div>
        <h2>Admin Sign In</h2>
        <div id="adm-login-alert" class="auth-err"></div>
        <div class="fgrp"><label>Admin Secret Key</label><input id="ak" type="password" placeholder="Enter admin key"></div>
        <div class="fgrp"><label>Device ID</label><input id="apc" placeholder="e.g. PC001"></div>
        <button class="auth-btn" style="background:linear-gradient(135deg,#f59e0b,#d97706);box-shadow:0 4px 16px rgba(245,158,11,.3)" onclick="doAdmLogin()">Access Dashboard</button>
      </div>
    </div>
    <footer>Platform developed for <strong>UNIMA Demography Society</strong> &nbsp;·&nbsp; &copy; 2026</footer>
  </div>
</div>

<!-- ADMIN DASHBOARD -->
<div class="page" id="pg-admin">
  <div class="adm-layout">
    <div class="adm-side">
      <div class="adm-side-top">
        <div class="atitle">DS Elections Admin</div>
        <div class="asub">UNIMA Demography Society<br>Management Dashboard · 2026</div>
      </div>
      <div class="adm-nav">
        <div class="adm-nav-item on" onclick="showPanel('overview')" data-p="overview"><span class="ico">📊</span>Overview</div>
        <div class="adm-nav-item" onclick="showPanel('polls')" data-p="polls"><span class="ico">🗳️</span>Manage Polls</div>
        <div class="adm-nav-item" onclick="showPanel('members')" data-p="members"><span class="ico">🎓</span>Participants</div>
        <div class="adm-nav-item" onclick="showPanel('trends')" data-p="trends"><span class="ico">📈</span>Live Trends</div>
        <div class="adm-nav-item" onclick="showPanel('voters')" data-p="voters"><span class="ico">👥</span>Voters</div>
        <div class="adm-nav-item" onclick="showPanel('emailaccess')" data-p="emailaccess"><span class="ico">📧</span>Email Access</div>
        <div class="adm-nav-item" onclick="showPanel('database')" data-p="database"><span class="ico">🗄️</span>Database & Backup</div>
        <div class="adm-nav-item" onclick="showPanel('settings')" data-p="settings"><span class="ico">⚙️</span>Settings</div>
      </div>
      <div class="adm-foot">
        <div class="adm-nav-item" style="color:#f87171;border-left-color:transparent" onclick="go('pg-home')"><span class="ico">🚪</span>Logout</div>
      </div>
    </div>
    <div class="adm-main">

      <!-- OVERVIEW -->
      <div class="adm-panel on" id="p-overview">
        <div class="adm-ph"><h1>📊 Dashboard Overview</h1><p>Real-time election statistics · 2026</p></div>
        <div class="stat-cards">
          <div class="sc"><div class="sv" id="st-po">0</div><div class="sl">Active Polls</div></div>
          <div class="sc"><div class="sv" id="st-vt">0</div><div class="sl">Total Votes</div></div>
          <div class="sc"><div class="sv" id="st-vr">0</div><div class="sl">Registered</div></div>
          <div class="sc"><div class="sv" id="st-ca">0</div><div class="sl">Candidates</div></div>
          <div class="sc"><div class="sv" id="st-mb">0</div><div class="sl">Participants</div></div>
        </div>
        <div class="adm-box"><h3>👑 Current Leaders</h3><div id="ov-leaders"></div></div>
      </div>

      <!-- POLLS -->
      <div class="adm-panel" id="p-polls">
        <div class="adm-ph"><h1>🗳️ Manage Polls</h1><p>Create election polls with positions and candidates</p></div>
        <button class="adm-btn green" onclick="openPollModal()">+ Create New Poll</button>
        <div id="adm-poll-list" style="margin-top:1.5rem"></div>
      </div>

      <!-- MEMBERS -->
      <div class="adm-panel" id="p-members">
        <div class="adm-ph"><h1>🎓 Participants Directory</h1><p>Add and manage candidate/participant profiles</p></div>
        <button class="adm-btn green" onclick="openMemberModal()">+ Add Participant</button>
        <div id="member-list" style="margin-top:1.5rem"></div>
      </div>

      <!-- TRENDS -->
      <div class="adm-panel" id="p-trends">
        <div class="adm-ph"><h1>📈 Live Vote Trends</h1><p>Real-time vote distribution per position</p></div>
        <div id="trends-wrap"></div>
      </div>

      <!-- VOTERS -->
      <div class="adm-panel" id="p-voters">
        <div class="adm-ph"><h1>👥 Registered Voters</h1><p>All registered student voter accounts</p></div>
        <div class="adm-box" id="voters-body"></div>
      </div>

      <!-- EMAIL ACCESS -->
      <div class="adm-panel" id="p-emailaccess">
        <div class="adm-ph">
          <h1>📧 Email Access Control</h1>
          <p>Only emails matching the UNIMA institutional format are accepted.</p>
        </div>
        <div class="adm-box">
          <h3>📋 Required Email Format</h3>
          <p style="font-size:.8rem;color:#94a3b8;margin-bottom:.85rem">Voters must register with a valid UNIMA institutional email matching the pattern below.</p>
          <div style="background:rgba(14,165,233,.05);border:1px solid rgba(14,165,233,.15);border-radius:10px;padding:1rem;margin-bottom:1rem">
            <div style="font-size:.75rem;color:#fbbf24;font-weight:700;text-transform:uppercase;letter-spacing:.5px;margin-bottom:.75rem">Accepted Format</div>
            <div style="display:flex;flex-wrap:wrap;gap:.4rem;margin-bottom:.75rem">
              <span class="fmt-badge">dept/spec/YY/NNN@unima.ac.mw</span>
              <span class="fmt-badge">bsoc/pps/03/23@unima.ac.mw</span>
              <span class="fmt-badge">bsoc/dem/26/001@unima.ac.mw</span>
            </div>
            <div style="font-size:.78rem;color:#94a3b8;line-height:1.8">
              <strong style="color:#7dd3fc">Pattern:</strong> <code style="color:#a5b4fc">[letters]/[letters]/[2 digits]/[2–3 digits]@unima.ac.mw</code><br>
              <strong style="color:#7dd3fc">dept</strong> = department code (e.g. bsoc) &nbsp;·&nbsp;
              <strong style="color:#7dd3fc">spec</strong> = specialism (e.g. pps, dem) &nbsp;·&nbsp;
              <strong style="color:#7dd3fc">YY</strong> = intake year &nbsp;·&nbsp;
              <strong style="color:#7dd3fc">NNN</strong> = student number
            </div>
          </div>
        </div>
        <div class="adm-box">
          <h3>🔬 Test Email Eligibility</h3>
          <p style="font-size:.8rem;color:#94a3b8;margin-bottom:1rem">Enter any email to check if it would be accepted.</p>
          <input class="adm-input" id="ea-test-email" placeholder="e.g. bsoc/pps/03/23@unima.ac.mw" oninput="testEmailEligibility()">
          <div id="ea-test-result" class="ea-preview"></div>
        </div>
        <div class="adm-box">
          <h3>🚫 Blocked Email Providers</h3>
          <div style="display:flex;gap:.5rem;flex-wrap:wrap" id="ea-blocked-display"></div>
        </div>
      </div>

      <!-- DATABASE & BACKUP -->
      <div class="adm-panel" id="p-database">
        <div class="adm-ph"><h1>🗄️ Database &amp; Backup</h1><p>View, export and email a backup of all election data</p></div>
        <div class="adm-box">
          <h3>📊 Database Summary</h3>
          <div class="stat-cards" style="margin-bottom:0" id="db-summary"></div>
        </div>
        <div class="adm-box">
          <h3>📤 Export &amp; Download</h3>
          <p style="font-size:.8rem;color:#94a3b8;margin-bottom:1rem">Download a full JSON export of all data (voters, votes, polls, members). Store this as your offline backup.</p>
          <div style="display:flex;gap:.75rem;flex-wrap:wrap">
            <button class="adm-btn green" onclick="exportJSON()">⬇ Download JSON Backup</button>
            <button class="adm-btn blue" onclick="exportCSV()">⬇ Download Voters CSV</button>
            <button class="adm-btn blue" onclick="exportResultsCSV()">⬇ Download Results CSV</button>
          </div>
          <div class="db-export-box" id="db-preview-wrap" style="display:none">
            <div style="font-size:.75rem;color:#fbbf24;font-weight:700;margin-bottom:.4rem">Preview (first 500 chars)</div>
            <div class="db-code" id="db-preview-code"></div>
          </div>
        </div>
        <div class="adm-box">
          <h3>📧 Email Backup</h3>
          <p style="font-size:.8rem;color:#94a3b8;margin-bottom:1rem">Send a full election report to the configured admin email. Requires EmailJS settings to be saved in Settings.</p>
          <div style="display:flex;gap:.75rem;margin-bottom:.75rem;flex-wrap:wrap">
            <button class="adm-btn green" onclick="sendBackupEmail()">📨 Send Backup to Admin Email</button>
            <button class="adm-btn blue" onclick="previewReport()">👁 Preview Report</button>
          </div>
          <div id="db-report-prev" style="display:none">
            <div style="font-size:.75rem;color:#fbbf24;font-weight:700;margin-bottom:.4rem">Report Preview</div>
            <div class="db-code" id="db-report-code"></div>
          </div>
        </div>
        <div class="adm-box">
          <h3>🗂️ Raw Database Viewer</h3>
          <p style="font-size:.8rem;color:#94a3b8;margin-bottom:.75rem">Full in-memory state — reference code <code style="color:#a5b4fc">DSE-DB-2601</code></p>
          <button class="adm-btn blue" onclick="showRawDB()">View Raw DB</button>
          <div class="db-code" id="raw-db-code" style="display:none;margin-top:.75rem"></div>
        </div>
      </div>

      <!-- SETTINGS -->
      <div class="adm-panel" id="p-settings">
        <div class="adm-ph"><h1>⚙️ Settings</h1><p>Platform configuration</p></div>
        <div class="adm-box">
          <h3>🔑 Admin Key Management</h3>
          <div class="key-display">
            <span style="font-size:.75rem;color:#94a3b8;flex-shrink:0">Current key:</span>
            <span class="key-val key-mask" id="key-shown">••••••••••</span>
            <button class="adm-btn blue" onclick="toggleKeyReveal()" id="key-reveal-btn">👁 Show</button>
            <button class="adm-btn blue" onclick="copyKey()">📋 Copy</button>
          </div>
          <div style="display:flex;gap:.75rem;margin-top:.5rem">
            <input class="adm-input" id="nk" type="password" placeholder="Enter new admin key" style="flex:1">
            <button class="adm-btn green" onclick="changeKey()">Update Key</button>
          </div>
        </div>
        <div class="adm-box"><h3>💻 Authorised Devices (Max 3)</h3><div id="dev-list"></div><div style="display:flex;gap:.5rem;margin-top:.75rem"><input class="adm-input" id="nd" placeholder="Device ID e.g. PC004" style="flex:1"><button class="adm-btn green" onclick="addDevice()">Add</button></div></div>
        <div class="adm-box">
          <h3>📧 EmailJS Settings (for Backup)</h3>
          <div style="display:grid;grid-template-columns:1fr 1fr;gap:.75rem;margin-bottom:.75rem">
            <div><label class="adm-lbl">Report Email</label><input class="adm-input" id="se" placeholder="admin@unima.ac.mw"></div>
            <div><label class="adm-lbl">EmailJS Service ID</label><input class="adm-input" id="ss" placeholder="service_xxx"></div>
            <div><label class="adm-lbl">Template ID</label><input class="adm-input" id="st" placeholder="template_xxx"></div>
            <div><label class="adm-lbl">Public Key</label><input class="adm-input" id="spk" placeholder="public_key"></div>
          </div>
          <div style="display:flex;gap:.75rem"><button class="adm-btn green" onclick="saveEmail()">Save</button><button class="adm-btn blue" onclick="sendReport()">Send Test</button></div>
        </div>
      </div>
    </div>
  </div>
</div>

<!-- POLL MODAL -->
<div class="modal-bg" id="poll-modal" style="display:none" onclick="if(event.target===this)closePollModal()">
  <div class="modal">
    <h2 id="pm-title">Create Poll</h2>
    <div class="fgrp"><label>Election Title</label><input id="pm-t" placeholder="e.g. UNIMA Demography Society Elections 2026"></div>
    <div class="fgrp"><label>Description</label><input id="pm-d" placeholder="Brief description"></div>
    <div class="fgrp"><label>Banner Image</label><label class="upload-lbl">📷 Upload Banner<input type="file" accept="image/*" style="display:none" onchange="handleBanner(event)"></label><div id="banner-prev" style="margin-top:.5rem"></div></div>
    <div class="fgrp"><label>Status</label><select id="pm-s"><option value="open">Open</option><option value="closed">Closed</option></select></div>
    <div class="section-div">Positions &amp; Candidates</div>
    <div style="display:flex;justify-content:flex-end;margin-bottom:.75rem"><button class="adm-btn green" style="padding:6px 14px;font-size:.78rem" onclick="addPos()">+ Add Position</button></div>
    <div id="pos-fields"></div>
    <div class="modal-actions"><button class="m-cancel" onclick="closePollModal()">Cancel</button><button class="m-save" onclick="savePoll()">Save Poll</button></div>
  </div>
</div>

<!-- MEMBER MODAL -->
<div class="modal-bg" id="mem-modal" style="display:none" onclick="if(event.target===this)closeMemModal()">
  <div class="modal" style="max-width:460px">
    <h2 id="mm-title">Add Participant</h2>
    <div class="mem-photo-wrap">
      <div class="mem-photo-circle" id="mm-photo-circle" onclick="document.getElementById('mm-photo-inp').click()"><span id="mm-photo-init">+</span></div>
      <input type="file" accept="image/*" id="mm-photo-inp" style="display:none" onchange="handleMemPhoto(event)">
      <span style="font-size:.75rem;color:#64748b">Click photo to upload</span>
    </div>
    <div class="modal-row">
      <div class="fgrp"><label>Full Name *</label><input id="mm-n" placeholder="Full name"></div>
      <div class="fgrp"><label>Year of Study</label><input id="mm-y" placeholder="e.g. Year 2"></div>
    </div>
    <div class="fgrp"><label>Position / Role</label><input id="mm-p" placeholder="e.g. President, Treasurer"></div>
    <div class="fgrp"><label>Programme / Department</label><input id="mm-dept" placeholder="e.g. BSc Demography"></div>
    <div class="fgrp"><label>Short Bio</label><textarea id="mm-b" placeholder="Brief description..." style="width:100%;padding:10px 14px;border:1.5px solid #e2e8f0;border-radius:9px;font-size:.85rem;background:#f8fafc;resize:vertical;min-height:80px;outline:none;font-family:inherit;transition:.2s" onfocus="this.style.borderColor='#0ea5e9'" onblur="this.style.borderColor='#e2e8f0'"></textarea></div>
    <div class="modal-actions"><button class="m-cancel" onclick="closeMemModal()">Cancel</button><button class="m-save" onclick="saveMember()">Save Participant</button></div>
  </div>
</div>

<script>
// ── UNIMA EMAIL VALIDATION ─────────────────────────────────────────────
// Pattern: letters/2digits/2-3digits@unima.ac.mw
// e.g. bsoc/03/23@unima.ac.mw or bsoc/25/001@unima.ac.mw
// Accepts any bsoc/...@unima.ac.mw EXCEPT those containing /soc/ or /psy/ in the local part
const UNIMA_PATTERN = /^bsoc\/.+@unima\.ac\.mw$/i;
const UNIMA_EXCLUDED = /\/(soc|psy)\//i;
const BLOCKED_DOMAINS = ['gmail.com','yahoo.com','hotmail.com','outlook.com','icloud.com','live.com','aol.com','protonmail.com','ymail.com'];

function validateEmail(email){
  email = email.trim().toLowerCase();
  if(!email) return {ok:false,msg:'Email is required'};
  const atIdx = email.indexOf('@');
  if(atIdx<1) return {ok:false,msg:'Invalid email — must include @ and domain'};
  const domain = email.substring(atIdx+1);
  if(BLOCKED_DOMAINS.includes(domain)) return {ok:false,msg:`Personal email @${domain} is not permitted. Use your UNIMA email.`};
  if(domain !== 'unima.ac.mw') return {ok:false,msg:`@${domain} is not authorised. Only @unima.ac.mw emails are accepted.`};
  if(!UNIMA_PATTERN.test(email)) return {ok:false,msg:`Invalid format. Required: dept/spec/YY/NN@unima.ac.mw — e.g. bsoc/pps/03/23@unima.ac.mw`};
  return {ok:true,msg:`✅ Valid UNIMA institutional email`};
}

function liveEmailCheck(val){
  const hint=document.getElementById('email-hint'),inp=document.getElementById('re');
  if(!val){hint.className='email-hint';inp.className='';return}
  const r=validateEmail(val);
  hint.className='email-hint show '+(r.ok?'good':'bad');
  hint.textContent=r.msg;inp.className=r.ok?'ok':'err';
}

// ── STATE ─────────────────────────────────────────────────────────────
const _SK = 'dse_v3_2026';
let ST = (() => {
  try {
    const d = localStorage.getItem(_SK);
    return d ? JSON.parse(d) : null;
  } catch(e){ return null; }
})() || {
  polls:[], voters:[], votes:{}, members:[],
  devices:['PC001','PC002','PC003'],
  adminKey:'admin2026',
  email:{e:'',s:'',t:'',pk:''}
};

let cu=null,sels={},editPid=null,editBanner=null,editMid=null,mmPhoto=null,posCtr=0,keyRevealed=false;
const save = () => { try{ localStorage.setItem(_SK, JSON.stringify(ST)); }catch(e){} };
const toast = (m,d=2800) => {
  const el=document.getElementById('toast');
  el.textContent=m;el.classList.add('show');
  clearTimeout(el._t);el._t=setTimeout(()=>el.classList.remove('show'),d);
};

// ── NAV ───────────────────────────────────────────────────────────────
function go(id){
  document.querySelectorAll('.page').forEach(p=>p.classList.remove('active'));
  document.getElementById(id).classList.add('active');window.scrollTo(0,0);
  if(id==='pg-polls'){renderPolls();renderPollsNav()}
  if(id==='pg-home')updateHomeStats();
  if(id==='pg-admin')refreshAdmin();
  if(id==='pg-participants')renderParticipants();
}
function updateHomeStats(){
  document.getElementById('hs-p').textContent=ST.polls.filter(p=>p.status==='open').length;
  document.getElementById('hs-v').textContent=ST.voters.length;
  document.getElementById('hs-c').textContent=Object.values(ST.votes).reduce((a,v)=>a+Object.keys(v).length,0);
}
function renderPollsNav(){
  const n=document.getElementById('polls-nav-acts');
  n.innerHTML=cu?`<span style="color:rgba(255,255,255,.75);font-size:.84rem;font-weight:600">👋 ${cu.name.split(' ')[0]}</span><button class="nbtn" onclick="cu=null;go('pg-home')">Logout</button>`:`<button class="nbtn" onclick="go('pg-home')">Home</button><button class="nbtn primary" onclick="go('pg-register')">Register</button>`;
}

// ── AUTH ──────────────────────────────────────────────────────────────
function doReg(){
  const n=document.getElementById('rn').value.trim(),
        e=document.getElementById('re').value.trim().toLowerCase(),
        y=document.getElementById('ry').value,
        p=document.getElementById('rp').value,
        al=document.getElementById('reg-alert');
  al.className='auth-err';
  if(!n||!e||!y||!p){al.className='auth-err e';al.textContent='Please fill in all fields';return}
  const vr=validateEmail(e);
          if(!vr.ok){al.className='auth-err e';al.textContent=vr.msg;return}
  if(ST.voters.find(v=>v.email===e)){al.className='auth-err e';al.textContent='This email is already registered';return}

  const voter={id:'v_'+Date.now(),name:n,email:e,pass:p,year:y,reg:new Date().toISOString()};
  ST.voters.push(voter);save();
  cu=voter;toast('Welcome, '+n+'! You can now vote.');go('pg-polls');
}
function doLogin(){
  const e=document.getElementById('le').value.trim().toLowerCase(),
        p=document.getElementById('lp').value,
        al=document.getElementById('login-alert');
  al.className='auth-err';
  const v=ST.voters.find(x=>x.email===e&&x.pass===p);
  if(!v){al.className='auth-err e';al.textContent='Invalid email or password';return}
  cu=v;toast('Welcome back, '+v.name);go('pg-polls');
}
function doAdmLogin(){
  const k=document.getElementById('ak').value,
        pc=document.getElementById('apc').value.trim(),
        al=document.getElementById('adm-login-alert');
  al.className='auth-err';
  if(k!==ST.adminKey){al.className='auth-err e';al.textContent='Invalid admin key';return}
  if(!ST.devices.includes(pc)){al.className='auth-err e';al.textContent='Device not authorised';return}
  go('pg-admin');
}

// ── ADMIN KEY ─────────────────────────────────────────────────────────
function toggleKeyReveal(){
  keyRevealed=!keyRevealed;
  const el=document.getElementById('key-shown'),btn=document.getElementById('key-reveal-btn');
  el.textContent=keyRevealed?ST.adminKey:'••••••••••';
  el.classList.toggle('key-mask',!keyRevealed);
  btn.textContent=keyRevealed?'🙈 Hide':'👁 Show';
}
function copyKey(){navigator.clipboard.writeText(ST.adminKey).then(()=>toast('Admin key copied')).catch(()=>toast('Key: '+ST.adminKey))}
function changeKey(){
  const k=document.getElementById('nk').value.trim();if(!k){toast('Enter a new key');return}
  ST.adminKey=k;save();document.getElementById('nk').value='';
  keyRevealed=false;
  document.getElementById('key-shown').textContent='••••••••••';
  document.getElementById('key-shown').classList.add('key-mask');
  document.getElementById('key-reveal-btn').textContent='👁 Show';
  toast('Admin key updated');
}

// ── PARTICIPANTS ──────────────────────────────────────────────────────
function renderParticipants(){
  const positions=[...new Set(ST.members.map(m=>m.position||'General'))];
  document.getElementById('parti-filter').innerHTML=`<button class="pfbtn on" onclick="filterPart('all',this)">All</button>`+positions.map(p=>`<button class="pfbtn" onclick="filterPart('${p}',this)">${p}</button>`).join('');
  renderPartGrid('all');
}
function filterPart(pos,btn){document.querySelectorAll('.pfbtn').forEach(b=>b.classList.remove('on'));btn.classList.add('on');renderPartGrid(pos)}
function renderPartGrid(pos){
  const grid=document.getElementById('parti-grid');
  const mems=pos==='all'?ST.members:ST.members.filter(m=>(m.position||'General')===pos);
  if(!mems.length){grid.innerHTML='<p style="color:rgba(255,255,255,.5);grid-column:1/-1;text-align:center;padding:3rem">No participants added yet.</p>';return}
  grid.innerHTML=mems.map(m=>{const i=m.name.split(' ').map(n=>n[0]).join('').substring(0,2).toUpperCase();return`<div class="pcard">${m.photo?`<img src="${m.photo}" class="pcard-photo">`:`<div class="pcard-photo-ph">${i}</div>`}<div class="pcard-body"><div class="pcard-name">${m.name}</div><div class="pcard-pos">${m.position||''}</div><div class="pcard-yr">${[m.year,m.dept].filter(Boolean).join(' · ')}</div>${m.bio?`<div class="pcard-bio">${m.bio}</div>`:''}</div></div>`}).join('');
}

// ── POLLS ─────────────────────────────────────────────────────────────
function grpByPos(cands){const g={};cands.forEach(c=>{const p=c.position||'General';if(!g[p])g[p]=[];g[p].push(c)});return g}
function getUserVote(pid){if(!cu)return null;return(ST.votes[pid]||{})[cu.email]||null}
function renderPolls(){
  const g=document.getElementById('polls-grid');
  if(!ST.polls.length){g.innerHTML='<p style="color:rgba(255,255,255,.6);grid-column:1/-1;text-align:center;padding:3rem">No elections created yet.</p>';return}
  g.innerHTML=ST.polls.map(p=>buildPollCard(p)).join('');
}
function buildPollCard(poll){
  const uv=getUserVote(poll.id),voted=uv!==null;
  const totalV=Object.keys(ST.votes[poll.id]||{}).length;
  const banner=poll.banner?`<img src="${poll.banner}" class="poll-banner">`:`<div class="poll-banner-ph"><div class="poll-banner-icon">🎓</div></div>`;
  const groups=grpByPos(poll.candidates),posKeys=Object.keys(groups);
  const sel=sels[poll.id]||{};
  let posHTML='';
  posKeys.forEach(pos=>{
    const cands=groups[pos],done=voted||(sel[pos]!==undefined);
    const rows=cands.map(c=>{
      const cv=ST.votes[poll.id]?Object.values(ST.votes[poll.id]).map(x=>x[pos]).filter(v=>v===c.id).length:0;
      const tot=ST.votes[poll.id]?Object.values(ST.votes[poll.id]).filter(x=>x[pos]).length:0;
      const pct=tot?Math.round(cv/tot*100):0;
      const picked=voted?(uv[pos]===c.id):(sel[pos]===c.id);
      const maxV=Math.max(...cands.map(x=>ST.votes[poll.id]?Object.values(ST.votes[poll.id]).map(v=>v[pos]).filter(v2=>v2===x.id).length:0));
      const isWin=voted&&cv===maxV&&cv>0;
      const inits=c.name.split(' ').map(n=>n[0]).join('').substring(0,2).toUpperCase();
      return`<div class="cand-row${picked?' picked':''}" onclick="pickCand('${poll.id}','${pos}','${c.id}')"><div class="cand-ava">${c.photo?`<img src="${c.photo}">`:(isWin?'👑':inits)}</div><div class="cand-info"><div class="cand-name">${c.name}</div><div class="cand-role">${c.position||pos}</div>${c.year?`<span class="cand-yr">${c.year}</span>`:''}${c.bio&&!voted?`<div class="cand-bio">${c.bio}</div>`:''}${voted?`<div class="res-bar"><div class="res-fill" style="width:${pct}%"></div></div><div class="res-pct">${cv} vote${cv!==1?'s':''} · ${pct}%${isWin?' · 🏆 Leading':''}</div>`:''}</div><div class="cand-tick">${picked?'✓':''}</div></div>`;
    }).join('');
    posHTML+=`<div class="pos-group${done?' pos-done':''}" id="pg-${poll.id}-${pos.replace(/\W/g,'_')}"><div class="pos-head"><span class="pos-head-title">🏅 ${pos}</span><span class="pos-req">${done?(voted?'✓ Voted':'✓ Selected'):'Required'}</span></div><div class="cands">${rows}</div></div>`;
  });
  const dots=posKeys.map(pos=>`<div class="dot${voted||(sel[pos]!==undefined)?' done':''}"></div>`).join('');
  const foot=poll.status==='closed'?`<button class="vote-btn" disabled>Election Closed</button>`:voted?`<div class="voted-box">✅ Your votes have been recorded successfully</div>`:cu?`<div class="warn-box" id="wb-${poll.id}">⚠️ Please select a candidate for all positions</div><div class="prog-row">${dots}<span style="margin-left:4px">${Object.keys(sel).length}/${posKeys.length} positions selected</span></div><button class="vote-btn active" onclick="castVote('${poll.id}','${encodeURIComponent(JSON.stringify(posKeys))}')">Submit All Votes</button>`:`<button class="vote-btn active" onclick="go('pg-login')">Login to Vote</button>`;
  return`<div class="poll-card" id="card-${poll.id}">${banner}<div class="poll-body"><div class="poll-meta"><span class="status-badge s-${poll.status}">${poll.status==='open'?'● Open':'■ Closed'}</span><span class="poll-vtotal">${totalV} voter${totalV!==1?'s':''}</span></div><div class="poll-title-text">${poll.title}</div><div class="poll-desc-text">${poll.desc||'Cast your votes for all positions below'}</div>${posHTML}</div><div class="vote-area">${foot}</div></div>`;
}
function pickCand(pid,pos,cid){
  if(!cu){go('pg-login');return}
  if(getUserVote(pid)){toast('You already voted');return}
  if(ST.polls.find(p=>p.id===pid)?.status==='closed'){toast('Election is closed');return}
  if(!sels[pid])sels[pid]={};sels[pid][pos]=cid;renderPolls();
}
function castVote(pid,posKeysEnc){
  if(!cu){go('pg-login');return}
  const posKeys=JSON.parse(decodeURIComponent(posKeysEnc));
  const sel=sels[pid]||{},skipped=posKeys.filter(p=>sel[p]===undefined);
  if(skipped.length){const wb=document.getElementById('wb-'+pid);if(wb){wb.textContent='⚠️ Please select candidates for: '+skipped.join(', ');wb.classList.add('show')}return}
  if(!ST.votes[pid])ST.votes[pid]={};
  ST.votes[pid][cu.email]=sel;
  delete sels[pid];save();toast('🎉 Votes submitted!');renderPolls();
}

// ── ADMIN ─────────────────────────────────────────────────────────────
function refreshAdmin(){renderStats();renderAdmPolls();renderTrends();renderVoters();renderMemberList();renderDevList();loadEmailSet();renderEmailAccessPanel();renderDBPanel()}
function showPanel(id){
  document.querySelectorAll('.adm-panel').forEach(p=>p.classList.remove('on'));
  document.getElementById('p-'+id).classList.add('on');
  document.querySelectorAll('.adm-nav-item').forEach(n=>{n.classList.remove('on');if(n.dataset.p===id)n.classList.add('on')});
  if(id==='trends')renderTrends();
  if(id==='voters')renderVoters();
  if(id==='members')renderMemberList();
  if(id==='emailaccess')renderEmailAccessPanel();
  if(id==='database')renderDBPanel();
  if(id==='settings'){loadEmailSet();renderDevList();keyRevealed=false;document.getElementById('key-shown').textContent='••••••••••';document.getElementById('key-shown').classList.add('key-mask');document.getElementById('key-reveal-btn').textContent='👁 Show';}
}
function renderStats(){
  document.getElementById('st-po').textContent=ST.polls.filter(p=>p.status==='open').length;
  document.getElementById('st-vt').textContent=Object.values(ST.votes).reduce((a,v)=>a+Object.keys(v).length,0);
  document.getElementById('st-vr').textContent=ST.voters.length;
  document.getElementById('st-ca').textContent=ST.polls.reduce((a,p)=>a+p.candidates.length,0);
  document.getElementById('st-mb').textContent=ST.members.length;
  const lc=document.getElementById('ov-leaders');const rows=[];
  ST.polls.forEach(poll=>{Object.entries(grpByPos(poll.candidates)).forEach(([pos,cands])=>{const w=getWinner(poll,pos,cands);if(w)rows.push(`<div style="display:flex;align-items:center;gap:.75rem;padding:.45rem 0;border-bottom:1px solid #1a2540"><span>👑</span><span style="font-size:.85rem;color:#e2e8f0"><strong>${w.name}</strong> leads <em>${pos}</em> — ${w.votes} vote${w.votes!==1?'s':''}</span></div>`)})});
  lc.innerHTML=rows.length?rows.join(''):'<p style="color:#94a3b8">No votes cast yet.</p>';
}
function getWinner(poll,pos,cands){
  if(!ST.votes[poll.id])return null;
  let max=0,winner=null;
  cands.forEach(c=>{const cv=Object.values(ST.votes[poll.id]).map(uv=>uv[pos]).filter(v=>v===c.id).length;if(cv>max){max=cv;winner={...c,votes:cv}}});
  return winner;
}
function renderAdmPolls(){
  const c=document.getElementById('adm-poll-list');
  c.innerHTML=ST.polls.length?ST.polls.map(p=>`<div class="poll-row"><span class="status-badge s-${p.status}" style="flex-shrink:0">${p.status}</span><span class="pt">${p.title}</span><span style="color:#94a3b8;font-size:.78rem;white-space:nowrap">${p.candidates.length} cands · ${Object.keys(ST.votes[p.id]||{}).length} voters</span><div style="display:flex;gap:.5rem"><button class="adm-btn blue" onclick="openPollModal('${p.id}')">Edit</button><button class="adm-btn red" onclick="deletePoll('${p.id}')">Delete</button></div></div>`).join(''):'<p style="color:#94a3b8">No polls yet.</p>';
}
function renderTrends(){
  const c=document.getElementById('trends-wrap');
  c.innerHTML=ST.polls.map(poll=>{
    const sections=Object.entries(grpByPos(poll.candidates)).map(([pos,cands])=>{
      const total=ST.votes[poll.id]?Object.values(ST.votes[poll.id]).filter(uv=>uv[pos]).length:0;
      return`<div style="margin-bottom:1.25rem"><div style="font-size:.75rem;font-weight:700;color:#fbbf24;text-transform:uppercase;letter-spacing:.4px;margin-bottom:.6rem">🏅 ${pos} · ${total} vote${total!==1?'s':''}</div>${cands.map(c=>{const cv=ST.votes[poll.id]?Object.values(ST.votes[poll.id]).map(uv=>uv[pos]).filter(v=>v===c.id).length:0;const pct=total?Math.round(cv/total*100):0;const maxV=Math.max(...cands.map(x=>ST.votes[poll.id]?Object.values(ST.votes[poll.id]).map(uv=>uv[pos]).filter(v=>v===x.id).length:0));return`<div class="trend-bar"><div class="trend-nm">${cv===maxV&&cv>0?'👑 ':''}${c.name}</div><div class="trend-track"><div class="trend-fill" style="width:${pct}%">${pct>15?pct+'%':''}</div></div><div class="trend-pct">${pct}%</div></div>`}).join('')}</div>`;
    }).join('');
    return`<div class="adm-box"><h3>${poll.title}</h3>${sections}</div>`;
  }).join('')||'<p style="color:#94a3b8">No polls yet.</p>';
}
function renderVoters(){
  document.getElementById('voters-body').innerHTML=ST.voters.length?`<table style="width:100%;border-collapse:collapse;font-size:.82rem"><thead><tr style="border-bottom:1px solid #1a2540">${['Name','Email','Year','Votes Cast'].map(h=>`<th style="padding:.5rem .75rem;color:#94a3b8;text-align:left;font-weight:600">${h}</th>`).join('')}</tr></thead><tbody>${ST.voters.map(v=>`<tr style="border-bottom:1px solid #1a2540"><td style="padding:.5rem .75rem;color:#e2e8f0">${v.name}</td><td style="padding:.5rem .75rem;color:#94a3b8">${v.email}</td><td style="padding:.5rem .75rem;color:#38bdf8">${v.year||'—'}</td><td style="padding:.5rem .75rem;color:#0ea5e9;font-weight:700">${Object.values(ST.votes).filter(pv=>pv[v.email]).length}</td></tr>`).join('')}</tbody></table>`:'<p style="color:#94a3b8">No registered voters yet.</p>';
}

// ── EMAIL ACCESS ──────────────────────────────────────────────────────
function renderEmailAccessPanel(){
  document.getElementById('ea-blocked-display').innerHTML=BLOCKED_DOMAINS.map(d=>`<span style="background:rgba(239,68,68,.1);border:1px solid rgba(239,68,68,.25);color:#f87171;padding:4px 12px;border-radius:8px;font-size:.78rem;font-weight:700">🚫 @${d}</span>`).join('');
}
function testEmailEligibility(){
  const email=document.getElementById('ea-test-email').value.trim();
  const res=document.getElementById('ea-test-result');
  if(!email){res.className='ea-preview';return}
  const r=validateEmail(email);
  res.className='ea-preview show '+(r.ok?'ok':'bad');res.textContent=r.msg;
}

// ── DATABASE & BACKUP ─────────────────────────────────────────────────
function renderDBPanel(){
  const totalVotesCast=Object.values(ST.votes).reduce((a,v)=>a+Object.keys(v).length,0);
  document.getElementById('db-summary').innerHTML=`
    <div class="sc"><div class="sv">${ST.voters.length}</div><div class="sl">Voters</div></div>
    <div class="sc"><div class="sv">${totalVotesCast}</div><div class="sl">Votes Cast</div></div>
    <div class="sc"><div class="sv">${ST.polls.length}</div><div class="sl">Polls</div></div>
    <div class="sc"><div class="sv">${ST.members.length}</div><div class="sl">Participants</div></div>
    <div class="sc"><div class="sv">${ST.polls.reduce((a,p)=>a+p.candidates.length,0)}</div><div class="sl">Candidates</div></div>`;
}
function buildExportData(){
  return {
    meta:{exported:new Date().toISOString(),system:'DSE-2601',version:'v3'},
    polls:ST.polls.map(p=>({...p,banner:'[image_data]'})),
    voters:ST.voters.map(v=>({id:v.id,name:v.name,email:v.email,year:v.year,reg:v.reg})),
    votes:ST.votes,
    members:ST.members.map(m=>({...m,photo:'[image_data]'}))
  };
}
function exportJSON(){
  const data=JSON.stringify(buildExportData(),null,2);
  const blob=new Blob([data],{type:'application/json'});
  const url=URL.createObjectURL(blob);
  const a=document.createElement('a');a.href=url;a.download='DSE_backup_'+new Date().toISOString().slice(0,10)+'.json';a.click();
  URL.revokeObjectURL(url);
  const prev=document.getElementById('db-preview-wrap'),code=document.getElementById('db-preview-code');
  prev.style.display='block';code.textContent=data.substring(0,500)+'...';
  toast('JSON backup downloaded');
}
function exportCSV(){
  let csv='ID,Name,Email,Year,Registered,Votes Cast\n';
  ST.voters.forEach(v=>{
    const vc=Object.values(ST.votes).filter(pv=>pv[v.email]).length;
    csv+=`"${v.id}","${v.name}","${v.email}","${v.year||''}","${v.reg||''}","${vc}"\n`;
  });
  const blob=new Blob([csv],{type:'text/csv'});
  const url=URL.createObjectURL(blob);
  const a=document.createElement('a');a.href=url;a.download='DSE_voters_'+new Date().toISOString().slice(0,10)+'.csv';a.click();
  URL.revokeObjectURL(url);toast('Voters CSV downloaded');
}
function exportResultsCSV(){
  let csv='Poll,Position,Candidate,Votes,Percentage\n';
  ST.polls.forEach(poll=>{
    Object.entries(grpByPos(poll.candidates)).forEach(([pos,cands])=>{
      const total=ST.votes[poll.id]?Object.values(ST.votes[poll.id]).filter(uv=>uv[pos]).length:0;
      cands.forEach(c=>{
        const cv=ST.votes[poll.id]?Object.values(ST.votes[poll.id]).map(uv=>uv[pos]).filter(v=>v===c.id).length:0;
        const pct=total?Math.round(cv/total*100):0;
        csv+=`"${poll.title}","${pos}","${c.name}","${cv}","${pct}%"\n`;
      });
    });
  });
  const blob=new Blob([csv],{type:'text/csv'});
  const url=URL.createObjectURL(blob);
  const a=document.createElement('a');a.href=url;a.download='DSE_results_'+new Date().toISOString().slice(0,10)+'.csv';a.click();
  URL.revokeObjectURL(url);toast('Results CSV downloaded');
}
function buildReport(){
  let r=`UNIMA DEMOGRAPHY SOCIETY\nELECTIONS REPORT 2026\n`;
  r+=`Generated: ${new Date().toLocaleString()}\n`;
  r+=`Reference: DSE-2601\n${'='.repeat(52)}\n\n`;
  r+=`SUMMARY\nRegistered Voters: ${ST.voters.length} | Total Votes Cast: ${Object.values(ST.votes).reduce((a,v)=>a+Object.keys(v).length,0)} | Participants: ${ST.members.length}\n\n`;
  ST.polls.forEach(p=>{
    r+=`POLL: ${p.title.toUpperCase()}\nStatus: ${p.status} | Voters: ${Object.keys(ST.votes[p.id]||{}).length}\n\n`;
    Object.entries(grpByPos(p.candidates)).forEach(([pos,cands])=>{
      const total=ST.votes[p.id]?Object.values(ST.votes[p.id]).filter(uv=>uv[pos]).length:0;
      r+=`  ${pos.toUpperCase()} (${total} votes)\n`;
      cands.forEach(c=>{
        const cv=ST.votes[p.id]?Object.values(ST.votes[p.id]).map(uv=>uv[pos]).filter(v=>v===c.id).length:0;
        r+=`    - ${c.name}: ${cv} vote${cv!==1?'s':''} (${total?Math.round(cv/total*100):0}%)\n`;
      });
      r+='\n';
    });
  });
  r+=`\nREGISTERED VOTERS\n`;
  ST.voters.forEach((v,i)=>{ r+=`  ${i+1}. ${v.name} | ${v.email} | ${v.year||'N/A'} | Registered: ${v.reg?new Date(v.reg).toLocaleDateString():''}\n`; });
  return r;
}
function previewReport(){
  const el=document.getElementById('db-report-prev'),code=document.getElementById('db-report-code');
  el.style.display='block';code.textContent=buildReport();
}
function showRawDB(){
  const el=document.getElementById('raw-db-code');
  el.style.display=el.style.display==='none'?'block':'none';
  if(el.style.display==='block'){
    const safe=JSON.parse(JSON.stringify(ST));
    (safe.polls||[]).forEach(p=>{if(p.banner)p.banner='[image_data]'});
    (safe.members||[]).forEach(m=>{if(m.photo)m.photo='[image_data]'});
    el.textContent=JSON.stringify(safe,null,2);
  }
}
async function sendBackupEmail(){
  const s=ST.email;
  if(!s.s||!s.t||!s.pk||!s.e){toast('Configure EmailJS settings in Settings first');return}
  try{
    if(!window.emailjs){
      const sc=document.createElement('script');sc.src='https://cdn.jsdelivr.net/npm/@emailjs/browser@4/dist/email.min.js';document.head.appendChild(sc);await new Promise(r=>sc.onload=r);
    }
    emailjs.init(s.pk);
    await emailjs.send(s.s,s.t,{to_email:s.e,subject:'DS Elections 2026 — Database Backup '+new Date().toLocaleDateString(),message:buildReport()});
    toast('Backup email sent to '+s.e);
  }catch(e){toast('Email failed: '+e.message)}
}
async function sendReport(){
  await sendBackupEmail();
}

// ── MEMBERS ───────────────────────────────────────────────────────────
function renderMemberList(){
  const c=document.getElementById('member-list');
  c.innerHTML=ST.members.length?ST.members.map(m=>{const i=m.name.split(' ').map(n=>n[0]).join('').substring(0,2).toUpperCase();return`<div class="member-card"><div class="m-ava">${m.photo?`<img src="${m.photo}">`:`${i}`}</div><div class="m-info"><div class="m-name">${m.name}</div><div class="m-pos">${m.position||''}</div><div class="m-yr">${[m.year,m.dept].filter(Boolean).join(' · ')}</div>${m.bio?`<div class="m-bio">${m.bio}</div>`:''}</div><div style="display:flex;gap:.5rem;flex-shrink:0"><button class="adm-btn blue" onclick="openMemberModal('${m.id}')">Edit</button><button class="adm-btn red" onclick="deleteMember('${m.id}')">Remove</button></div></div>`}).join(''):'<p style="color:#94a3b8">No participants added yet.</p>';
}
function openMemberModal(id=null){
  editMid=id;mmPhoto=null;
  document.getElementById('mm-title').textContent=id?'Edit Participant':'Add Participant';
  const circle=document.getElementById('mm-photo-circle');
  if(id){const m=ST.members.find(x=>x.id===id);document.getElementById('mm-n').value=m.name||'';document.getElementById('mm-y').value=m.year||'';document.getElementById('mm-p').value=m.position||'';document.getElementById('mm-dept').value=m.dept||'';document.getElementById('mm-b').value=m.bio||'';circle.innerHTML=m.photo?`<img src="${m.photo}">`:`<span>${m.name.split(' ').map(n=>n[0]).join('').substring(0,2).toUpperCase()}</span>`;mmPhoto=m.photo||null}
  else{['mm-n','mm-y','mm-p','mm-dept','mm-b'].forEach(i=>document.getElementById(i).value='');circle.innerHTML='<span id="mm-photo-init">+</span>';mmPhoto=null}
  document.getElementById('mem-modal').style.display='flex';
}
function closeMemModal(){document.getElementById('mem-modal').style.display='none'}
function handleMemPhoto(e){const f=e.target.files[0];if(!f)return;const r=new FileReader();r.onload=ev=>{mmPhoto=ev.target.result;document.getElementById('mm-photo-circle').innerHTML=`<img src="${mmPhoto}">`;};r.readAsDataURL(f)}
function saveMember(){
  const name=document.getElementById('mm-n').value.trim();if(!name){toast('Name is required');return}
  const mem={id:editMid||'m_'+Date.now(),name,year:document.getElementById('mm-y').value.trim(),position:document.getElementById('mm-p').value.trim(),dept:document.getElementById('mm-dept').value.trim(),bio:document.getElementById('mm-b').value.trim(),photo:mmPhoto};
  if(editMid){const i=ST.members.findIndex(x=>x.id===editMid);ST.members[i]=mem}else ST.members.push(mem);
  save();closeMemModal();renderMemberList();renderStats();toast('Participant saved!');
}
function deleteMember(id){if(!confirm('Remove this participant?'))return;ST.members=ST.members.filter(m=>m.id!==id);save();renderMemberList();renderStats();toast('Participant removed')}

// ── POLLS MODAL ───────────────────────────────────────────────────────
function openPollModal(id=null){
  editPid=id;editBanner=null;posCtr=0;
  document.getElementById('pm-title').textContent=id?'Edit Poll':'Create Poll';
  document.getElementById('banner-prev').innerHTML='';document.getElementById('pos-fields').innerHTML='';
  if(id){const p=ST.polls.find(x=>x.id===id);document.getElementById('pm-t').value=p.title;document.getElementById('pm-d').value=p.desc||'';document.getElementById('pm-s').value=p.status;editBanner=p.banner||null;if(p.banner)document.getElementById('banner-prev').innerHTML=`<img src="${p.banner}" style="width:100%;height:70px;object-fit:cover;border-radius:8px">`;const groups=grpByPos(p.candidates);Object.entries(groups).forEach(([pos,cands])=>addPos(pos,cands))}
  else{document.getElementById('pm-t').value='';document.getElementById('pm-d').value='';document.getElementById('pm-s').value='open';addPos('President',[]);addPos('Vice President',[])}
  document.getElementById('poll-modal').style.display='flex';
}
function closePollModal(){document.getElementById('poll-modal').style.display='none'}
function addPos(posName='',cands=[]){
  const pid='pos'+posCtr++;const div=document.createElement('div');div.dataset.pid=pid;
  div.style.cssText='background:#f8fafc;border:1.5px solid #e2e8f0;border-radius:12px;padding:.875rem;margin-bottom:.75rem';
  div.innerHTML=`<div style="display:flex;gap:.5rem;margin-bottom:.75rem;align-items:center"><input placeholder="Position name" value="${posName}" data-f="pn" style="flex:1;padding:7px 10px;border:1.5px solid #e2e8f0;border-radius:7px;font-size:.85rem;font-weight:700;outline:none"><button onclick="this.closest('[data-pid]').remove()" style="background:#fee2e2;color:#dc2626;border:none;border-radius:7px;padding:6px 10px;cursor:pointer;flex-shrink:0">✕</button></div><div data-cr></div><button onclick="addCandRow(this)" style="background:rgba(14,165,233,.08);color:#0284c7;border:1px dashed #0ea5e9;border-radius:7px;padding:5px 12px;cursor:pointer;font-size:.78rem;font-weight:700;margin-top:.5rem;width:100%">+ Add Candidate</button>`;
  if(cands.length)cands.forEach(c=>addCandRow(div.querySelector('button'),c));else{addCandRow(div.querySelector('button'));addCandRow(div.querySelector('button'))}
  document.getElementById('pos-fields').appendChild(div);
}
function addCandRow(btn,c=null){
  const posDiv=btn.closest('[data-pid]');const cr=posDiv.querySelector('[data-cr]');
  const cid=c?c.id:'c_'+Date.now()+'_'+Math.random().toString(36).substr(2,4);
  const row=document.createElement('div');row.className='cand-edit-row';row.dataset.cid=cid;
  const ava=c&&c.photo?`<img src="${c.photo}" style="width:100%;height:100%;object-fit:cover">`:'📷';
  row.innerHTML=`<label class="photo-edit" title="Upload photo">${ava}<input type="file" accept="image/*" style="display:none" onchange="handleCandPh(event,'${cid}')"></label><input class="n" placeholder="Full name" value="${c?c.name:''}" data-f="n"><input class="y" placeholder="Year" value="${c&&c.year?c.year:''}" data-f="y"><input class="b" placeholder="Short bio" value="${c&&c.bio?c.bio:''}" data-f="b"><button class="rem-btn" onclick="this.parentElement.remove()">✕</button>`;
  cr.appendChild(row);
}
function handleCandPh(e,cid){const f=e.target.files[0];if(!f)return;const r=new FileReader();r.onload=ev=>{const el=document.querySelector(`[data-cid="${cid}"] .photo-edit`);if(el)el.innerHTML=`<img src="${ev.target.result}" style="width:100%;height:100%;object-fit:cover"><input type="file" accept="image/*" style="display:none" onchange="handleCandPh(event,'${cid}')">`;};r.readAsDataURL(f)}
function handleBanner(e){const f=e.target.files[0];if(!f)return;const r=new FileReader();r.onload=ev=>{editBanner=ev.target.result;document.getElementById('banner-prev').innerHTML=`<img src="${editBanner}" style="width:100%;height:70px;object-fit:cover;border-radius:8px">`};r.readAsDataURL(f)}
function savePoll(){
  const title=document.getElementById('pm-t').value.trim();if(!title){toast('Poll title required');return}
  const candidates=[];
  document.querySelectorAll('#pos-fields [data-pid]').forEach(posDiv=>{
    const posName=posDiv.querySelector('[data-f="pn"]').value.trim()||'General';
    posDiv.querySelectorAll('[data-cid]').forEach(row=>{const n=row.querySelector('[data-f="n"]').value.trim(),y=row.querySelector('[data-f="y"]').value.trim(),b=row.querySelector('[data-f="b"]').value.trim(),img=row.querySelector('.photo-edit img');if(n)candidates.push({id:row.dataset.cid,name:n,position:posName,year:y,bio:b,photo:img?img.src:''})});
  });
  if(!candidates.length){toast('Add at least one candidate');return}
  const poll={id:editPid||'pl_'+Date.now(),title,desc:document.getElementById('pm-d').value.trim(),status:document.getElementById('pm-s').value,candidates,banner:editBanner,created:new Date().toISOString()};
  if(editPid){const i=ST.polls.findIndex(p=>p.id===editPid);ST.polls[i]={...ST.polls[i],...poll,banner:editBanner||ST.polls[i].banner}}else ST.polls.push(poll);
  save();closePollModal();renderAdmPolls();renderStats();toast('Poll saved!');
}
function deletePoll(id){if(!confirm('Delete this poll?'))return;ST.polls=ST.polls.filter(p=>p.id!==id);delete ST.votes[id];save();renderAdmPolls();renderStats();toast('Poll deleted')}

// ── SETTINGS ──────────────────────────────────────────────────────────
function renderDevList(){document.getElementById('dev-list').innerHTML=ST.devices.map((d,i)=>`<div class="dev-row"><span class="did">💻 ${d}</span><button class="adm-btn red" onclick="removeDev(${i})">Remove</button></div>`).join('')}
function addDevice(){const v=document.getElementById('nd').value.trim();if(!v)return;if(ST.devices.length>=3){toast('Max 3 devices');return}if(ST.devices.includes(v)){toast('Already added');return}ST.devices.push(v);save();document.getElementById('nd').value='';renderDevList();toast('Device added')}
function removeDev(i){ST.devices.splice(i,1);save();renderDevList()}
function loadEmailSet(){document.getElementById('se').value=ST.email.e||'';document.getElementById('ss').value=ST.email.s||'';document.getElementById('st').value=ST.email.t||'';document.getElementById('spk').value=ST.email.pk||''}
function saveEmail(){ST.email={e:document.getElementById('se').value.trim(),s:document.getElementById('ss').value.trim(),t:document.getElementById('st').value.trim(),pk:document.getElementById('spk').value.trim()};save();toast('Email settings saved')}

updateHomeStats();
</script>
</body>
</html>
