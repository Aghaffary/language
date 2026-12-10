<!DOCTYPE html>
<html lang="en" dir="ltr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, viewport-fit=cover">
<meta name="theme-color" content="#07060f">
<meta name="referrer" content="no-referrer">
<title>Language</title>
<style>
/* ============ RESET ============ */
*{margin:0;padding:0;box-sizing:border-box;-webkit-tap-highlight-color:transparent;}
:root{
  --bg:#07060f;
  --accent:#8b7cff;
  --accent-soft:#5c4bd6;
  --success:#4dd4c6;
  --danger:#ff7096;
  --text:#eef0ff;
  --muted:rgba(238,240,255,.5);
  --dim:rgba(238,240,255,.3);
  --border:rgba(255,255,255,.09);
  --border-strong:rgba(255,255,255,.18);
}
[hidden]{display:none !important;}
html,body{height:100%;}
body{
  font-family:"Segoe UI",system-ui,-apple-system,"Vazirmatn",Tahoma,sans-serif;
  color:var(--text);background:var(--bg);
  overflow:hidden;user-select:none;-webkit-user-select:none;
  line-height:1.4;
}

/* ============ BACKGROUND ============ */
#bg{
  position:fixed;inset:0;z-index:0;
  background:
    radial-gradient(circle at 20% 15%, rgba(139,124,255,.22) 0%, transparent 50%),
    radial-gradient(circle at 85% 90%, rgba(77,212,198,.14) 0%, transparent 55%),
    #07060f;
}
#bg::before,#bg::after{
  content:"";position:absolute;border-radius:50%;
  filter:blur(48px);opacity:.28;animation:none;
}
#bg::before{width:55vmax;height:55vmax;background:#6b52ff;top:-25vmax;left:-15vmax;}
#bg::after{width:50vmax;height:50vmax;background:#3fbbaa;bottom:-22vmax;right:-18vmax;animation-direction:reverse;animation-duration:30s;}
@keyframes float{50%{transform:none;}}

/* ============ SCREENS ============ */
.screen{
  position:fixed;inset:0;z-index:2;
  display:none;flex-direction:column;align-items:center;
  gap:16px;padding:28px 20px;overflow-y:auto;overflow-x:hidden;
}
.screen.active{display:flex;animation:screenIn .4s ease;justify-content:center;}
#screen-puzzle.active,#screen-memory.active,#screen-match.active,#screen-lesson.active{
  justify-content:flex-start;padding-top:76px;
}
@keyframes screenIn{from{opacity:0;transform:translateY(14px);}to{opacity:1;transform:none;}}

/* ============ TYPOGRAPHY ============ */
.title{
  font-size:calc((clamp(38px,10vw,72px)) * var(--game-font-scale,1));font-weight:900;
  letter-spacing:-2.5px;line-height:1;text-align:center;
  background:linear-gradient(120deg,#fff 20%,#a99bff 60%,#4dd4c6 100%);
  -webkit-background-clip:text;background-clip:text;color:transparent;
  filter:drop-shadow(0 12px 40px rgba(139,124,255,.45));
}
.page-title{
  font-size:calc((clamp(24px,6vw,38px)) * var(--game-font-scale,1));font-weight:800;letter-spacing:-1px;text-align:center;
  background:linear-gradient(120deg,#fff,#a99bff);
  -webkit-background-clip:text;background-clip:text;color:transparent;
}
.game-title{
  font-size:calc((clamp(15px,3.6vw,18px)) * var(--game-font-scale,1));font-weight:800;letter-spacing:1px;
  text-align:center;color:var(--muted);margin-top:2px;
}
.subtitle{
  font-size:calc((clamp(13px,3.4vw,16px)) * var(--game-font-scale,1));color:var(--muted);
  text-align:center;max-width:440px;font-weight:500;
}
.subtitle.err{color:var(--danger);font-weight:600;}
.lesson-status-link{
  appearance:none;background:transparent;border:0;padding:5px 9px;border-radius:8px;
  color:var(--muted);font:600 clamp(13px,3.4vw,16px)/1.4 inherit;
  text-align:center;text-decoration:underline;text-decoration-style:dotted;
  text-underline-offset:5px;cursor:pointer;transition:color .18s,background .18s;
}
.lesson-status-link:not(:disabled):hover{color:#fff;background:rgba(139,124,255,.1);}
.lesson-status-link:disabled{opacity:.7;text-decoration:none;cursor:default;}

/* ============ BUTTONS ============ */
.btn{
  padding:15px 40px;border:none;border-radius:14px;cursor:pointer;
  font-size:calc((16px) * var(--game-font-scale,1));font-weight:700;letter-spacing:.4px;color:#fff;font-family:inherit;
  background:linear-gradient(135deg,var(--accent),var(--accent-soft));
  box-shadow:0 10px 28px rgba(139,124,255,.35),inset 0 1px 0 rgba(255,255,255,.22);
  transition:transform .16s,box-shadow .16s,opacity .2s;
}
.btn:hover:not(:disabled){transform:translateY(-2px);box-shadow:0 16px 36px rgba(139,124,255,.5);}
.btn:active:not(:disabled){transform:translateY(0) scale(.985);}
.btn:disabled{opacity:.35;cursor:not-allowed;box-shadow:none;}
.btn.ghost{
  background:rgba(255,255,255,.055);border:1px solid var(--border-strong);
  box-shadow:none;font-weight:600;font-size:calc((14px) * var(--game-font-scale,1));padding:12px 28px;
}
.btn.ghost:hover{background:rgba(255,255,255,.1);}
.btn.small{padding:9px 20px;font-size:calc((13px) * var(--game-font-scale,1));border-radius:10px;font-weight:700;}

.btn.check{
  background:linear-gradient(135deg,var(--success),#2fa596);
  box-shadow:0 10px 28px rgba(77,212,198,.4),inset 0 1px 0 rgba(255,255,255,.25);
  padding:14px 46px;font-size:calc((16px) * var(--game-font-scale,1));display:none;margin-top:14px;
}
.btn.check.show{
  display:inline-block;
  animation:popIn .4s cubic-bezier(.2,1.6,.5,1), pulse 2.4s ease-in-out infinite .5s;
}
@keyframes popIn{from{transform:scale(.5);opacity:0;}to{transform:scale(1);opacity:1;}}
@keyframes pulse{
  0%,100%{box-shadow:0 10px 28px rgba(77,212,198,.4),inset 0 1px 0 rgba(255,255,255,.25);}
  50%{box-shadow:0 10px 40px rgba(77,212,198,.75),inset 0 1px 0 rgba(255,255,255,.25);}
}

.back{
  position:fixed;top:14px;left:14px;z-index:30;
  padding:9px 16px;border-radius:11px;font-family:inherit;
  border:1px solid var(--border-strong);background:rgba(20,18,40,.75);
  color:#fff;font-size:calc((13px) * var(--game-font-scale,1));font-weight:600;cursor:pointer;
  backdrop-filter:blur(3px);transition:.18s;
}
.back:hover{background:rgba(30,26,60,.9);border-color:rgba(255,255,255,.3);}

/* ============ MUTE BUTTON ============ */
.mute-btn{
  position:fixed;bottom:16px;right:16px;z-index:60;
  width:46px;height:46px;border-radius:50%;
  border:1px solid var(--border-strong);
  background:rgba(20,18,40,.85);backdrop-filter:blur(3px);
  color:#fff;font-size:calc((19px) * var(--game-font-scale,1));cursor:pointer;
  display:flex;align-items:center;justify-content:center;
  transition:.2s;box-shadow:0 6px 20px rgba(0,0,0,.35);
  -webkit-tap-highlight-color:transparent;
}
.mute-btn:hover{background:rgba(30,26,60,.95);transform:scale(1.07);border-color:rgba(139,124,255,.6);}
.mute-btn:active{transform:scale(.95);}

/* ============ LESSON GRID ============ */
.lesson-grid{
  display:grid;gap:12px;width:min(92vw,560px);
}
.lesson-grid .btn{
  padding:22px 10px;font-size:calc((15px) * var(--game-font-scale,1));border-radius:16px;width:100%;
  white-space:nowrap;overflow:hidden;text-overflow:ellipsis;
}

/* ============ GAME MENU ============ */
.game-menu{
  display:grid;
  grid-template-columns:repeat(3,1fr);
  gap:10px;
  width:min(92vw,560px);
  margin-top:4px;
}
@media (max-width:520px){
  .game-menu{grid-template-columns:repeat(2,1fr);}
}
.game-card{
  padding:20px 12px;border-radius:16px;
  border:1px solid var(--border-strong);
  background:linear-gradient(145deg,rgba(255,255,255,.07),rgba(255,255,255,.02));
  color:#fff;cursor:pointer;text-align:center;font-family:inherit;
  transition:transform .2s,box-shadow .2s,border-color .2s,background .2s;
  display:flex;flex-direction:column;align-items:center;gap:5px;
}
.game-card:hover:not(:disabled){
  transform:translateY(-3px);border-color:rgba(139,124,255,.5);
  background:linear-gradient(145deg,rgba(139,124,255,.18),rgba(139,124,255,.04));
  box-shadow:0 12px 28px rgba(139,124,255,.22);
}
.game-card:disabled{opacity:.35;cursor:not-allowed;}
.game-icon{font-size:calc((30px) * var(--game-font-scale,1));line-height:1;filter:drop-shadow(0 3px 8px rgba(139,124,255,.4));}
.game-name{font-size:calc((14px) * var(--game-font-scale,1));font-weight:800;letter-spacing:.2px;}

/* ============ MODAL ============ */
.modal{
  position:fixed;inset:0;z-index:100;
  display:flex;align-items:center;justify-content:center;
  background:rgba(4,4,12,.78);backdrop-filter:blur(3px);
  opacity:0;visibility:hidden;transition:.3s;padding:20px;
}
.modal.show{opacity:1;visibility:visible;}
.modal-card{
  background:linear-gradient(160deg,rgba(139,124,255,.22),rgba(77,212,198,.1));
  border:1px solid rgba(255,255,255,.2);border-radius:22px;
  padding:32px 36px;text-align:center;
  display:flex;flex-direction:column;gap:14px;align-items:center;
  box-shadow:0 30px 70px rgba(0,0,0,.7);
  transform:scale(.92);transition:.3s;max-width:90vw;
}
.modal.show .modal-card{transform:scale(1);}
.modal-card h2{font-size:calc((20px) * var(--game-font-scale,1));letter-spacing:1.5px;text-transform:uppercase;color:var(--muted);font-weight:700;}
.modal-card p{
  font-size:calc((clamp(18px,4.5vw,22px)) * var(--game-font-scale,1));font-weight:800;letter-spacing:.5px;
  background:linear-gradient(120deg,#fff,#4dd4c6);
  -webkit-background-clip:text;background-clip:text;color:transparent;
}
.creators-card{
  position:relative;overflow:hidden;width:min(92vw,430px);
  padding:34px 28px 26px;
  background:
    radial-gradient(circle at 50% -15%,rgba(0,225,255,.2),transparent 48%),
    linear-gradient(155deg,rgba(35,28,78,.98),rgba(8,13,31,.98));
  border-color:rgba(126,210,255,.28);
  gap:17px;
}
.creators-card::before,.creators-card::after{
  content:"";position:absolute;width:180px;height:180px;border:1px solid rgba(0,225,255,.12);
  border-radius:50%;pointer-events:none;
}
.creators-card::before{top:-125px;left:-85px;}
.creators-card::after{right:-120px;bottom:-135px;width:230px;height:230px;}
.creator-orbit{
  width:54px;height:54px;border-radius:18px;display:grid;place-items:center;
  color:#dffcff;font-size:calc((27px) * var(--game-font-scale,1));
  background:linear-gradient(145deg,rgba(0,225,255,.2),rgba(139,124,255,.25));
  border:1px solid rgba(160,230,255,.35);
  box-shadow:0 0 28px rgba(0,210,255,.2),inset 0 1px rgba(255,255,255,.2);
}
.creators-card h2{color:#d8eaff;letter-spacing:3px;font-size:calc((17px) * var(--game-font-scale,1));}
.creator-credit,.creator-thanks{display:flex;flex-direction:column;align-items:center;gap:4px;}
.creator-kicker{font-size:calc((10px) * var(--game-font-scale,1));font-weight:900;letter-spacing:2.5px;color:#71dff2;text-transform:uppercase;}
.creator-credit strong{font-size:calc((clamp(27px,7vw,34px)) * var(--game-font-scale,1));letter-spacing:1px;color:#fff;text-shadow:0 0 22px rgba(0,218,255,.3);}
.creator-divider{width:100%;display:flex;align-items:center;gap:10px;color:#9b9bc5;font-size:calc((9px) * var(--game-font-scale,1));font-weight:900;letter-spacing:2px;}
.creator-divider::before,.creator-divider::after{content:"";height:1px;flex:1;background:linear-gradient(90deg,transparent,rgba(147,164,255,.5));}
.creator-divider::after{transform:scaleX(-1);}
.creator-thanks strong{font-size:calc((19px) * var(--game-font-scale,1));color:#b9b0ff;letter-spacing:.4px;}
.creator-thanks span{font-size:calc((12px) * var(--game-font-scale,1));color:#a8b3d5;}
.creators-card .btn{min-width:145px;margin-top:3px}


/* ============ PROGRESS ============ */
.progress{
  position:fixed;top:14px;right:14px;z-index:30;
  display:flex;align-items:center;gap:10px;
  padding:8px 13px;border-radius:11px;
  background:rgba(20,18,40,.75);border:1px solid var(--border-strong);
  backdrop-filter:blur(3px);
}
.progress-bar{width:56px;height:5px;border-radius:3px;background:rgba(255,255,255,.1);overflow:hidden;}
.progress-fill{
  height:100%;width:0%;border-radius:3px;
  background:linear-gradient(90deg,var(--accent),var(--success));
  transition:width .35s ease;
}
.progress-text{
  font-weight:700;font-size:calc((11px) * var(--game-font-scale,1));letter-spacing:1px;
  color:rgba(255,255,255,.8);min-width:34px;text-align:right;
}
.mem-stats{
  display:inline-flex;gap:8px;align-items:center;
  padding:5px 13px;border-radius:10px;
  background:rgba(255,255,255,.05);border:1px solid var(--border);
  font-size:calc((11px) * var(--game-font-scale,1));font-weight:700;letter-spacing:1px;
  color:var(--muted);text-transform:uppercase;
  margin-top:2px;
}
.mem-stats b{color:rgba(255,255,255,.92);font-size:calc((13px) * var(--game-font-scale,1));}

/* ============ LEARN WORDS ============ */
#screen-learn.active{
  justify-content:center;
  padding-top:calc(76px + var(--safe-top));
  padding-bottom:calc(28px + var(--safe-bottom));
}
.learn-progress{
  color:var(--muted);font-size:calc((12px) * var(--game-font-scale,1));font-weight:800;letter-spacing:1.4px;
  padding:7px 13px;border:1px solid var(--border);border-radius:999px;
  background:rgba(255,255,255,.045);
}
.learn-card{
  position:relative;
  width:min(90vw,560px);min-height:clamp(210px,38vh,300px);
  display:flex;flex-direction:column;align-items:center;justify-content:center;
  gap:14px;padding:clamp(22px,5vw,38px);border-radius:24px;
  border:1px solid rgba(255,255,255,.14);
  background:linear-gradient(145deg,rgba(139,124,255,.14),rgba(255,255,255,.035));
  box-shadow:0 20px 55px rgba(0,0,0,.28),inset 0 1px 0 rgba(255,255,255,.07);
  text-align:center;
}
.learn-speak{position:absolute;top:12px;right:12px;width:42px;height:42px;border-radius:12px;border:1px solid rgba(255,255,255,.2);background:rgba(255,255,255,.08);color:#fff;font-size:20px;display:grid;place-items:center;cursor:pointer;z-index:2;}
.learn-speak:focus-visible{outline:2px solid var(--accent);outline-offset:3px;}
.learn-speak:disabled{opacity:.5;cursor:wait;}
.learn-label{font-size:calc((10px) * var(--game-font-scale,1));font-weight:900;letter-spacing:2.5px;color:var(--muted);}
.learn-word{font-size:calc((clamp(30px,8vw,48px)) * var(--game-font-scale,1));font-weight:900;line-height:1.18;overflow-wrap:anywhere;color:#fff;direction:ltr;}
.learn-divider{width:min(150px,45%);height:1px;background:linear-gradient(90deg,transparent,rgba(255,255,255,.28),transparent);margin:3px 0;}
.learn-meaning{font-size:calc((clamp(24px,6vw,36px)) * var(--game-font-scale,1));font-weight:800;line-height:1.35;overflow-wrap:anywhere;color:#b9b0ff;direction:auto;}
.learn-navigation{width:min(90vw,560px);display:flex;direction:ltr;justify-content:space-between;gap:12px;}
.learn-navigation .btn{flex:1;min-width:0;padding:13px 12px;}
.learn-navigation .btn:disabled{opacity:.28;}
@media(max-width:420px){
  .learn-card{min-height:210px;border-radius:20px;}
  .learn-navigation{gap:8px;}
  .learn-navigation .btn{font-size:calc((13px) * var(--game-font-scale,1));padding:12px 8px;}
}

/* ============ PUZZLE ============ */
#screen-puzzle.active .board,#screen-puzzle.active .tray,#screen-memory.active .memory-grid,#screen-match.active .match-wrap{
  animation:slideUp .4s ease;
}
@keyframes slideUp{from{opacity:0;transform:translateY(16px);}to{opacity:1;transform:none;}}

.board{
  display:grid;
  grid-template-columns:repeat(3,1fr);
  grid-template-rows:repeat(3,1fr);
  gap:10px;
  width:min(90vw,55vh,400px);
  aspect-ratio:1/1;
  flex-shrink:0;
}
.cell{
  position:relative;border-radius:16px;overflow:hidden;
  background:rgba(255,255,255,.04);
  border:1.5px dashed rgba(255,255,255,.14);
  box-shadow:inset 0 2px 10px rgba(0,0,0,.28);
  display:grid;place-items:center;padding:8px;
  transition:border-color .2s,background .2s,box-shadow .3s,transform .2s;
  touch-action:none;min-width:0;min-height:0;
}
.cell > .hint,.cell > .tile{grid-area:1/1;width:100%;height:100%;min-width:0;min-height:0;}

.cell .hint{
  display:flex;align-items:center;justify-content:center;
  font-size:calc((clamp(10px,2.8vw,13px)) * var(--game-font-scale,1));font-weight:700;letter-spacing:1px;
  text-align:center;padding:4px;word-break:break-word;
  color:rgba(255,255,255,.16);
  text-shadow:0 0 20px rgba(139,124,255,.5);
  pointer-events:none;transition:opacity .25s;
}
.cell:not(.filled):not(.correct):not(.wrong):hover{
  border-color:rgba(139,124,255,.35);background:rgba(139,124,255,.05);
}
.cell.over{
  border-color:var(--success);background:rgba(77,212,198,.1);
  transform:scale(1.03);
  box-shadow:0 0 0 2px rgba(77,212,198,.3),inset 0 2px 10px rgba(0,0,0,.2);
}
.cell.filled{border-style:solid;border-color:rgba(255,255,255,.22);background:rgba(255,255,255,.05);}
.cell.filled .hint{opacity:0;}
.cell.lifted .hint{opacity:1;}
.cell.lifted .tile{opacity:0;}

.answer-tag{
  position:absolute;left:6px;right:6px;bottom:6px;
  padding:3px 6px;border-radius:6px;
  font-size:calc((clamp(9px,2.2vw,11px)) * var(--game-font-scale,1));font-weight:800;letter-spacing:.6px;
  text-align:center;
  color:#1a0a14;background:var(--danger);
  box-shadow:0 3px 10px rgba(0,0,0,.4);z-index:3;
}

.cell .tile{
  width:100%;height:100%;border-radius:12px;
  background:transparent;border:none;box-shadow:none;
  cursor:grab;padding:0;animation:none;transform:none;
}
.cell .tile:hover{transform:none;box-shadow:none;background:rgba(255,255,255,.03);}

.cell.correct{
  border-color:var(--success);background:rgba(77,212,198,.08);
  box-shadow:0 0 0 2px rgba(77,212,198,.35),0 0 24px rgba(77,212,198,.35);
  animation:popCorrect .45s ease;
}
@keyframes popCorrect{0%{transform:scale(1);}50%{transform:scale(1.05);}100%{transform:scale(1);}}
.cell.wrong{
  border-color:var(--danger);background:rgba(255,112,150,.08);
  box-shadow:0 0 0 2px rgba(255,112,150,.35),0 0 24px rgba(255,112,150,.3);
  animation:shakeIt .45s ease;
}
@keyframes shakeIt{
  20%{transform:translateX(-5px);}40%{transform:translateX(5px);}
  60%{transform:translateX(-3px);}80%{transform:translateX(3px);}100%{transform:none;}
}

.cell.correct::after,.cell.wrong::after{
  position:absolute;top:6px;right:6px;z-index:4;
  width:clamp(16px,4.5vw,20px);height:clamp(16px,4.5vw,20px);
  border-radius:50%;display:grid;place-items:center;
  font-size:calc((clamp(10px,2.6vw,12px)) * var(--game-font-scale,1));font-weight:900;line-height:1;
  box-shadow:0 2px 8px rgba(0,0,0,.4);
  animation:popIn .3s cubic-bezier(.2,1.6,.5,1) both;
}
.cell.correct::after{content:"✓";background:var(--success);color:#08211d;}
.cell.wrong::after{content:"✗";background:var(--danger);color:#1a0810;}

/* ============ TRAY ============ */
.tray{
  display:flex;flex-wrap:wrap;gap:10px;
  justify-content:center;align-items:center;
  width:min(92vw,440px);margin-top:14px;padding:14px;
  border-radius:18px;
  background:rgba(255,255,255,.04);border:1px solid var(--border);
  transition:border-color .2s,background .2s;
}
.tray.drag-active{border-color:rgba(77,212,198,.4);background:rgba(77,212,198,.04);}
.tray:empty{min-height:64px;}
.tray:empty::before{
  content:"✓ All tiles placed";
  color:var(--dim);font-size:calc((12px) * var(--game-font-scale,1));font-weight:600;letter-spacing:.5px;
}

.tile{
  width:clamp(78px,19vw,96px);min-height:64px;aspect-ratio:1.2/1;
  border-radius:14px;cursor:grab;
  background:linear-gradient(145deg,rgba(255,255,255,.1),rgba(255,255,255,.05));
  border:1px solid rgba(255,255,255,.16);
  box-shadow:0 5px 14px rgba(0,0,0,.35),inset 0 1px 0 rgba(255,255,255,.16);
  display:flex;align-items:center;justify-content:center;
  touch-action:none;user-select:none;-webkit-user-drag:none;
  transition:transform .15s,box-shadow .15s,opacity .2s;
  animation:popIn .3s ease;
  position:relative;overflow:hidden;flex:0 0 auto;
}
.tile:hover{
  transform:translateY(-3px);
  box-shadow:0 9px 22px rgba(0,0,0,.5),inset 0 1px 0 rgba(255,255,255,.25);
  border-color:rgba(255,255,255,.28);
}
.tile:active{cursor:grabbing;}
.tile-label{
  display:flex;align-items:center;justify-content:center;
  width:100%;height:100%;padding:5px;
  color:#f4f2ff;text-align:center;direction:rtl;
  unicode-bidi:plaintext;overflow-wrap:anywhere;word-break:break-word;
  font-size:calc((clamp(10px,2.6vw,14px)) * var(--game-font-scale,1));font-weight:800;line-height:1.25;
  pointer-events:none;
}
.tile.dragging{opacity:.25;}

/* ============ GHOST ============ */
#ghost{
  position:fixed;left:0;top:0;z-index:9999;display:none;
  transform:translate(-50%,-50%) scale(1.08);
  pointer-events:none;filter:drop-shadow(0 14px 26px rgba(0,0,0,.7));
}
#ghost .tile{
  width:100% !important;height:100% !important;
  background:linear-gradient(145deg,rgba(255,255,255,.14),rgba(255,255,255,.08)) !important;
  border:1px solid rgba(255,255,255,.22) !important;
  box-shadow:0 6px 16px rgba(0,0,0,.4),inset 0 1px 0 rgba(255,255,255,.22) !important;
  transform:none !important;border-radius:14px;
  animation:none !important;opacity:1 !important;
}

/* ============ MEMORY ============ */
.memory-grid{
  display:grid;grid-template-columns:repeat(3,minmax(0,1fr));
  gap:10px;width:min(92vw,460px);margin-top:8px;
}
@media (min-width:500px){
  .memory-grid{grid-template-columns:repeat(4,minmax(0,1fr));}
}

.mem-card{
  position:relative;display:block;width:100%;aspect-ratio:1 / 1;height:auto;
  min-width:0;min-height:0;padding:0;border:none;background:none;
  font:inherit;color:inherit;cursor:pointer;
  -webkit-appearance:none;appearance:none;outline:none;
  perspective:900px;touch-action:manipulation;overflow:visible;
}
.mem-card:focus{outline:none;}
.mem-card:focus-visible{outline:2px solid rgba(139,124,255,.8);outline-offset:3px;border-radius:14px;}
.mem-card.matched{cursor:default;}

.mem-inner{
  position:absolute;inset:0;display:block;width:100%;height:100%;
  padding:0;
  transform-style:preserve-3d;
  transition:transform .55s cubic-bezier(.4,0,.2,1);
  border-radius:14px;
}
.mem-card.flipped .mem-inner{transform:rotateY(180deg);}

.mem-face{
  position:absolute;top:0;left:0;right:0;bottom:0;z-index:1;
  backface-visibility:hidden;-webkit-backface-visibility:hidden;
  border-radius:14px;
  display:flex;align-items:center;justify-content:center;
  padding:6px;text-align:center;overflow:hidden;
  border:1px solid rgba(255,255,255,.14);
  box-shadow:0 5px 14px rgba(0,0,0,.35),inset 0 1px 0 rgba(255,255,255,.14);
  pointer-events:none;
}

.mem-back{
  background:
    radial-gradient(circle at 30% 20%, rgba(139,124,255,.4), transparent 55%),
    radial-gradient(circle at 70% 80%, rgba(77,212,198,.28), transparent 55%),
    linear-gradient(135deg,#2a1f5c,#140f2e);
  position:relative;
  overflow:hidden;
}
.mem-back::after{
  content:"";position:absolute;inset:0;
  background:repeating-linear-gradient(
    45deg,
    rgba(255,255,255,.045) 0 7px,
    transparent 7px 14px
  );
  pointer-events:none;z-index:1;
}
.mem-symbol{
  position:relative;z-index:2;
  font-family:"Vazirmatn","Segoe UI",Tahoma,sans-serif;
  font-size:calc((clamp(34px,10vw,54px)) * var(--game-font-scale,1));
  font-weight:900;
  line-height:1;
  color:#ffffff;
  text-shadow:
    0 0 20px rgba(139,124,255,1),
    0 0 40px rgba(139,124,255,.55),
    0 0 70px rgba(77,212,198,.45),
    0 3px 10px rgba(0,0,0,.6);
  transform:translateY(-2px);
  animation:qGlow 2.6s ease-in-out infinite;
  display:block;
}
@keyframes qGlow{
  0%,100%{
    opacity:.92;
    text-shadow:
      0 0 20px rgba(139,124,255,1),
      0 0 40px rgba(139,124,255,.55),
      0 0 70px rgba(77,212,198,.45),
      0 3px 10px rgba(0,0,0,.6);
  }
  50%{
    opacity:1;
    text-shadow:
      0 0 26px rgba(139,124,255,1),
      0 0 55px rgba(139,124,255,.75),
      0 0 90px rgba(77,212,198,.6),
      0 3px 10px rgba(0,0,0,.6);
  }
}

.mem-front{
  transform:rotateY(180deg);z-index:2;
  backface-visibility:hidden;-webkit-backface-visibility:hidden;
  font-weight:800;line-height:1.2;
  font-size:calc((clamp(11px,2.8vw,14px)) * var(--game-font-scale,1));
  word-break:break-word;overflow-wrap:anywhere;overflow:hidden;
}
.mem-front.en{
  background:linear-gradient(145deg,rgba(74,158,255,.3),rgba(74,158,255,.1));
  border-color:rgba(74,158,255,.45);color:#e8f3ff;letter-spacing:.2px;
}
.mem-front.fa{
  background:linear-gradient(145deg,rgba(255,157,74,.3),rgba(255,157,74,.1));
  border-color:rgba(255,157,74,.45);color:#fff2e6;direction:rtl;
  font-size:calc((clamp(12px,3vw,15px)) * var(--game-font-scale,1));
}




.mem-card.matched .mem-front{
  background:linear-gradient(145deg,rgba(77,212,198,.35),rgba(77,212,198,.12)) !important;
  border-color:var(--success) !important;color:#d6fff8 !important;
  box-shadow:0 0 0 2px rgba(77,212,198,.35),0 0 22px rgba(77,212,198,.35) !important;
}
.mem-card.matched .mem-front::after{
  content:"✓";
  position:absolute;top:4px;right:5px;
  font-size:calc((clamp(10px,2.8vw,13px)) * var(--game-font-scale,1));font-weight:900;
  color:var(--success);text-shadow:0 0 8px rgba(77,212,198,.8);
  z-index:3;
}

.mem-card.shake .mem-inner{animation:memShake .4s ease;}
@keyframes memShake{
  25%{transform:rotateY(180deg) translateX(-4px);}
  50%{transform:rotateY(180deg) translateX(4px);}
  75%{transform:rotateY(180deg) translateX(-2px);}
  100%{transform:rotateY(180deg);}
}

/* ============ MATCH GAME ============ */
.match-wrap{
  position:relative;
  display:grid;
  grid-template-columns:minmax(0,1fr) minmax(0,1fr);
  gap:clamp(12px,4vw,28px);
  width:min(92vw,540px);
  padding:20px;
  --match-row-height:clamp(68px,12vw,92px);
}
.match-svg{
  position:absolute;inset:0;width:100%;height:100%;
  pointer-events:none;z-index:1;overflow:visible;
}
.match-col{
  display:grid;
  grid-auto-rows:var(--match-row-height);
  gap:10px;
  min-width:0;
  position:relative;z-index:2;
  align-content:start;
}
.match-item{
  position:relative;
  display:flex;align-items:center;
  width:100%;height:100%;min-width:0;min-height:0;
  padding:10px 12px;
  border-radius:12px;
  background:rgba(255,255,255,.055);
  border:1.5px solid rgba(255,255,255,.14);
  cursor:grab;
  user-select:none;-webkit-user-drag:none;
  touch-action:none;
  transition:border-color .2s,background .2s,transform .15s,box-shadow .2s;
  font-weight:700;
  font-size:calc((clamp(13px,3vw,15px)) * var(--game-font-scale,1));
  color:#eef0ff;
  word-break:break-word;
  overflow:hidden;
}
.match-item:hover:not(.connected):not(.dragging){
  border-color:rgba(139,124,255,.45);
  background:rgba(139,124,255,.08);
}
.match-item.left{justify-content:center;text-align:center;}
.match-item.right{
  justify-content:center;
  padding:6px;
  aspect-ratio:auto;
  min-height:0;
}
.match-item.dragging{
  border-color:var(--accent);
  background:rgba(139,124,255,.18);
  box-shadow:0 0 0 2px rgba(139,124,255,.4);
  cursor:grabbing;
}
.match-item.potential{
  border-color:rgba(77,212,198,.5);
  background:rgba(77,212,198,.05);
  animation:potentialPulse 1.4s ease-in-out infinite;
}
@keyframes potentialPulse{
  0%,100%{box-shadow:0 0 0 0 rgba(77,212,198,.4);}
  50%{box-shadow:0 0 0 8px rgba(77,212,198,0);}
}
.match-item.hover{
  border-color:var(--success);
  background:rgba(77,212,198,.18);
  transform:scale(1.04);
  box-shadow:0 0 0 2px rgba(77,212,198,.5);
  animation:none;
}
.match-item.connected{
  cursor:default;
  border-color:var(--success);
  background:rgba(77,212,198,.1);
  box-shadow:0 0 0 1px rgba(77,212,198,.3);
}
.match-item.connected::after{
  content:"✓";
  position:absolute;top:-6px;right:-6px;
  width:20px;height:20px;border-radius:50%;
  background:var(--success);color:#08211d;
  display:grid;place-items:center;
  font-size:calc((11px) * var(--game-font-scale,1));font-weight:900;
  box-shadow:0 2px 8px rgba(0,0,0,.4);
}
.match-item.wrong{
  border-color:var(--danger);
  background:rgba(255,112,150,.15);
  animation:matchShake .45s ease;
}
@keyframes matchShake{
  25%{transform:translateX(-5px);}
  50%{transform:translateX(5px);}
  75%{transform:translateX(-3px);}
  100%{transform:translateX(0);}
}

.match-path{
  stroke-width:3;fill:none;stroke-linecap:round;
}
.match-path.temp{
  stroke:rgba(139,124,255,.75);
  stroke-dasharray:8 8;
  animation:dashMove .6s linear infinite;
}
@keyframes dashMove{to{stroke-dashoffset:-16;}}
.match-path.pending{stroke:rgba(139,124,255,.9);stroke-width:3;}
.match-path.correct{stroke:var(--success);filter:drop-shadow(0 0 6px rgba(77,212,198,.6));}
.match-path.incorrect{stroke:var(--danger);filter:drop-shadow(0 0 5px rgba(255,112,150,.5));}
.match-item.pending{border-color:rgba(139,124,255,.75);background:rgba(139,124,255,.12);}
.match-item.correct{border-color:var(--success);background:rgba(77,212,198,.14);}
.match-item.incorrect{border-color:var(--danger);background:rgba(255,112,150,.13);}
.match-answer-tag{position:absolute;z-index:4;left:50%;bottom:-9px;transform:translate(-50%,100%);max-width:190px;padding:4px 8px;border-radius:8px;color:#fff;background:rgba(30,170,130,.96);font-size:calc((11px) * var(--game-font-scale,1));line-height:1.25;text-align:center;white-space:normal;box-shadow:0 4px 12px rgba(0,0,0,.2);pointer-events:none;}
.match-item{position:relative;}
.match-item.match-reveal{animation:matchReveal .42s ease both;}
@keyframes matchReveal{0%{transform:scale(.94);opacity:.72}65%{transform:scale(1.035)}100%{transform:scale(1);opacity:1}}

#btnConfirmMatch{margin:12px auto 24px;display:block;min-width:190px;}

.memory-grid{align-items:stretch;grid-auto-rows:calc((min(92vw,460px) - 20px)/3);}
.mem-card{height:100%;min-height:0;aspect-ratio:auto;align-self:stretch;box-sizing:border-box;}
.mem-inner,.mem-face{box-sizing:border-box;width:100%;height:100%;}
@media (min-width:500px){
  .memory-grid{grid-auto-rows:calc((min(92vw,460px) - 30px)/4);}
}
@media (max-width:520px){
  .memory-grid{width:min(92vw,420px);gap:8px;grid-auto-rows:calc((min(92vw,420px) - 16px)/3);}
  .mem-card,.mem-inner,.mem-face{border-radius:11px;}
  .mem-face{padding:5px;}
  .mem-front{font-size:calc((clamp(10px,2.8vw,13px)) * var(--game-font-scale,1));}
  .mem-front.fa{font-size:calc((clamp(11px,3vw,14px)) * var(--game-font-scale,1));}
}
@media (min-width:500px) and (max-width:520px){
  .memory-grid{grid-auto-rows:calc((min(92vw,420px) - 24px)/4);}
}

.mem-inner{transform:none !important;transform-style:flat;}
.mem-face{transition:opacity .22s ease,transform .22s ease;backface-visibility:visible;-webkit-backface-visibility:visible;}
.mem-back{opacity:1;visibility:visible;transform:scale(1);}
.mem-front{opacity:0;visibility:hidden;transform:scale(.94);}
.mem-card.flipped .mem-back{opacity:0;visibility:hidden;transform:scale(.94);}
.mem-card.flipped .mem-front{opacity:1;visibility:visible;transform:scale(1);}
.mem-card.shake .mem-inner{animation:memShake .4s ease;}
@keyframes memShake{25%{transform:translateX(-4px) !important;}50%{transform:translateX(4px) !important;}75%{transform:translateX(-2px) !important;}100%{transform:translateX(0) !important;}}

.match-item,.match-item.left,.match-item.right{
  justify-content:center !important;
  text-align:center !important;
  overflow-wrap:anywhere;
  line-height:1.25;
}
.match-item.right{overflow:hidden;}
@media (max-width:520px){
  .match-wrap{width:min(96vw,540px);gap:10px;padding:12px 8px;--match-row-height:clamp(64px,17vw,84px);}
  .match-col{gap:8px;}
  .match-item{font-size:calc((clamp(11px,3vw,14px)) * var(--game-font-scale,1));padding:8px;}
  .match-item.right{padding:8px;}
}

/* ============ FILL IN THE BLANK ============ */
.blank-question-card{
  width:min(92vw,620px);padding:clamp(18px,4vw,30px);
  border:1px solid var(--border-strong);border-radius:20px;
  background:rgba(255,255,255,.055);display:flex;flex-direction:column;
  align-items:center;gap:20px;box-shadow:0 16px 40px rgba(0,0,0,.25);
}
.blank-question{
  width:100%;min-height:105px;display:flex;align-items:center;justify-content:center;
  flex-wrap:wrap;gap:8px;text-align:center;font-size:calc((clamp(19px,4.5vw,27px)) * var(--game-font-scale,1));
  font-weight:800;line-height:1.8;direction:ltr;
}
.blank-slot{
  min-width:112px;min-height:48px;padding:5px 14px;border-radius:12px;
  border:2px dashed rgba(139,124,255,.75);background:rgba(139,124,255,.12);
  display:inline-flex;align-items:center;justify-content:center;
  color:#fff;vertical-align:middle;transition:.18s;
}
.blank-slot.over{border-color:var(--success);background:rgba(77,212,198,.15);transform:scale(1.04);}
.blank-slot.filled{border-style:solid;border-color:var(--accent);background:rgba(139,124,255,.2);}
.blank-slot.correct{border-color:var(--success);background:rgba(77,212,198,.16);}
.blank-slot.wrong{border-color:var(--danger);background:rgba(255,112,150,.16);}
.blank-options{width:100%;display:flex;flex-wrap:wrap;gap:10px;justify-content:center;}
.blank-option{
  padding:12px 18px;border-radius:12px;border:1px solid rgba(255,255,255,.2);
  background:linear-gradient(145deg,rgba(255,255,255,.12),rgba(255,255,255,.05));
  color:#fff;font-family:inherit;font-size:calc((15px) * var(--game-font-scale,1));font-weight:700;cursor:grab;touch-action:none;user-select:none;
}
.blank-option.dragging{opacity:.35;}
.blank-option.used{opacity:.25;cursor:default;}
.blank-feedback{min-height:22px;color:var(--muted);font-size:calc((14px) * var(--game-font-scale,1));text-align:center;}
.blank-actions{display:flex;gap:10px;flex-wrap:wrap;justify-content:center;}
.blank-actions .btn.check{margin:0;}
.blank-actions .btn.check:disabled{opacity:.35;}
@media(max-width:520px){.blank-option{padding:10px 13px;font-size:14px}.blank-question-card{padding:16px}}

/* ============ WIN ============ */
.win{
  position:fixed;inset:0;z-index:80;
  display:flex;align-items:center;justify-content:center;
  background:rgba(4,4,12,.78);backdrop-filter:blur(3px);
  opacity:0;visibility:hidden;transition:.35s;padding:20px;
}
.win.show{opacity:1;visibility:visible;}
.win-card{
  background:linear-gradient(160deg,rgba(139,124,255,.25),rgba(77,212,198,.12));
  border:1px solid rgba(255,255,255,.22);border-radius:24px;
  padding:32px 38px;text-align:center;
  display:flex;flex-direction:column;gap:12px;align-items:center;
  box-shadow:0 30px 70px rgba(0,0,0,.7);
  transform:scale(.9);transition:.35s;max-width:90vw;
}
.win.show .win-card{transform:scale(1);animation:winBounce .55s cubic-bezier(.2,1.5,.4,1);}
@keyframes winBounce{0%{transform:scale(.5);opacity:0;}100%{transform:scale(1);opacity:1;}}
.win-emoji{font-size:calc((52px) * var(--game-font-scale,1));animation:floatUp 1.2s ease-in-out infinite;}
@keyframes floatUp{50%{transform:translateY(-10px);}}
.win-card h2{font-size:calc((26px) * var(--game-font-scale,1));font-weight:900;letter-spacing:-.5px;}
.win-card p{color:rgba(238,240,255,.9);font-size:calc((18px) * var(--game-font-scale,1));font-weight:800;letter-spacing:.3px;}
.win-card .detail{font-size:calc((12px) * var(--game-font-scale,1));color:var(--muted);font-weight:500;margin-bottom:4px;}
.win-actions{display:flex;gap:10px;flex-wrap:wrap;justify-content:center;margin-top:6px;}
.review-card{max-height:min(88vh,760px);overflow:hidden;}
.review-counts{display:flex;gap:12px;width:100%;margin:4px 0 10px;}
.review-count{flex:1;border:1px solid rgba(255,255,255,.12);border-radius:15px;padding:10px 8px;display:flex;flex-direction:column;gap:2px;}
.review-count strong{font-size:calc((27px) * var(--game-font-scale,1));line-height:1.1;}
.review-count span{font-size:calc((11px) * var(--game-font-scale,1));font-weight:800;letter-spacing:1px;text-transform:uppercase;opacity:.8;}
.review-count.good{background:rgba(53,201,138,.10);color:#55e3ae;border-color:rgba(53,201,138,.3);}
.review-count.bad{background:rgba(255,107,117,.10);color:#ff8790;border-color:rgba(255,107,117,.3);}
.review-list{width:100%;max-height:36vh;overflow:auto;display:flex;flex-direction:column;gap:7px;padding:2px 3px;text-align:left;}
.review-row{display:grid;grid-template-columns:26px minmax(0,1fr);gap:8px;align-items:start;padding:9px 10px;border-radius:11px;background:rgba(255,255,255,.055);border:1px solid rgba(255,255,255,.08);font-size:calc((12px) * var(--game-font-scale,1));line-height:1.45;}
.review-row .review-mark{font-weight:1000;font-size:calc((16px) * var(--game-font-scale,1));}
.review-row.is-correct .review-mark{color:#55e3ae;}
.review-row.is-wrong .review-mark{color:#ff8790;}
.review-row strong{color:#fff;}
.review-row small{display:block;color:#aeb6d3;margin-top:2px;font-size:calc((11px) * var(--game-font-scale,1));}
@media(max-width:480px){.review-card{padding:18px 14px;}.review-list{max-height:32vh;}.review-row{font-size:calc((11px) * var(--game-font-scale,1));padding:8px;}}


/* ============ CONFETTI ============ */
.confetti-container{
  position:fixed;inset:0;pointer-events:none;z-index:90;overflow:hidden;
}
.confetti{
  position:absolute;top:-20px;width:10px;height:14px;border-radius:2px;
  animation:confettiFall linear forwards;
  will-change:transform,opacity;
}
@keyframes confettiFall{
  0%{transform:translateY(0) rotate(0deg);opacity:1;}
  100%{transform:translateY(105vh) rotate(720deg);opacity:0;}
}


/* ============ RESPONSIVE UX POLISH ============ */
:root{
  --safe-top: env(safe-area-inset-top, 0px);
  --safe-right: env(safe-area-inset-right, 0px);
  --safe-bottom: env(safe-area-inset-bottom, 0px);
  --safe-left: env(safe-area-inset-left, 0px);
}
html{min-height:100%;height:100%;-webkit-text-size-adjust:100%;text-size-adjust:100%;}
body{min-height:100%;overscroll-behavior:none;}
button{font-family:inherit;-webkit-appearance:none;appearance:none;}
button:focus-visible,.match-item:focus-visible,.blank-option:focus-visible{
  outline:2px solid #b8adff;outline-offset:3px;
}
.screen{
  padding-top:calc(24px + var(--safe-top));
  padding-right:calc(18px + var(--safe-right));
  padding-bottom:calc(24px + var(--safe-bottom));
  padding-left:calc(18px + var(--safe-left));
  overscroll-behavior:contain;
  -webkit-overflow-scrolling:touch;
}
.screen.active{min-height:100dvh;}
#screen-puzzle.active,#screen-memory.active,#screen-match.active,#screen-blank.active,#screen-spelling.active,#screen-pronunciation.active,#screen-lesson.active{
  padding-top:calc(76px + var(--safe-top));
  padding-bottom:calc(28px + var(--safe-bottom));
}
.back{
  top:calc(12px + var(--safe-top));
  left:calc(12px + var(--safe-left));
  min-height:42px;min-width:74px;
  display:inline-flex;align-items:center;justify-content:center;
}
.progress{
  top:calc(12px + var(--safe-top));
  right:calc(12px + var(--safe-right));
  min-height:40px;
}
.mute-btn{
  bottom:calc(16px + var(--safe-bottom));
  right:calc(16px + var(--safe-right));
}
.btn,.game-card,.lesson-grid .btn,.mem-card,.blank-option{
  -webkit-touch-callout:none;
}
.btn{min-height:46px;touch-action:manipulation;}
.game-card{min-height:112px;touch-action:manipulation;}
.lesson-grid .btn{min-height:54px;white-space:normal;}
.tile,.match-item,.blank-option{touch-action:none;}
.blank-slot{scroll-margin:20px;}
.blank-question{overflow-wrap:anywhere;}
.modal,.win{padding:calc(14px + var(--safe-top)) calc(14px + var(--safe-right)) calc(14px + var(--safe-bottom)) calc(14px + var(--safe-left));}
.modal-card,.win-card{width:min(100%,420px);padding:clamp(22px,5vw,34px);}
@media (max-width:600px){
  .screen{gap:13px;padding-left:14px;padding-right:14px;}
  #screen-home{justify-content:center;padding-top:24px;padding-bottom:24px;}
  .title{font-size:calc((clamp(42px,13vw,64px)) * var(--game-font-scale,1));letter-spacing:-1.8px;}
  .page-title{font-size:calc((clamp(22px,7vw,31px)) * var(--game-font-scale,1));max-width:100%;line-height:1.2;}
  .subtitle{font-size:calc((14px) * var(--game-font-scale,1));line-height:1.55;}
  .btn{padding:13px 22px;font-size:calc((15px) * var(--game-font-scale,1));}
  .btn.ghost{padding:11px 20px;}
  .lesson-grid,.game-menu{width:100%;max-width:440px;}
  .game-menu{grid-template-columns:repeat(2,minmax(0,1fr));gap:9px;}
  .game-card{min-height:104px;padding:15px 8px;}
  .game-icon{font-size:calc((27px) * var(--game-font-scale,1));}
  .game-name{font-size:calc((13px) * var(--game-font-scale,1));}
  .board{width:min(92vw,44vh,390px);gap:7px;}
  .cell{border-radius:12px;padding:5px;}
  .tray{width:100%;max-width:440px;gap:8px;padding:10px;margin-top:6px;}
  .tile{width:clamp(54px,17vw,68px);border-radius:12px;}
  .progress{gap:7px;padding:7px 9px;}
  .progress-bar{width:42px;}
  .progress-text{font-size:calc((10px) * var(--game-font-scale,1));min-width:32px;}
  .match-wrap{width:100%;max-width:540px;}
  .match-item{min-height:58px;}
  #btnConfirmMatch{width:min(100%,320px);margin-bottom:12px;}
  .blank-question-card{width:100%;gap:15px;}
  .blank-question{font-size:calc((clamp(18px,5vw,24px)) * var(--game-font-scale,1));min-height:80px;}
  .blank-slot{min-width:90px;min-height:44px;padding:4px 9px;}
  .blank-options{gap:8px;}
  .blank-option{min-height:44px;padding:10px 13px;font-size:calc((14px) * var(--game-font-scale,1));}
  .blank-actions{width:100%;}
  .blank-actions .btn{flex:1;}
  .win-actions{width:100%;}
  .win-actions .btn{flex:1;}
}
@media (max-width:360px){
  .game-menu{grid-template-columns:1fr;}
  .game-card{min-height:84px;flex-direction:row;justify-content:flex-start;padding:13px 18px;text-align:left;}
  .game-icon{width:42px;font-size:calc((25px) * var(--game-font-scale,1));}
  .board{width:min(94vw,40vh);}
  .match-wrap{gap:6px;padding:10px 3px;}
  .match-item{font-size:calc((11px) * var(--game-font-scale,1));padding:5px;}
  .progress-bar{width:32px;}
}
@media (max-height:650px) and (orientation:landscape){
  .screen{gap:9px;padding-top:62px;padding-bottom:12px;}
  #screen-puzzle.active,#screen-memory.active,#screen-match.active,#screen-blank.active,#screen-spelling.active,#screen-pronunciation.active,#screen-lesson.active{padding-top:62px;}
  .board{width:min(54vh,330px);}
  .tray{margin-top:2px;padding:8px;}
  .game-card{min-height:82px;padding:10px;}
  .page-title{font-size:calc((24px) * var(--game-font-scale,1));}
  
}
@media (prefers-reduced-motion:reduce){
  *,*::before,*::after{scroll-behavior:auto!important;animation-duration:.01ms!important;animation-iteration-count:1!important;transition-duration:.01ms!important;}
}

.blank-option.selected{border-color:var(--accent);background:rgba(139,124,255,.22);}
.blank-option:disabled{opacity:.65;cursor:default;}
.blank-option.answer-correct{border-color:#35c98a;background:rgba(53,201,138,.14);}
.blank-slot.correct{border-color:#35c98a;background:rgba(53,201,138,.14);}
.blank-slot.wrong{border-color:#ff6b75;background:rgba(255,107,117,.12);}
.blank-feedback.correct{color:#35c98a;}
.blank-feedback.wrong{color:#ff7b84;}


/* FULLSCREEN GAME LAYOUT + STRONGER READABILITY */


/* Make answer boards readable at a glance */


/* In-scene end screens: results stay inside the actual game viewport */


/* ============ FINAL UI / MOBILE FRIENDLY POLISH ============ */
:root{
  --panel:rgba(22,20,48,.78);
  --panel-strong:rgba(31,28,67,.92);
  --glow:0 12px 34px rgba(104,88,255,.18);
}
body{
  font-family:Inter,"Segoe UI",system-ui,-apple-system,sans-serif;
  background:
    radial-gradient(ellipse at 50% -15%,rgba(125,105,255,.12),transparent 52%),
    #07060f;
}
.screen{
  scrollbar-width:thin;
  scrollbar-color:rgba(160,145,255,.35) transparent;
}
.screen::-webkit-scrollbar{width:5px}
.screen::-webkit-scrollbar-thumb{background:rgba(160,145,255,.35);border-radius:99px}
.title{filter:drop-shadow(0 8px 26px rgba(139,124,255,.32))}
.page-title{filter:drop-shadow(0 5px 18px rgba(139,124,255,.18))}
.btn,.game-card{
  -webkit-tap-highlight-color:transparent;
}
.btn{
  border:1px solid rgba(255,255,255,.12);
  transition:transform .16s ease,filter .16s ease,box-shadow .16s ease;
}
.btn:focus-visible,.game-card:focus-visible{
  outline:3px solid rgba(174,161,255,.95);
  outline-offset:3px;
}
.game-menu{gap:12px}
.game-card{
  position:relative;
  min-width:0;
  min-height:118px;
  padding:20px 12px;
  border-radius:20px;
  border-color:rgba(190,180,255,.16);
  background:linear-gradient(150deg,rgba(45,39,88,.62),rgba(17,17,39,.78));
  box-shadow:0 8px 24px rgba(0,0,0,.16),inset 0 1px 0 rgba(255,255,255,.06);
}
.game-card:active{transform:scale(.975)}
.game-icon{font-size:34px}
.game-name{font-size:calc((14px) * var(--game-font-scale,1));line-height:1.25;overflow-wrap:anywhere}
.modal{backdrop-filter:blur(12px)}
.modal-card,.win-card{
  border:1px solid rgba(190,180,255,.2);
  border-radius:24px;
  background:linear-gradient(150deg,rgba(35,31,76,.98),rgba(13,23,45,.98));
  box-shadow:0 24px 70px rgba(0,0,0,.5),inset 0 1px 0 rgba(255,255,255,.08);
}
.back{
  top:calc(12px + var(--safe-top));
  left:calc(12px + var(--safe-left));
  min-height:42px;
  padding:9px 15px;
  background:rgba(17,16,39,.88);
  border-color:rgba(190,180,255,.22);
}
.mute-btn{
  width:46px;height:46px;
  bottom:calc(12px + var(--safe-bottom));
  right:calc(12px + var(--safe-right));
  background:rgba(17,16,39,.9);
  border-color:rgba(190,180,255,.22);
}


@media (max-width:600px){
  html,body{width:100%;min-height:100%;overflow:hidden}
  .screen{
    gap:12px;
    padding:
      calc(64px + var(--safe-top))
      calc(12px + var(--safe-right))
      calc(68px + var(--safe-bottom))
      calc(12px + var(--safe-left));
  }
  #screen-home{
    justify-content:center;
    gap:16px;
    padding-top:calc(18px + var(--safe-top));
    padding-bottom:calc(72px + var(--safe-bottom));
  }
  .title{
    font-size:calc((clamp(38px,11vw,56px)) * var(--game-font-scale,1));
    letter-spacing:-1.5px;
    max-width:100%;
  }
  .subtitle{max-width: min(92vw,390px);font-size:13px}
  .game-menu{
    width:min(100%,460px);
    grid-template-columns:repeat(2,minmax(0,1fr));
    gap:10px;
    margin-top:4px;
  }
  .game-card{
    min-height:104px;
    padding:14px 8px;
    gap:8px;
    border-radius:17px;
  }
  .game-icon{font-size:29px}
  .game-name{font-size:calc((12px) * var(--game-font-scale,1));letter-spacing:.15px}
  .lesson-grid{width:100%;gap:10px}
  .lesson-grid .btn{min-height:52px;padding:14px 12px;font-size:14px}
  .btn{min-height:46px;padding:12px 18px}
  .btn.ghost{min-height:42px;padding:10px 16px}
  .back{font-size:calc((12px) * var(--game-font-scale,1));min-height:40px;padding:8px 12px}
  .modal{align-items:center;overflow-y:auto}
  .modal-card,.win-card{
    width:min(100%,420px);
    max-height:calc(100dvh - 32px - var(--safe-top) - var(--safe-bottom));
    overflow-y:auto;
    padding:22px 16px;
    border-radius:21px;
  }
  .mute-btn{width:42px;height:42px;font-size:17px}


}
@media (max-width:380px){
  .game-menu{grid-template-columns:repeat(2,minmax(0,1fr));gap:8px}
  .game-card{min-height:94px;padding:12px 5px}
  .game-icon{font-size:26px}
  .game-name{font-size:11px}
  .page-title{font-size:21px}
}
@media (max-height:520px) and (orientation:landscape){
  .screen{padding-top:54px;padding-bottom:12px;gap:8px}
  #screen-home{padding-top:10px;padding-bottom:12px;gap:8px}


}
@media (hover:none){
  .game-card:hover:not(:disabled),.btn:hover:not(:disabled){
    transform:none;
    box-shadow:initial;
  }
  .game-card:active,.btn:active:not(:disabled){
    transform:scale(.97);
  }
}


/* ========== MOBILE & PERFORMANCE PATCH ========== */
@media (max-width: 700px){
  html,body{height:100%;height:100dvh;}
  .screen{padding:18px 12px;gap:12px;}
  #screen-puzzle.active,#screen-memory.active,#screen-match.active,#screen-lesson.active{padding-top:64px;}


  .back{top:8px;left:8px;padding:9px 12px;}
  .progress{width:min(90vw,540px);}
  .btn,.game-card{touch-action:manipulation;}
  .btn{min-height:46px;}
  .game-card{padding:16px 10px;transition:none;}
  .game-card:hover:not(:disabled),.btn:hover:not(:disabled){transform:none;box-shadow:none;}
}

@media (prefers-reduced-motion:reduce){
  *,*::before,*::after{animation-duration:.01ms!important;animation-iteration-count:1!important;transition-duration:.01ms!important;scroll-behavior:auto!important;}
}


/* ===== MOBILE UI REFINEMENT: compact header + adaptive controls ===== */
@media (max-width:700px){
  .screen{padding-left:clamp(10px,3vw,18px)!important;padding-right:clamp(10px,3vw,18px)!important;gap:clamp(10px,2.5vh,15px)!important;}
  .back{left:calc(8px + var(--safe-left))!important;top:calc(8px + var(--safe-top))!important;min-width:0!important;width:auto!important;max-width:42vw;min-height:38px!important;padding:8px 11px!important;border-radius:12px!important;font-size:calc((12px) * var(--game-font-scale,1)) !important;white-space:nowrap;}
  .progress{right:calc(8px + var(--safe-right))!important;top:calc(8px + var(--safe-top))!important;left:auto!important;width:auto!important;max-width:48vw!important;min-height:38px;padding:6px 9px!important;gap:7px!important;border-radius:12px!important;}
  .progress-bar{width:clamp(20px,7vw,36px)!important;height:4px!important;flex:0 1 auto;}
  .progress-text{font-size:calc((10px) * var(--game-font-scale,1)) !important;letter-spacing:.2px!important;min-width:32px!important;white-space:nowrap;}
  #screen-puzzle.active,#screen-memory.active,#screen-match.active,#screen-blank.active,#screen-spelling.active,#screen-pronunciation.active,#screen-lesson.active{padding-top:calc(62px + var(--safe-top))!important;}
  .page-title,.game-title{max-width:100%;overflow-wrap:anywhere;}
  .game-menu{width:min(100%,520px)!important;grid-template-columns:repeat(2,minmax(0,1fr))!important;gap:10px!important;}
  .game-card{min-width:0;min-height:92px!important;padding:13px 9px!important;border-radius:16px!important;}
  .game-icon{font-size:calc((clamp(24px,7vw,31px)) * var(--game-font-scale,1)) !important;}
  .game-name{font-size:calc((clamp(11px,3.4vw,14px)) * var(--game-font-scale,1)) !important;}
  .lesson-grid{width:100%!important;}
  .btn{max-width:100%;white-space:normal;}
  .mute-btn{width:42px;height:42px;right:calc(10px + var(--safe-right));bottom:calc(10px + var(--safe-bottom));}
  .match-wrap,.blank-question-card,.tray{max-width:100%;}
  .match-item,.blank-option{min-width:0;overflow-wrap:anywhere;}
}
@media (max-width:420px){
  .back{font-size:calc((11px) * var(--game-font-scale,1)) !important;padding:7px 9px!important;min-height:36px!important;}
  .progress{max-width:46vw!important;padding:5px 7px!important;}
  .progress-text{font-size:calc((9px) * var(--game-font-scale,1)) !important;min-width:28px!important;}
  .progress-bar{width:20px!important;}
  .game-menu{gap:8px!important;}
  .game-card{min-height:84px!important;padding:10px 6px!important;}
}
/* Driving controls are sized from the available viewport, not a fixed oversized touch target. */


/* FINAL MOBILE FIX: no control overflow; reserved top corners keep Back and progress separate. */


.match-item.right{padding:8px!important;}


/* ========== COMPLETE PHONE & TABLET LAYOUT ========== */
@media (max-width:700px){
  html,body{
    width:100%;height:100%;height:100dvh;min-height:100%;
    overflow:hidden;
  }
  body{overscroll-behavior:none;}
  .screen{
    width:100%;min-width:0;min-height:100dvh;
    box-sizing:border-box;
    padding-top:calc(18px + var(--safe-top));
    padding-right:calc(clamp(10px,3vw,18px) + var(--safe-right));
    padding-bottom:calc(68px + var(--safe-bottom));
    padding-left:calc(clamp(10px,3vw,18px) + var(--safe-left));
    gap:clamp(10px,2.2vh,15px);
    overflow-x:hidden;overflow-y:auto;
    overscroll-behavior-y:contain;
    -webkit-overflow-scrolling:touch;
    scroll-padding-top:calc(64px + var(--safe-top));
    scroll-padding-bottom:calc(72px + var(--safe-bottom));
  }
  .screen.active{min-height:100dvh;}
  #screen-home{
    justify-content:center;
    padding-top:calc(20px + var(--safe-top));
    padding-bottom:calc(76px + var(--safe-bottom));
    gap:clamp(12px,2.5vh,18px);
  }
  .title{
    max-width:100%;font-size:calc((clamp(38px,11vw,58px)) * var(--game-font-scale,1));
    letter-spacing:-1.5px;line-height:1.04;
  }
  .page-title{
    width:100%;max-width:100%;font-size:calc((clamp(22px,6.6vw,32px)) * var(--game-font-scale,1));
    line-height:1.2;letter-spacing:-.6px;overflow-wrap:anywhere;
  }
  .game-title{max-width:100%;font-size:calc((clamp(13px,3.8vw,17px)) * var(--game-font-scale,1));}
  .subtitle{max-width:100%;font-size:calc((clamp(12px,3.6vw,14px)) * var(--game-font-scale,1));line-height:1.5;}
  .btn{
    min-height:46px;max-width:100%;padding:12px 17px;
    font-size:calc((clamp(13px,3.7vw,15px)) * var(--game-font-scale,1));line-height:1.25;
    white-space:normal;overflow-wrap:anywhere;touch-action:manipulation;
  }
  .btn.ghost{min-height:44px;padding:10px 15px;}
  .back{
    top:calc(8px + var(--safe-top))!important;
    left:calc(8px + var(--safe-left))!important;
    max-width:40vw;min-width:0;min-height:40px;
    padding:8px 11px;font-size:calc((12px) * var(--game-font-scale,1));line-height:1.15;
    white-space:nowrap;z-index:40;
  }
  .mute-btn{
    width:42px;height:42px;right:calc(10px + var(--safe-right));
    bottom:calc(10px + var(--safe-bottom));z-index:60;
  }
  #screen-lessons.active,#screen-lesson.active,#screen-learn.active,
  #screen-puzzle.active,#screen-memory.active,#screen-match.active,#screen-blank.active,#screen-spelling.active,#screen-pronunciation.active{
    padding-top:calc(64px + var(--safe-top));
    padding-bottom:calc(76px + var(--safe-bottom));
  }
  #screen-learn.active{justify-content:flex-start;}
  .lesson-grid,.game-menu{width:100%;max-width:520px;min-width:0;}
  .lesson-grid{gap:10px;}
  .lesson-grid .btn{
    width:100%;min-width:0;min-height:54px;padding:12px 8px;
    font-size:calc((clamp(12px,3.5vw,15px)) * var(--game-font-scale,1));white-space:normal;
    overflow-wrap:anywhere;text-overflow:clip;
  }
  .game-menu{
    grid-template-columns:repeat(2,minmax(0,1fr));
    gap:clamp(8px,2.2vw,12px);margin-top:4px;
  }
  .game-card{
    min-width:0;min-height:clamp(88px,13vh,112px);
    padding:clamp(10px,3vw,16px) 7px;
    gap:7px;border-radius:16px;touch-action:manipulation;
  }
  .game-icon{font-size:calc((clamp(25px,7.4vw,32px)) * var(--game-font-scale,1));}
  .game-name{
    max-width:100%;font-size:calc((clamp(11px,3.25vw,14px)) * var(--game-font-scale,1));
    line-height:1.25;overflow-wrap:anywhere;
  }
  .lesson-status-link{max-width:100%;font-size:calc((clamp(12px,3.5vw,15px)) * var(--game-font-scale,1));}

  /* Word learning */
  .learn-progress{font-size:calc((11px) * var(--game-font-scale,1));padding:6px 12px;}
  .learn-card{
    width:100%;max-width:560px;min-width:0;
    min-height:clamp(190px,32dvh,260px);
    padding:clamp(18px,5vw,28px);
    gap:clamp(8px,2vh,13px);border-radius:20px;
  }
  .learn-label{font-size:calc((9px) * var(--game-font-scale,1));letter-spacing:2px;}
  .learn-word{font-size:calc((clamp(28px,7.5vw,43px)) * var(--game-font-scale,1));line-height:1.16;}
  .learn-meaning{font-size:calc((clamp(21px,5.8vw,32px)) * var(--game-font-scale,1));line-height:1.3;}
  .learn-navigation{width:100%;max-width:560px;gap:9px;}
  .learn-navigation .btn{flex:1;min-width:0;min-height:48px;padding:11px 8px;font-size:calc((clamp(12px,3.4vw,14px)) * var(--game-font-scale,1));}

  /* Puzzle */
  .board{width:min(92vw,46vh,390px);max-width:100%;gap:clamp(5px,1.8vw,8px);}
  .cell{min-width:0;min-height:0;padding:4px;border-radius:11px;}
  .cell .hint{font-size:calc((clamp(12px,3.6vw,17px)) * var(--game-font-scale,1));line-height:1.2;overflow-wrap:anywhere;}
  .tray{
    width:100%;max-width:440px;min-width:0;
    gap:clamp(6px,1.8vw,9px);padding:10px;margin-top:5px;
  }
  .tile{
    width:clamp(52px,16.5vw,68px);min-height:58px;
    aspect-ratio:1.12/1;border-radius:11px;
  }
  .tile-label{font-size:calc((clamp(10px,2.9vw,13px)) * var(--game-font-scale,1));padding:4px;line-height:1.2;}
  #btnCheck{margin-top:5px;padding:12px 24px;}

  /* Memory */
  .memory-grid{
    width:min(100%,420px);max-width:420px;gap:clamp(7px,2vw,10px);
    grid-template-columns:repeat(3,minmax(0,1fr));
    grid-auto-rows:auto;margin-top:4px;
  }
  .mem-card{width:100%;min-width:0;aspect-ratio:1/1;}
  .mem-face{padding:5px;overflow-wrap:anywhere;}
  .mem-front,.mem-front.fa{font-size:calc((clamp(10px,3.2vw,14px)) * var(--game-font-scale,1));line-height:1.2;}

  /* Match */
  .match-wrap{
    width:100%;max-width:540px;min-width:0;
    gap:clamp(7px,2.2vw,12px);padding:10px 4px;
    --match-row-height:clamp(58px,15.5vw,78px);
  }
  .match-col{min-width:0;gap:8px;}
  .match-item,.match-item.left,.match-item.right{
    min-width:0;min-height:48px;padding:6px 5px;
    border-radius:10px;font-size:calc((clamp(11px,3.1vw,14px)) * var(--game-font-scale,1));
    line-height:1.2;overflow-wrap:anywhere;word-break:normal;
  }
  #btnConfirmMatch{width:min(100%,320px);min-height:48px;margin:6px auto 16px;}
  #matchFeedback{width:100%;}

  /* Fill in the blank */
  .blank-question-card{width:100%;max-width:620px;min-width:0;padding:clamp(14px,4vw,20px);gap:14px;}
  .blank-question{min-height:76px;font-size:calc((clamp(17px,4.8vw,23px)) * var(--game-font-scale,1));line-height:1.65;gap:6px;}
  .blank-slot{min-width:84px;min-height:44px;padding:5px 8px;}
  .blank-options{gap:8px;}
  .blank-option{min-width:0;min-height:44px;padding:10px 12px;font-size:calc((clamp(12px,3.5vw,14px)) * var(--game-font-scale,1));overflow-wrap:anywhere;}
  .blank-feedback{font-size:calc((12px) * var(--game-font-scale,1));line-height:1.45;}
  .blank-actions{width:100%;gap:8px;}
  .blank-actions .btn{flex:1;min-width:0;}

  /* Dialogs and result panels */
  .modal,.win{align-items:center;justify-content:center;overflow-y:auto;}
  .modal-card,.win-card{
    width:min(100%,420px);max-width:100%;max-height:calc(100dvh - 28px - var(--safe-top) - var(--safe-bottom));
    overflow-y:auto;padding:clamp(18px,5vw,24px) clamp(14px,4vw,20px);
    border-radius:20px;gap:10px;
  }
  .win-card h2{font-size:calc((clamp(20px,5.5vw,25px)) * var(--game-font-scale,1));line-height:1.2;overflow-wrap:anywhere;}
  .win-card p{font-size:calc((clamp(15px,4.2vw,18px)) * var(--game-font-scale,1));}
  .win-emoji{font-size:calc((42px) * var(--game-font-scale,1));}
  .win-actions{width:100%;gap:8px;}
  .win-actions .btn{flex:1;min-width:0;padding:10px 8px;}
  .review-counts{gap:7px;}
  .review-count{padding:8px 5px;}
  .review-count strong{font-size:calc((23px) * var(--game-font-scale,1));}
  .review-count span{font-size:calc((9px) * var(--game-font-scale,1));letter-spacing:.5px;}
  .review-list{max-height:32dvh;}
}

/* Short phone screens and landscape phones */
@media (max-width:700px) and (orientation:landscape){
  .screen{gap:8px;padding-bottom:calc(16px + var(--safe-bottom));}
  #screen-home{gap:8px;padding-top:calc(8px + var(--safe-top));padding-bottom:calc(54px + var(--safe-bottom));}
  #screen-lessons.active,#screen-lesson.active,#screen-learn.active,
  #screen-puzzle.active,#screen-memory.active,#screen-match.active,#screen-blank.active,#screen-spelling.active,#screen-pronunciation.active{
    padding-top:calc(54px + var(--safe-top));padding-bottom:calc(18px + var(--safe-bottom));
  }
  #screen-learn.active{justify-content:flex-start;}
  .learn-card{min-height:clamp(135px,42dvh,190px);padding:14px 20px;gap:7px;}
  .learn-word{font-size:calc((clamp(25px,5vw,36px)) * var(--game-font-scale,1));}
  .learn-meaning{font-size:calc((clamp(19px,4vw,27px)) * var(--game-font-scale,1));}
  .learn-navigation .btn{min-height:42px;padding:8px;}
  .board{width:min(48vw,50vh,300px);}
  .tray{width:min(100%,520px);padding:7px;gap:6px;}
  .tile{width:clamp(48px,8vw,64px);min-height:48px;}
  .memory-grid{width:min(100%,380px);grid-template-columns:repeat(4,minmax(0,1fr));gap:7px;}
  .match-wrap{--match-row-height:clamp(48px,13vh,64px);padding:6px 4px;}
  .match-col{gap:6px;}
  .match-item,.match-item.left,.match-item.right{font-size:calc((clamp(10px,1.8vw,12px)) * var(--game-font-scale,1));padding:4px;}
  .blank-question-card{padding:12px;gap:9px;}
  .blank-question{min-height:56px;font-size:calc((clamp(16px,3vw,20px)) * var(--game-font-scale,1));}
  .blank-option{min-height:38px;padding:7px 10px;}
}
@media (max-width:360px) and (orientation:portrait){
  .game-menu{grid-template-columns:repeat(2,minmax(0,1fr));gap:7px;}
  .game-card{min-height:88px;padding:9px 5px;}
  .game-name{font-size:calc((11px) * var(--game-font-scale,1));}
  .learn-navigation{gap:7px;}
  .learn-navigation .btn{font-size:calc((11px) * var(--game-font-scale,1));padding:9px 5px;}
  .match-wrap{gap:6px;padding:8px 2px;}
  .match-item,.match-item.left,.match-item.right{font-size:calc((10px) * var(--game-font-scale,1));padding:4px;}
}

/* Avoid accidental zooming and keep all controls reachable on touch devices. */
@media (hover:none) and (pointer:coarse){
  button{ -webkit-tap-highlight-color:transparent; }
  .btn,.game-card,.match-item,.blank-option{touch-action:manipulation;}
  .tile,.match-item,.blank-option{touch-action:none;}
  .btn:active,.game-card:active{transform:scale(.98);}
}



/* ============ BUILDER-REQUESTED POLISH ============ */
[hidden]{display:none!important;}
.cell .hint{
  color:rgba(255,255,255,.82);
  font-size:calc((clamp(11px,3vw,15px)) * var(--game-font-scale,1));
  font-weight:900;
  letter-spacing:.15px;
  text-shadow:0 2px 7px rgba(0,0,0,.78),0 0 14px rgba(139,124,255,.42);
  background:rgba(7,6,15,.16);
  border-radius:8px;
}
.title{font-size:calc((clamp(40px,10.5vw,76px)) * var(--game-font-scale,1));}
.page-title{font-size:calc((clamp(26px,6.3vw,40px)) * var(--game-font-scale,1));}
.game-title{font-size:calc((clamp(16px,3.8vw,20px)) * var(--game-font-scale,1));}
.subtitle{font-size:calc((clamp(14px,3.6vw,18px)) * var(--game-font-scale,1));}
.lesson-status-link{font-size:calc((clamp(14px,3.6vw,17px)) * var(--game-font-scale,1));}
.lesson-grid .btn{font-size:calc((16px) * var(--game-font-scale,1));min-height:58px;}
.game-name{font-size:calc((16px) * var(--game-font-scale,1));}
.game-icon{font-size:calc((36px) * var(--game-font-scale,1));}
.progress-text{font-size:calc((13px) * var(--game-font-scale,1));}
.mem-stats{font-size:calc((12px) * var(--game-font-scale,1));}
.mem-stats b{font-size:calc((14px) * var(--game-font-scale,1));}
.tile-label{font-size:calc((clamp(12px,2.9vw,15px)) * var(--game-font-scale,1));}
.match-item{font-size:calc((clamp(14px,3.2vw,17px)) * var(--game-font-scale,1));}
.learn-label{font-size:calc((11px) * var(--game-font-scale,1));}
.learn-progress{font-size:calc((13px) * var(--game-font-scale,1));}
.learn-navigation .btn{font-size:calc((15px) * var(--game-font-scale,1));}
.blank-question{font-size:calc((clamp(19px,4.2vw,26px)) * var(--game-font-scale,1));}
.blank-option{font-size:calc((15px) * var(--game-font-scale,1));}
.blank-feedback{font-size:calc((14px) * var(--game-font-scale,1));}
.game-menu.single-column{grid-template-columns:minmax(0,1fr)!important;}
.game-menu.single-column .game-card{
  width:100%;min-height:76px;flex-direction:row;justify-content:flex-start;
  text-align:left;padding:15px 20px;gap:15px;
}
.game-menu.single-column .game-icon{width:42px;flex:0 0 42px;text-align:center;}
.game-menu.single-column .game-name{text-align:left;}
@media(max-width:520px){
  .lesson-grid .btn{font-size:calc((16px) * var(--game-font-scale,1));min-height:56px;padding:16px 14px;}
  .game-menu.single-column .game-card{min-height:70px;padding:13px 15px;}
  .game-name{font-size:calc((15px) * var(--game-font-scale,1));}
  .blank-option{font-size:calc((14px) * var(--game-font-scale,1));}
}


/* Magical purple / glass theme */
:root{
  --bg:#100044;--accent:#a34cff;--accent-soft:#7137df;
  --success:#42e5c1;--danger:#ff709f;--text:#fff8ff;
  --muted:rgba(255,239,255,.72);--dim:rgba(255,239,255,.42);
  --border:rgba(232,190,255,.22);--border-strong:rgba(255,226,255,.38);
  --game-font-scale:1;
}
html{font-size:calc((16px) * var(--game-font-scale,1));}
body{
  font-size:calc((1rem) * var(--game-font-scale,1));
  background:
    radial-gradient(ellipse at 50% 0%,rgba(190,72,255,.34),transparent 46%),
    radial-gradient(ellipse at 100% 75%,rgba(74,38,255,.28),transparent 42%),
    linear-gradient(145deg,#16005a 0%,#32008c 48%,#100044 100%);
}
#bg{
  background:
    radial-gradient(circle at 20% 15%,rgba(255,112,244,.25),transparent 50%),
    radial-gradient(circle at 85% 90%,rgba(77,212,255,.16),transparent 55%),
    linear-gradient(145deg,#16005a,#260078 55%,#100044);
}
.panel,.game-card,.learn-card,.modal-card,.cell,.rule,.creators-card,
.progress,.learn-progress,.mem-stats,.back,.mute-btn,.game-menu .btn,
.lesson-grid .btn,.blank-option,.blank-slot,.review-card{
  backdrop-filter:blur(18px) saturate(145%);
  -webkit-backdrop-filter:blur(18px) saturate(145%);
}
.game-card,.learn-card,.modal-card,.creators-card{
  border-color:rgba(236,190,255,.3);
  box-shadow:0 18px 48px rgba(13,0,50,.34),inset 0 1px rgba(255,255,255,.18);
}
#btnTheme{
  position:fixed;left:16px;bottom:16px;z-index:61;width:46px;height:46px;
  border-radius:50%;border:1px solid rgba(255,255,255,.4);
  background:linear-gradient(145deg,rgba(255,255,255,.3),rgba(174,100,255,.28));
  color:#fff;font-size:calc((24px) * var(--game-font-scale,1));text-shadow:0 2px 10px rgba(255,255,255,.45);cursor:pointer;display:flex;align-items:center;
  justify-content:center;backdrop-filter:blur(16px);
  box-shadow:0 8px 26px rgba(0,0,0,.24),inset 0 1px rgba(255,255,255,.35);
}
#btnTheme:hover{transform:translateY(-2px);filter:brightness(1.12)}
body[data-theme="light"]{
  --bg:#f4eaff;--accent:#8645e8;--accent-soft:#b16cff;
  --success:#159f85;--danger:#d94d79;--text:#35145d;
  --muted:rgba(58,26,91,.72);--dim:rgba(58,26,91,.48);
  --border:rgba(117,64,174,.18);--border-strong:rgba(117,64,174,.3);
  background:
    radial-gradient(ellipse at 10% 0%,rgba(255,194,246,.9),transparent 42%),
    radial-gradient(ellipse at 100% 18%,rgba(183,218,255,.9),transparent 40%),
    linear-gradient(145deg,#fff8ff 0%,#f0e2ff 48%,#dceaff 100%);
  color:var(--text);
}
body[data-theme="light"] #bg{
  background:
    radial-gradient(circle at 15% 15%,rgba(255,175,236,.58),transparent 48%),
    radial-gradient(circle at 85% 80%,rgba(140,193,255,.52),transparent 54%),
    linear-gradient(145deg,#fff8ff,#efe2ff 55%,#dceaff);
}
body[data-theme="light"] .game-card,
body[data-theme="light"] .learn-card,
body[data-theme="light"] .modal-card,
body[data-theme="light"] .creators-card{
  color:#35145d;
  background:linear-gradient(145deg,rgba(255,255,255,.82),rgba(245,232,255,.66));
  border-color:rgba(126,77,180,.24);
  box-shadow:0 18px 42px rgba(108,67,155,.14),inset 0 1px rgba(255,255,255,.9);
}
body[data-theme="light"] .game-name,
body[data-theme="light"] .subtitle,
body[data-theme="light"] .page-title,
body[data-theme="light"] .learn-label,
body[data-theme="light"] .learn-progress,
body[data-theme="light"] .game-title,
body[data-theme="light"] .creators-card h2{color:#5b2b87}
body[data-theme="light"] .mute-btn,
body[data-theme="light"] #btnTheme,
body[data-theme="light"] .back{
  color:#55277f;background:rgba(255,255,255,.68);
  border-color:rgba(126,77,180,.25);box-shadow:0 6px 22px rgba(108,67,155,.13);
}
body[data-theme="light"] .cell{
  background:rgba(255,255,255,.48);border-color:rgba(112,67,158,.22);
  box-shadow:inset 0 2px 10px rgba(97,55,143,.08);
}
body[data-theme="light"] .blank-option,
body[data-theme="light"] .blank-slot,
body[data-theme="light"] .review-card{
  color:#45216b;background:rgba(255,255,255,.76);
  border-color:rgba(112,67,158,.22);
}
body[data-theme="light"] .btn.ghost{
  color:#54267e;background:rgba(255,255,255,.62);
  border-color:rgba(112,67,158,.22);
}
@media(max-width:520px){#btnTheme{bottom:16px;left:14px}}


/* ===== MAGICAL UI REFINEMENT v2 ===== */
:root{
  --ui-glass:rgba(255,255,255,.085);
  --ui-glass-strong:rgba(255,255,255,.14);
  --ui-shadow:0 18px 46px rgba(13,0,50,.34);
  --ui-highlight:inset 0 1px 0 rgba(255,255,255,.22);
}
body{isolation:isolate}
#bg{background:
  radial-gradient(ellipse at 50% 4%,rgba(199,104,255,.34),transparent 46%),
  radial-gradient(ellipse at 4% 78%,rgba(90,61,255,.24),transparent 44%),
  radial-gradient(ellipse at 100% 80%,rgba(0,210,255,.13),transparent 40%),
  linear-gradient(145deg,#16004f 0%,#2b087c 48%,#100044 100%)}
#bg::before{opacity:.34;filter:blur(58px);animation:ambientDrift 18s ease-in-out infinite alternate}
#bg::after{opacity:.25;filter:blur(62px);animation:ambientDrift 24s ease-in-out infinite alternate-reverse}
@keyframes ambientDrift{from{transform:translate3d(-2%,0,0) scale(.96)}to{transform:translate3d(3%,2%,0) scale(1.08)}}
.screen.active{animation:screenIn .48s cubic-bezier(.2,.8,.2,1)}
.title{filter:drop-shadow(0 10px 30px rgba(164,76,255,.5));}
.page-title{filter:drop-shadow(0 5px 18px rgba(164,76,255,.3))}
.btn{
  position:relative;overflow:hidden;
  background:linear-gradient(125deg,#a84dff 0%,#7045e8 52%,#3f82e9 100%);
  border:1px solid rgba(255,255,255,.25);
  box-shadow:0 10px 28px rgba(112,69,232,.34),inset 0 1px 0 rgba(255,255,255,.3);
}
.btn::after{
  content:"";position:absolute;inset:-120% auto -120% -35%;width:24%;
  transform:rotate(22deg);background:linear-gradient(90deg,transparent,rgba(255,255,255,.25),transparent);
  transition:left .55s ease;pointer-events:none
}
.btn:hover:not(:disabled)::after{left:125%}
.btn:focus-visible,.game-card:focus-visible,.mute-btn:focus-visible,#btnTheme:focus-visible{
  outline:3px solid rgba(255,226,255,.95);outline-offset:3px
}
.game-card{
  backdrop-filter:blur(18px) saturate(150%);
  -webkit-backdrop-filter:blur(18px) saturate(150%);
  box-shadow:0 10px 28px rgba(10,0,40,.22),inset 0 1px 0 rgba(255,255,255,.14);
  transition:transform .22s cubic-bezier(.2,.8,.2,1),box-shadow .22s,border-color .22s,background .22s;
}
.game-card:hover:not(:disabled){
  transform:translateY(-5px) scale(1.015);
  border-color:rgba(239,197,255,.62);
  box-shadow:0 18px 34px rgba(10,0,40,.3),0 0 24px rgba(168,77,255,.18),inset 0 1px 0 rgba(255,255,255,.2)
}
.game-icon{filter:drop-shadow(0 5px 12px rgba(179,113,255,.45));transition:transform .25s}
.game-card:hover .game-icon{transform:translateY(-3px) rotate(-4deg) scale(1.08)}
.game-name{line-height:1.35}
.progress,.back,.mute-btn,#btnTheme{
  background:linear-gradient(145deg,rgba(255,255,255,.18),rgba(255,255,255,.055));
  border:1px solid rgba(240,213,255,.3);
  box-shadow:0 8px 26px rgba(7,0,30,.25),inset 0 1px 0 rgba(255,255,255,.16);
  backdrop-filter:blur(18px) saturate(150%);
  -webkit-backdrop-filter:blur(18px) saturate(150%);
}
.progress{gap:11px}
.progress-bar{height:7px;border-radius:20px;background:rgba(255,255,255,.15)}
.progress-fill{background:linear-gradient(90deg,#ff9df2,#ffe36b,#58e8e0);box-shadow:0 0 12px rgba(255,210,110,.45)}
.mute-btn,#btnTheme{transition:transform .2s,box-shadow .2s,filter .2s}
.mute-btn:hover,#btnTheme:hover{transform:translateY(-3px) scale(1.06);filter:brightness(1.15);box-shadow:0 12px 30px rgba(8,0,40,.38),0 0 18px rgba(190,120,255,.25)}
.mute-btn:active,#btnTheme:active{transform:scale(.94)}
.modal{background:rgba(11,0,34,.72);backdrop-filter:blur(16px);-webkit-backdrop-filter:blur(16px)}
.modal-card,.win-card{
  background:linear-gradient(145deg,rgba(92,46,153,.82),rgba(24,22,76,.88));
  border:1px solid rgba(238,205,255,.32);
  box-shadow:0 28px 80px rgba(5,0,28,.55),inset 0 1px 0 rgba(255,255,255,.2);
}
.learn-card,.cell,.rule,.tray,.match-item,.blank-option,.blank-slot{
  backdrop-filter:blur(16px) saturate(140%);
  -webkit-backdrop-filter:blur(16px) saturate(140%);
  box-shadow:0 10px 28px rgba(7,0,30,.18),inset 0 1px 0 rgba(255,255,255,.12);
}
.learn-card{border-color:rgba(238,205,255,.28);background:linear-gradient(145deg,rgba(156,91,255,.24),rgba(255,255,255,.065))}
.cell,.match-item,.blank-option,.blank-slot{transition:transform .18s ease,border-color .18s,background .18s,box-shadow .18s}
.cell:active,.match-item:active,.blank-option:active{transform:scale(.97)}
#btnTheme{left:calc(12px + var(--safe-left));bottom:calc(12px + var(--safe-bottom));}
body[data-theme="light"] #bg{
  background:
    radial-gradient(ellipse at 10% 5%,rgba(255,190,237,.82),transparent 44%),
    radial-gradient(ellipse at 90% 15%,rgba(164,206,255,.82),transparent 46%),
    radial-gradient(ellipse at 50% 100%,rgba(212,177,255,.62),transparent 50%),
    linear-gradient(145deg,#fffaff 0%,#f0e3ff 48%,#dceeff 100%);
}
body[data-theme="light"] .game-card{
  color:#45216f;background:linear-gradient(145deg,rgba(255,255,255,.8),rgba(242,229,255,.64));
  border-color:rgba(117,67,170,.22);box-shadow:0 12px 30px rgba(91,52,137,.12),inset 0 1px 0 #fff
}
body[data-theme="light"] .game-card:hover:not(:disabled){border-color:rgba(132,75,198,.45);box-shadow:0 18px 34px rgba(91,52,137,.17),0 0 22px rgba(166,112,235,.16)}
body[data-theme="light"] .progress,body[data-theme="light"] .back,
body[data-theme="light"] .mute-btn,body[data-theme="light"] #btnTheme{
  color:#4b2474;background:linear-gradient(145deg,rgba(255,255,255,.86),rgba(239,226,255,.72));
  border-color:rgba(117,67,170,.22);box-shadow:0 8px 24px rgba(91,52,137,.12),inset 0 1px 0 #fff
}
body[data-theme="light"] .modal{background:rgba(64,35,95,.28)}
body[data-theme="light"] .modal-card,body[data-theme="light"] .win-card{
  background:linear-gradient(145deg,rgba(255,255,255,.96),rgba(239,226,255,.94));
  border-color:rgba(117,67,170,.25);box-shadow:0 28px 70px rgba(91,52,137,.2),inset 0 1px 0 #fff
}
body[data-theme="light"] .modal-card h2,body[data-theme="light"] .modal-card p,
body[data-theme="light"] .creators-card h2{color:#51267d}
body[data-theme="light"] .learn-card{background:linear-gradient(145deg,rgba(255,255,255,.9),rgba(238,224,255,.75));border-color:rgba(117,67,170,.2)}
body[data-theme="light"] .cell,body[data-theme="light"] .match-item,
body[data-theme="light"] .blank-option,body[data-theme="light"] .blank-slot,
body[data-theme="light"] .tray{
  color:#45216f;background:linear-gradient(145deg,rgba(255,255,255,.85),rgba(240,230,255,.72));
  border-color:rgba(117,67,170,.22);box-shadow:0 8px 20px rgba(91,52,137,.1),inset 0 1px 0 #fff
}
body[data-theme="light"] .game-title,body[data-theme="light"] .subtitle,
body[data-theme="light"] .learn-progress,body[data-theme="light"] .mem-stats{color:rgba(65,35,100,.72)}
@media(max-width:600px){
  .screen{gap:clamp(10px,2.1vh,16px)}
  .game-card{min-height:100px}
  .mute-btn{right:calc(12px + var(--safe-right));bottom:calc(12px + var(--safe-bottom))}
  #btnTheme{left:calc(12px + var(--safe-left));bottom:calc(12px + var(--safe-bottom))}
}
@media(prefers-reduced-motion:reduce){
  #bg::before,#bg::after{animation:none!important}
  .btn::after{display:none!important}
}


/* ===== ACCESSIBLE GLASS + 3D INTERACTION PATCH ===== */
:root{
 --glass-a:rgba(255,255,255,.105);--glass-b:rgba(255,255,255,.045);
 --glass-edge:rgba(255,255,255,.24);--glass-glint:rgba(255,255,255,.42);
 --depth-shadow:0 18px 42px rgba(5,0,30,.30),inset 0 1px 0 rgba(255,255,255,.22);
}
body{min-height:100%;-webkit-tap-highlight-color:transparent}
.panel,.game-card,.learn-card,.modal-card,.creators-card,.cell,.rule,
.progress,.learn-progress,.mem-stats,.back,.mute-btn,.game-menu .btn,
.lesson-grid .btn,.blank-option,.blank-slot,.review-card,.tray,.match-item{
 background-color:var(--glass-a);
 border:1px solid var(--glass-edge);
 box-shadow:var(--depth-shadow);
}
.game-card,.learn-card,.cell,.blank-option,.blank-slot,.match-item,.btn,.tile{
 transform-style:preserve-3d;
 transition:transform .22s cubic-bezier(.2,.8,.2,1),box-shadow .22s,border-color .22s,background .22s;
}
.game-card:not(:disabled):hover,.learn-card:hover,.blank-option:hover{
 transform:translateY(-4px) rotateX(2deg);
 box-shadow:0 22px 42px rgba(5,0,30,.28),inset 0 1px 0 rgba(255,255,255,.3);
}
.btn:not(:disabled):active,.game-card:not(:disabled):active{transform:translateY(2px) scale(.985)}
.cell{position:relative;will-change:transform;transform:perspective(850px) rotateX(var(--push-y,0deg)) rotateY(var(--push-x,0deg)) translate3d(var(--push-tx,0px),var(--push-ty,0px),0)}
.cell.over{
 border-style:solid;border-color:rgba(114,245,226,.95);
 background:linear-gradient(145deg,rgba(115,255,228,.25),rgba(160,119,255,.2));
 box-shadow:0 0 0 2px rgba(114,245,226,.2),0 18px 35px rgba(4,0,28,.32),inset 0 2px 0 rgba(255,255,255,.42);
}
.cell.lifted{transform:translateY(5px) scale(.97);filter:saturate(.8)}
.tile{touch-action:none;user-select:none;-webkit-user-select:none;cursor:grab;box-shadow:0 9px 18px rgba(0,0,0,.24),inset 0 1px 0 rgba(255,255,255,.3)}
.tile.dragging{opacity:.22;transform:scale(.94)}
#ghost{pointer-events:none;filter:drop-shadow(0 18px 22px rgba(0,0,0,.35))}
#ghost .tile{transform:perspective(700px) rotateX(7deg) rotateY(-7deg) scale(1.045);border-color:rgba(255,255,255,.6)}
.tray.drag-active{border-color:rgba(122,238,222,.7);box-shadow:0 0 0 2px rgba(122,238,222,.12),var(--depth-shadow)}
:focus-visible{outline:3px solid #65e8d0!important;outline-offset:3px}
button,.btn,.tile,.game-card,.blank-option{-webkit-touch-callout:none}
body[data-theme="light"]{
 --bg:#f4efff;--text:#271344;--muted:#513b70;--dim:#705d89;
 --border:rgba(75,42,119,.2);--border-strong:rgba(75,42,119,.34);
 color:#271344!important;
 background:radial-gradient(ellipse at 10% 0%,#fff 0%,transparent 42%),radial-gradient(ellipse at 100% 20%,#dcecff 0%,transparent 42%),linear-gradient(145deg,#f9f5ff,#e9e0fa 55%,#e0eafa)!important;
}
body[data-theme="light"] #bg{background:radial-gradient(circle at 15% 15%,rgba(255,190,235,.55),transparent 48%),radial-gradient(circle at 85% 80%,rgba(130,180,255,.42),transparent 54%),linear-gradient(145deg,#faf6ff,#e8def8 55%,#dfeafa)!important}
body[data-theme="light"] :is(h1,h2,h3,h4,p,span,label,small,strong,b,em,.hint,.game-name,.game-title,.subtitle,.page-title,.learn-label,.learn-word,.learn-meaning,.learn-progress,.mem-stats,.progress-text,.blank-feedback,.tile-label,.cell .hint,.rule,.section-title){color:#30204a!important}
body[data-theme="light"] :is(.game-card,.learn-card,.modal-card,.creators-card,.cell,.match-item,.blank-option,.blank-slot,.tray,.review-card,.panel,.rule,.progress,.learn-progress,.mem-stats,.back,.mute-btn,#btnTheme){
 color:#30204a!important;
 background:linear-gradient(145deg,rgba(255,255,255,.88),rgba(237,227,251,.78))!important;
 border-color:rgba(86,55,132,.25)!important;
 box-shadow:0 14px 32px rgba(66,39,105,.13),inset 0 1px 0 rgba(255,255,255,.95)!important;
}
body[data-theme="light"] :is(.btn:not(.ghost),.btn.check,.btn.primary){
 color:#fff!important;
 background:linear-gradient(135deg,#7440c7,#985be3)!important;
 border-color:rgba(91,49,147,.35)!important;
 text-shadow:0 1px 2px rgba(30,10,60,.2);
}
body[data-theme="light"] :is(.btn.ghost,.back,.mute-btn,#btnTheme){
 color:#422263!important;background:linear-gradient(145deg,rgba(255,255,255,.94),rgba(230,216,248,.86))!important;
}
body[data-theme="light"] :is(input,textarea,select){
 color:#28163f!important;background:#fff!important;border:1px solid #bba8d5!important;
}
body[data-theme="light"] input::placeholder,body[data-theme="light"] textarea::placeholder{color:#76658c!important;opacity:1}
body[data-theme="light"] .cell.over{background:linear-gradient(145deg,rgba(99,228,199,.36),rgba(198,166,255,.3))!important;border-color:#269d87!important}
body[data-theme="light"] .tile{color:#2c1947!important;background:linear-gradient(145deg,#fff,#e9ddf8)!important;border-color:rgba(88,52,135,.3)!important}
body[data-theme="light"] .modal{color:#30204a}
@media(max-width:600px){
 .screen{width:min(94vw,560px);padding-left:12px;padding-right:12px}
 .game-menu{width:100%;grid-template-columns:repeat(2,minmax(0,1fr))}
 .board{width:min(92vw,55vh,430px);gap:8px}
 .cell{min-width:0;min-height:0;border-radius:13px}
 .tile{min-height:48px;padding:12px 9px}
 .tray{width:100%;padding:10px;gap:8px}
 .blank-option,.blank-slot{min-height:46px;touch-action:pan-y}
 .btn{min-height:46px}
}
@media(hover:none){.game-card:not(:disabled):hover,.learn-card:hover,.blank-option:hover{transform:none}}
@media(prefers-reduced-motion:reduce){*,*::before,*::after{scroll-behavior:auto!important;animation-duration:.01ms!important;transition-duration:.01ms!important}}


body[data-theme="light"] .title,body[data-theme="light"] .page-title{
 background:none!important;-webkit-background-clip:border-box!important;background-clip:border-box!important;
 -webkit-text-fill-color:#30204a!important;color:#30204a!important;filter:none!important;text-shadow:none!important;
}
body[data-theme="light"] .learn-word,body[data-theme="light"] .learn-meaning,
body[data-theme="light"] .game-name,body[data-theme="light"] .tile-label{ text-shadow:none!important }

/* Stability patch: avoid repeating/restarting attention animations during game redraws. */
button, .btn, .game-btn, .option, .blank-option, .match-item, .mem-card {
  animation-iteration-count: 1;
  backface-visibility: hidden;
}
.mem-symbol, .match-item.potential, .match-path.temp, .win-emoji {
  animation: none !important;
}
.match-item.potential { box-shadow: 0 0 0 1px rgba(77,212,198,.22); }
.match-path.temp { stroke-dasharray: 8 8; stroke-dashoffset: 0; }
button:not(:disabled), .btn:not(:disabled), .blank-option:not(:disabled) {
  transition: transform .16s ease, box-shadow .16s ease, background-color .16s ease, border-color .16s ease;
}
@media (prefers-reduced-motion: reduce) {
  button, .btn, .game-btn, .option, .blank-option, .match-item, .mem-card,
  .mem-symbol, .match-path.temp, .win-emoji { animation: none !important; transition: none !important; }
}

/* Stop recurring attention loops that make controls flash after rerenders. */
.btn.check.show{animation:popIn .32s ease-out both!important}
.match-item.potential,.match-path.temp{animation:none!important}
.match-item.potential{box-shadow:0 0 0 1px rgba(77,212,198,.22)!important}
.match-path.temp{stroke-dashoffset:0!important}


/* Universal directional 3D press: the touched edge is physically pushed down. */
:where(button,.btn,.game-card,.back,.mute-btn,#btnTheme,.blank-option,.match-item,.mem-card,[role="button"]){
  --press-rx:0deg;--press-ry:0deg;--press-z:0px;
  transform-style:preserve-3d;transform-origin:center center;backface-visibility:hidden;
  transition:transform 190ms cubic-bezier(.18,.78,.22,1),box-shadow 190ms ease,filter 190ms ease;
}
:where(button,.btn,.game-card,.back,.mute-btn,#btnTheme,.blank-option,.match-item,.mem-card,[role="button"]).directional-press{
  transform:perspective(850px) rotateX(var(--press-rx)) rotateY(var(--press-ry)) translateZ(var(--press-z))!important;
  filter:brightness(.985) saturate(1.04);
  box-shadow:inset 0 3px 9px rgba(0,0,0,.2),inset 0 1px 0 rgba(255,255,255,.18),0 5px 12px rgba(0,0,0,.18)!important;
}
@media(hover:none){:where(button,.btn,.game-card,.back,.mute-btn,#btnTheme,.blank-option,.match-item,.mem-card,[role="button"]){-webkit-tap-highlight-color:transparent}}
@media(prefers-reduced-motion:reduce){:where(button,.btn,.game-card,.back,.mute-btn,#btnTheme,.blank-option,.match-item,.mem-card,[role="button"]){transition-duration:100ms!important}}


/* Pronunciation game */
.pronunciation-card{width:min(100%,620px);margin:18px auto 0;padding:clamp(20px,4vw,30px);border:1px solid var(--border-strong);border-radius:22px;background:linear-gradient(145deg,rgba(255,255,255,.09),rgba(255,255,255,.025));box-shadow:0 16px 42px rgba(0,0,0,.2);text-align:center;display:flex;flex-direction:column;align-items:center;gap:16px}
.pronunciation-prompt{font-size:clamp(15px,3.8vw,18px);font-weight:700;color:var(--muted)}
.pronunciation-play{width:72px;height:72px;border-radius:22px;border:1px solid var(--border-strong);background:linear-gradient(145deg,rgba(139,124,255,.28),rgba(77,212,198,.14));color:var(--text);font-size:32px;cursor:pointer;box-shadow:0 10px 25px rgba(0,0,0,.18)}
.pronunciation-input{width:min(100%,440px);min-height:54px;padding:13px 16px;border:1px solid var(--border-strong);border-radius:13px;background:rgba(255,255,255,.07);color:var(--text);font:700 20px/1.3 inherit;text-align:center;direction:ltr;outline:none}
.pronunciation-input:focus{border-color:var(--accent);box-shadow:0 0 0 3px rgba(139,124,255,.16)}
.pronunciation-feedback{min-height:26px;font-weight:800;color:var(--muted)}
.pronunciation-feedback.good{color:var(--success)}.pronunciation-feedback.bad{color:var(--danger)}
body[data-theme="light"] .pronunciation-card{background:linear-gradient(145deg,rgba(248,247,252,.97),rgba(224,234,243,.96))!important}
body[data-theme="light"] .pronunciation-input{background:#f8f9fc!important;color:#29364b!important}
@media(max-width:520px){.pronunciation-card{padding:18px 13px;gap:13px}.pronunciation-play{width:64px;height:64px}}

/* Spelling game */
.spelling-card{width:min(100%,620px);margin:18px auto 0;padding:clamp(18px,4vw,28px);border:1px solid var(--border-strong);border-radius:22px;background:linear-gradient(145deg,rgba(255,255,255,.09),rgba(255,255,255,.025));box-shadow:0 16px 42px rgba(0,0,0,.2);text-align:center}
.spelling-label{font-size:13px;color:var(--muted);font-weight:700;margin:5px 0 8px}
.spelling-meaning{font-size:clamp(23px,5vw,34px);font-weight:900;min-height:1.6em;margin-bottom:24px;overflow-wrap:anywhere}
.spelling-slots,.spelling-letters{display:flex;flex-wrap:wrap;justify-content:center;gap:9px;direction:ltr;min-height:56px;margin:12px 0 20px}
.spelling-slot{width:clamp(38px,8vw,54px);height:52px;border-radius:12px;border:1px dashed var(--muted);display:grid;place-items:center;font-size:23px;font-weight:900;color:var(--text);background:rgba(255,255,255,.045)}
.spelling-slot.filled{border-style:solid;border-color:var(--accent);background:rgba(139,124,255,.16)}
.spelling-slot.done{border-color:var(--success);background:rgba(77,212,198,.14)}
.spelling-letter{min-width:44px;min-height:48px;padding:8px 13px;border:1px solid var(--border-strong);border-radius:12px;background:rgba(255,255,255,.1);color:var(--text);font-size:20px;font-weight:900;box-shadow:0 5px 12px rgba(0,0,0,.16);touch-action:manipulation}
.spelling-letter:disabled{opacity:.28;transform:scale(.94);box-shadow:none}
.spelling-letter:active{transform:translateY(2px) scale(.97)}
.spelling-feedback{min-height:28px;color:var(--muted);font-weight:700;margin:8px 0 14px}
.spelling-feedback.good{color:var(--success)}.spelling-feedback.bad{color:var(--danger)}
.spelling-feedback{display:none!important}
.spelling-correct-answer{display:none;min-height:1.6em;margin:-5px 0 14px;text-align:center;direction:ltr;font-size:clamp(16px,4vw,20px);font-weight:800;color:var(--success)}
.spelling-correct-answer.visible{display:block}
.spelling-slot.spelling-wrong{border:2px solid var(--danger)!important;background:rgba(255,85,110,.18)!important;color:var(--danger)!important}
.spelling-slot.spelling-correct{border:2px solid var(--success)!important;background:rgba(60,200,150,.16)!important}
@media(max-width:520px){.spelling-card{padding:16px 12px}.spelling-slots,.spelling-letters{gap:7px}.spelling-slot{width:36px;height:44px;font-size:19px}.spelling-letter{min-width:40px;min-height:44px;padding:7px 10px}}


/* Universal responsive 3D control surface */
button,[role="button"]{
 --tilt-x:0deg;--tilt-y:0deg;--tilt-z:0px;--tilt-scale:1;
 transform-style:preserve-3d;backface-visibility:hidden;
 transition:transform .24s cubic-bezier(.2,.8,.2,1),box-shadow .24s ease,filter .24s ease;
 will-change:transform;
}
button.tilt-3d,[role="button"].tilt-3d{
 transform:perspective(900px) rotateX(var(--tilt-x)) rotateY(var(--tilt-y)) translateZ(var(--tilt-z)) scale(var(--tilt-scale)) !important;
 box-shadow:0 18px 30px rgba(0,0,0,.24),0 5px 12px rgba(110,90,255,.2),inset 0 1px 0 rgba(255,255,255,.28) !important;
 filter:saturate(1.12) brightness(1.045);z-index:5;
}
button.tilt-3d > *,[role="button"].tilt-3d > *{transform:translateZ(7px);}
.spelling-letter.spelling-wrong{animation:spellingWrong .22s ease;}
@keyframes spellingWrong{0%,100%{translate:0 0}25%{translate:-5px 0}75%{translate:5px 0}}
@media(hover:none),(pointer:coarse){button.tilt-3d,[role="button"].tilt-3d{transition:transform .16s ease,box-shadow .16s ease;}}
@media(prefers-reduced-motion:reduce){button,[role="button"]{transition:none!important}.spelling-letter.spelling-wrong{animation:none}}

/* Stable controls: no recurring flash/pulse on buttons or game tiles. */
button,.btn,[role="button"],.tile,.blank-option,.match-item,.mem-card{
 animation:none!important;
}
.btn.check.show{animation:none!important;}
.spelling-slot{cursor:pointer;transition:background .18s,border-color .18s,transform .18s;}
.spelling-slot.correct{border-color:var(--success);background:rgba(77,212,198,.18);}
.spelling-slot.wrong{border-color:var(--danger);background:rgba(255,113,143,.2);}
.spelling-letter.chosen{opacity:.42;filter:grayscale(.45);}
button.pointer-tilt,[role="button"].pointer-tilt,.tile.pointer-tilt,.cell.pointer-tilt,
.blank-option.pointer-tilt,.match-item.pointer-tilt,.mem-card.pointer-tilt{
 transform:perspective(850px) rotateX(var(--tilt-x)) rotateY(var(--tilt-y)) translateZ(var(--tilt-depth)) scale(1.025)!important;
 box-shadow:0 16px 28px rgba(0,0,0,.24),0 4px 12px rgba(110,90,255,.2),inset 0 1px 0 rgba(255,255,255,.28)!important;
 filter:saturate(1.1) brightness(1.04);
 z-index:6;
}
button.pointer-tilt>*,[role="button"].pointer-tilt>*{transform:translateZ(6px);}

/* Mobile-friendly spelling layout and touch targets */
@media (max-width: 640px){
  .screen{padding: max(64px, env(safe-area-inset-top) + 52px) 12px calc(22px + env(safe-area-inset-bottom)); gap:12px; align-items:stretch;}
  #screen-spelling.active{align-items:stretch; justify-content:flex-start;}
  #screen-spelling .panel, #screen-spelling .game-panel, #screen-spelling .spelling-panel{width:100%;max-width:100%;}
  #spellingSlots{display:flex;flex-wrap:wrap;justify-content:center;gap:7px;width:100%;}
  #spellingLetters{display:grid;grid-template-columns:repeat(auto-fit,minmax(44px,1fr));gap:8px;width:100%;}
  .spelling-slot,.spelling-letter{min-width:42px;min-height:48px;padding:10px 8px;font-size:clamp(17px,5vw,23px);touch-action:manipulation;}
  #btnSpellingCheck{width:100%;min-height:50px;margin-top:10px;}
  #spellingMeaning{max-width:100%;overflow-wrap:anywhere;font-size:clamp(16px,4.5vw,21px);}
  .game-menu{grid-template-columns:repeat(2,minmax(0,1fr));width:100%;}
  .btn,.game-card,button{touch-action:manipulation;}
}
@media (max-width: 380px){
  #spellingLetters{grid-template-columns:repeat(4,minmax(0,1fr));}
  .spelling-slot,.spelling-letter{min-width:38px;min-height:44px;padding:8px 5px;}
}
@media (hover:none),(pointer:coarse){
  .pointer-tilt{transform:none!important;transition:box-shadow .16s ease,filter .16s ease!important;}
}

/* Warm, soft light theme: bright but never stark white. */
body[data-theme="light"]{
 --bg:#e7eee8!important;--text:#293b37!important;--muted:#586d66!important;--dim:#7a8c84!important;
 --accent:#658f86!important;--accent-soft:#83a99b!important;--success:#328b72!important;--danger:#c65f68!important;
 --border:rgba(62,94,81,.18)!important;--border-strong:rgba(62,94,81,.3)!important;
 background:radial-gradient(ellipse at 8% 4%,rgba(245,215,184,.72),transparent 38%),radial-gradient(ellipse at 95% 18%,rgba(191,218,205,.82),transparent 42%),linear-gradient(145deg,#edf0e5 0%,#e1ebe3 52%,#e8e4d8 100%)!important;
 color:#293b37!important;
}
body[data-theme="light"] #bg{background:radial-gradient(circle at 12% 12%,rgba(238,197,164,.48),transparent 48%),radial-gradient(circle at 86% 78%,rgba(153,196,177,.42),transparent 54%),linear-gradient(145deg,#edf0e5,#dce9df 58%,#e8e2d5)!important}
body[data-theme="light"] :is(.game-card,.learn-card,.modal-card,.creators-card,.cell,.match-item,.blank-option,.blank-slot,.tray,.review-card,.panel,.rule,.progress,.learn-progress,.mem-stats,.back,.mute-btn,#btnTheme){
 color:#293b37!important;background:linear-gradient(145deg,rgba(244,242,225,.94),rgba(220,233,222,.94))!important;
 border-color:rgba(76,111,94,.28)!important;box-shadow:0 12px 28px rgba(58,83,68,.13),inset 0 1px 0 rgba(255,255,255,.62)!important;
}
body[data-theme="light"] :is(.btn:not(.ghost),.btn.check,.btn.primary){background:linear-gradient(135deg,#557f73,#7fa995)!important;color:#fff!important}
body[data-theme="light"] :is(.btn.ghost,.back,.mute-btn,#btnTheme){color:#36574c!important;background:linear-gradient(145deg,#f0f0df,#dce8df)!important}
body[data-theme="light"] :is(input,textarea,select){color:#293b37!important;background:#e9eee4!important;border-color:#aabeb0!important}
body[data-theme="light"] .tile{color:#293b37!important;background:linear-gradient(145deg,#e9eee2,#d4e3d8)!important;border-color:rgba(76,111,94,.3)!important}
.spelling-correction{display:block;font-size:10px;line-height:1.15;font-weight:800;color:#ffb1bd;white-space:nowrap;margin-top:3px}
.spelling-slot.wrong{height:auto;min-height:52px;display:flex;flex-direction:column;justify-content:center;gap:2px}
body[data-theme="light"] .spelling-correction{color:#a63f50}
body[data-theme="light"] .spelling-slot{background:rgba(228,235,222,.92)!important;color:#293b37!important;border-color:rgba(76,111,94,.38)!important}
body[data-theme="light"] .spelling-slot.filled{background:rgba(194,220,204,.92)!important}
body[data-theme="light"] .spelling-slot.correct{background:rgba(181,222,199,.95)!important;border-color:#43866a!important}
body[data-theme="light"] .spelling-slot.wrong{background:rgba(244,211,205,.96)!important;border-color:#c65f68!important}


/* Light theme typography: remove dark text shadows for crisp contrast. */
body[data-theme="light"] :is(*, *::before, *::after){
  text-shadow:none !important;
}


/* Light theme readability and balanced color refinement */
body[data-theme="light"]{
  --bg:#e9edf5!important;
  --text:#29364b!important;
  --muted:#53647b!important;
  --dim:#718097!important;
  --accent:#687fb7!important;
  --accent-soft:#91a4d1!important;
  --success:#287d68!important;
  --danger:#b94e62!important;
  --border:rgba(65,83,120,.22)!important;
  --border-strong:rgba(65,83,120,.34)!important;
  color:#29364b!important;
  background:
    radial-gradient(ellipse at 9% 5%,rgba(231,211,246,.78),transparent 39%),
    radial-gradient(ellipse at 92% 15%,rgba(196,222,239,.78),transparent 43%),
    linear-gradient(145deg,#edf0f7 0%,#e5e9f3 54%,#e4eee9 100%)!important;
}
body[data-theme="light"] #bg{
  background:
    radial-gradient(circle at 12% 12%,rgba(218,195,239,.48),transparent 48%),
    radial-gradient(circle at 86% 78%,rgba(166,207,211,.4),transparent 54%),
    linear-gradient(145deg,#edf0f7,#e3e8f2 58%,#e3eee9)!important;
}
/* Keep every ordinary text element dark enough on light surfaces. */
body[data-theme="light"] :is(h1,h2,h3,h4,p,span,label,small,strong,b,em,
  .hint,.game-name,.game-title,.subtitle,.page-title,.learn-label,
  .learn-word,.learn-meaning,.learn-progress,.mem-stats,.progress-text,
  .blank-feedback,.tile-label,.rule,.section-title,.creator-kicker,
  .creator-credit,.creator-thanks,.status,.status-text){
  color:#29364b!important;
}
body[data-theme="light"] :is(.game-card,.learn-card,.modal-card,.win-card,
  .creators-card,.cell,.match-item,.blank-option,.blank-slot,.tray,
  .review-card,.panel,.rule,.progress,.learn-progress,.mem-stats,
  .back,.mute-btn,#btnTheme){
  color:#29364b!important;
  background:linear-gradient(145deg,rgba(248,247,252,.97),rgba(224,234,243,.96))!important;
  border-color:rgba(76,99,139,.27)!important;
  box-shadow:0 12px 28px rgba(57,76,111,.13),inset 0 1px 0 rgba(255,255,255,.78)!important;
}
body[data-theme="light"] .game-card:nth-child(3n+1){
  background:linear-gradient(145deg,#f5effa,#e8e2f3)!important;
}
body[data-theme="light"] .game-card:nth-child(3n+2){
  background:linear-gradient(145deg,#eef5f8,#dfeef0)!important;
}
body[data-theme="light"] .game-card:nth-child(3n){
  background:linear-gradient(145deg,#f5f3e9,#e8ecdf)!important;
}
body[data-theme="light"] :is(.btn:not(.ghost),.btn.check,.btn.primary){
  color:#fff!important;
  background:linear-gradient(135deg,#637caf,#7895bd)!important;
  border-color:rgba(62,84,130,.35)!important;
  text-shadow:none!important;
}
body[data-theme="light"] :is(.btn.ghost,.back,.mute-btn,#btnTheme){
  color:#344763!important;
  background:linear-gradient(145deg,#f7f6fb,#e2e9f2)!important;
}
body[data-theme="light"] :is(input,textarea,select){
  color:#29364b!important;
  background:#f8f9fc!important;
  border:1px solid #aab8cc!important;
}
body[data-theme="light"] :is(input,textarea,select)::placeholder{
  color:#687990!important;opacity:1!important;
}
body[data-theme="light"] .tile{
  color:#29364b!important;
  background:linear-gradient(145deg,#f7f8fb,#e1e9f2)!important;
  border-color:rgba(76,99,139,.32)!important;
}
body[data-theme="light"] .blank-option,
body[data-theme="light"] .blank-slot{
  color:#29364b!important;
}
body[data-theme="light"] .blank-option.selected{
  background:#dce8f7!important;border-color:#718dbd!important;
}
body[data-theme="light"] :is(.cell.correct,.blank-slot.correct,.spelling-slot.correct){
  color:#205e4e!important;background:#d9eee5!important;border-color:#65a58d!important;
}
body[data-theme="light"] :is(.cell.wrong,.blank-slot.wrong,.spelling-slot.wrong){
  color:#873b4b!important;background:#f5e1e5!important;border-color:#cb8290!important;
}
body[data-theme="light"] .modal{background:rgba(43,54,78,.3)!important}
body[data-theme="light"] .modal-card h2,
body[data-theme="light"] .modal-card p,
body[data-theme="light"] .creators-card h2{color:#29364b!important}
body[data-theme="light"] .title,
body[data-theme="light"] .page-title{
  background:none!important;-webkit-background-clip:border-box!important;background-clip:border-box!important;
  -webkit-text-fill-color:#29364b!important;color:#29364b!important;filter:none!important;text-shadow:none!important;
}
body[data-theme="light"] :is(.game-name,.learn-word,.learn-meaning,.tile-label){text-shadow:none!important}
body[data-theme="light"] .spelling-correction{color:#a34356!important}



/* Final light-theme contrast + colorful soft surfaces */
body[data-theme="light"]{
  --bg:#e9e8f5!important;
  --text:#302b49!important;
  --muted:#5d5877!important;
  --dim:#77718f!important;
  --accent:#7658bd!important;
  --accent-soft:#a18ad9!important;
  --success:#287e69!important;
  --danger:#b84f68!important;
  --border:rgba(91,75,139,.22)!important;
  --border-strong:rgba(91,75,139,.36)!important;
  color:#302b49!important;
  background:
    radial-gradient(ellipse at 8% 8%,rgba(250,211,232,.78),transparent 38%),
    radial-gradient(ellipse at 92% 12%,rgba(194,218,250,.82),transparent 42%),
    radial-gradient(ellipse at 55% 100%,rgba(207,235,220,.75),transparent 48%),
    linear-gradient(145deg,#eeeaf7 0%,#e5e9f6 52%,#e3eee9 100%)!important;
}
body[data-theme="light"] #bg{
  background:
    radial-gradient(circle at 12% 12%,rgba(247,198,225,.48),transparent 48%),
    radial-gradient(circle at 86% 78%,rgba(174,204,244,.46),transparent 54%),
    linear-gradient(145deg,#eeeaf7,#e5e9f6 58%,#e3eee9)!important;
}
/* Default readable foreground for text, including elements with old light styles. */
body[data-theme="light"] :is(h1,h2,h3,h4,p,span,label,small,strong,b,em,
  li,summary,.game-name,.game-title,.subtitle,.page-title,.learn-label,
  .learn-word,.learn-meaning,.learn-progress,.mem-stats,.progress-text,
  .blank-feedback,.tile-label,.rule,.section-title,.creator-kicker,
  .creator-credit,.creator-thanks,.status,.status-text,.lesson-status-link){
  color:#302b49!important;
  -webkit-text-fill-color:currentColor!important;
}
/* Pastel cards are tinted, not stark white; all card text stays dark. */
body[data-theme="light"] :is(.game-card,.learn-card,.modal-card,.win-card,
  .creators-card,.cell,.match-item,.blank-option,.blank-slot,.tray,
  .review-card,.panel,.rule,.progress,.learn-progress,.mem-stats){
  color:#302b49!important;
  background:linear-gradient(145deg,rgba(245,239,250,.97),rgba(218,229,246,.96))!important;
  border-color:rgba(91,75,139,.27)!important;
  box-shadow:0 12px 28px rgba(75,66,115,.13),inset 0 1px 0 rgba(255,255,255,.72)!important;
}
body[data-theme="light"] .game-card:nth-child(3n+1){
  background:linear-gradient(145deg,#f7eaf2,#eee0f1)!important;
}
body[data-theme="light"] .game-card:nth-child(3n+2){
  background:linear-gradient(145deg,#eaf2fb,#dceafa)!important;
}
body[data-theme="light"] .game-card:nth-child(3n){
  background:linear-gradient(145deg,#f4f0df,#e4eddf)!important;
}
/* Buttons with white labels retain a sufficiently saturated background. */
body[data-theme="light"] :is(.btn:not(.ghost),.btn.check,.btn.primary){
  color:#fff!important;
  -webkit-text-fill-color:#fff!important;
  background:linear-gradient(135deg,#7055b4,#8b78ca)!important;
  border-color:rgba(76,58,133,.35)!important;
  text-shadow:none!important;
}
body[data-theme="light"] :is(.btn.ghost,.back,.mute-btn,#btnTheme){
  color:#40365f!important;
  -webkit-text-fill-color:#40365f!important;
  background:linear-gradient(145deg,#eee9f7,#dce5f4)!important;
  border-color:rgba(91,75,139,.28)!important;
}
body[data-theme="light"] :is(input,textarea,select){
  color:#302b49!important;
  -webkit-text-fill-color:#302b49!important;
  background:#f0eff8!important;
  border:1px solid #b5accf!important;
}
body[data-theme="light"] :is(input,textarea,select)::placeholder{
  color:#716987!important;opacity:1!important;-webkit-text-fill-color:#716987!important;
}
body[data-theme="light"] .tile{
  color:#302b49!important;
  -webkit-text-fill-color:#302b49!important;
  background:linear-gradient(145deg,#eeeafa,#dce7f5)!important;
  border-color:rgba(91,75,139,.32)!important;
}
body[data-theme="light"] :is(.blank-option,.blank-slot){
  color:#302b49!important;-webkit-text-fill-color:#302b49!important;
}
body[data-theme="light"] .blank-option.selected{
  background:#dcd4f2!important;border-color:#8b78ca!important;
}
body[data-theme="light"] :is(.cell.correct,.blank-slot.correct,.spelling-slot.correct){
  color:#205e4e!important;-webkit-text-fill-color:#205e4e!important;
  background:#d9eee5!important;border-color:#65a58d!important;
}
body[data-theme="light"] :is(.cell.wrong,.blank-slot.wrong,.spelling-slot.wrong){
  color:#873b4b!important;-webkit-text-fill-color:#873b4b!important;
  background:#f5e1e8!important;border-color:#cb8298!important;
}
body[data-theme="light"] .modal{background:rgba(43,42,70,.34)!important}
body[data-theme="light"] .modal-card h2,
body[data-theme="light"] .modal-card p,
body[data-theme="light"] .creators-card h2{color:#302b49!important;-webkit-text-fill-color:#302b49!important}
body[data-theme="light"] :is(.title,.page-title){
  background:none!important;-webkit-background-clip:border-box!important;background-clip:border-box!important;
  -webkit-text-fill-color:#302b49!important;color:#302b49!important;filter:none!important;text-shadow:none!important;
}
body[data-theme="light"] :is(.spelling-correction){color:#a34356!important;-webkit-text-fill-color:#a34356!important}


/* Memory cards: clean white faces with black, readable text in light theme */
body[data-theme="light"] .mem-card .mem-face,
body[data-theme="light"] .mem-card .mem-back,
body[data-theme="light"] .mem-card .mem-front,
body[data-theme="light"] .mem-card.matched .mem-front{
  background:#f6f0e4!important;
  color:#171513!important;
  -webkit-text-fill-color:#111111!important;
  border:1px solid #e2d7c5!important;
  box-shadow:0 4px 12px rgba(74,58,35,.09)!important;
}
body[data-theme="light"] .mem-card .mem-symbol{
  color:#171513!important;
  -webkit-text-fill-color:#171513!important;
  text-shadow:none!important;
}
body[data-theme="light"] .mem-card.matched .mem-front{
  color:#171513!important;
  -webkit-text-fill-color:#171513!important;
}


/* Whole-game light theme: muted warm cream, sage and dusty rose. */
body[data-theme="light"]{
  --bg:#eee9df!important;
  --text:#34332f!important;
  --muted:#69665e!important;
  --dim:#858076!important;
  --accent:#7c8d7a!important;
  --accent-soft:#a6b19a!important;
  --success:#638b78!important;
  --danger:#b97878!important;
  --border:rgba(91,83,69,.16)!important;
  --border-strong:rgba(91,83,69,.25)!important;
  color:#34332f!important;
  background:linear-gradient(145deg,#eee9df 0%,#e9e4d9 52%,#e5e7df 100%)!important;
}
body[data-theme="light"] #bg{
  background:radial-gradient(ellipse at 12% 8%,rgba(222,205,181,.38),transparent 44%),
             radial-gradient(ellipse at 90% 78%,rgba(190,205,187,.32),transparent 48%),
             linear-gradient(145deg,#eee9df,#e7e4da 58%,#e3e7df)!important;
}
body[data-theme="light"] :is(.game-card,.learn-card,.modal-card,.creators-card,.review-card,.blank-option,.blank-slot,.cell,.mem-card .mem-face){
  color:#34332f!important;
  background:#f4f0e7!important;
  border-color:#d9d2c4!important;
  box-shadow:0 5px 16px rgba(75,67,52,.07)!important;
}
body[data-theme="light"] :is(.game-name,.subtitle,.page-title,.learn-label,.learn-progress,.game-title,.creators-card h2){
  color:#4d5148!important;
  -webkit-text-fill-color:#4d5148!important;
  text-shadow:none!important;
}
body[data-theme="light"] :is(.btn,.blank-option,.tile,.game-card){
  text-shadow:none!important;
}
body[data-theme="light"] .btn{
  color:#fffdf8!important;
  background:linear-gradient(145deg,#829581,#718574)!important;
  box-shadow:0 4px 11px rgba(80,103,82,.14)!important;
}
body[data-theme="light"] .btn.ghost,
body[data-theme="light"] :is(.mute-btn,#btnTheme,.back){
  color:#4a5148!important;
  background:#e4e0d5!important;
  border:1px solid #d2cbbb!important;
  box-shadow:0 3px 10px rgba(75,67,52,.06)!important;
}
body[data-theme="light"] :is(input,textarea,select){
  color:#34332f!important;
  background:#f7f3eb!important;
  border-color:#d5cebf!important;
}
body[data-theme="light"] :is(input,textarea,select)::placeholder{color:#898477!important;}
body[data-theme="light"] .cell{background:#e9e5da!important;}
body[data-theme="light"] :is(.blank-option,.blank-slot){background:#f4f0e7!important;color:#34332f!important;}
body[data-theme="light"] .mem-card .mem-face,
body[data-theme="light"] .mem-card .mem-back,
body[data-theme="light"] .mem-card .mem-front,
body[data-theme="light"] .mem-card.matched .mem-front{
  background:#f4f0e7!important;color:#292823!important;-webkit-text-fill-color:#292823!important;
  border:1px solid #d9d2c4!important;box-shadow:0 4px 12px rgba(74,58,35,.07)!important;
}
body[data-theme="light"] .mem-card .mem-symbol{color:#292823!important;-webkit-text-fill-color:#292823!important;text-shadow:none!important;}
body[data-theme="light"] .modal{background:rgba(54,52,45,.24)!important;}
body[data-theme="light"] :is(.progress,.progress-bar){background:#dcd7ca!important;}
body[data-theme="light"] :is(.progress-fill,.progress-inner){background:#829581!important;}
body[data-theme="light"] :focus-visible{outline-color:#879783!important;}



/* Final refined light palette: soft ivory background, subtle color accents, true dark text. */
body[data-theme="light"]{
  --bg:#eeece5!important;
  --text:#171715!important;
  --muted:#45443f!important;
  --dim:#66645d!important;
  --accent:#8b9caf!important;
  --accent-soft:#a8b8c5!important;
  --success:#9ab8a4!important;
  --danger:#c58f91!important;
  --border:rgba(76,78,72,.18)!important;
  --border-strong:rgba(76,78,72,.28)!important;
  color:#171715!important;
  background:linear-gradient(140deg,#eeece5 0%,#e9e9e2 48%,#e6eae5 100%)!important;
}
body[data-theme="light"] #bg{
  background:
    radial-gradient(ellipse at 12% 12%,rgba(225,211,190,.42),transparent 43%),
    radial-gradient(ellipse at 88% 18%,rgba(196,211,224,.38),transparent 45%),
    radial-gradient(ellipse at 78% 88%,rgba(198,216,201,.34),transparent 46%),
    linear-gradient(140deg,#eeece5,#e9e9e2 54%,#e6eae5)!important;
}
/* Keep every ordinary label and heading genuinely dark, including gradient headings. */
body[data-theme="light"] :is(h1,h2,h3,h4,p,span,label,small,strong,b,em,li,
  .title,.page-title,.game-title,.game-name,.subtitle,.learn-label,.learn-word,
  .learn-meaning,.learn-progress,.mem-stats,.progress-text,.blank-feedback,
  .tile-label,.rule,.section-title,.creator-kicker,.creator-credit,
  .creator-thanks,.status,.status-text,.lesson-status-link){
  color:#171715!important;
  -webkit-text-fill-color:#171715!important;
  text-shadow:none!important;
}
body[data-theme="light"] :is(.title,.page-title){
  background:none!important;-webkit-background-clip:border-box!important;background-clip:border-box!important;
  filter:none!important;
}
/* Cards are warm ivory, with a few quiet pastel variations so the screen isn't flat white. */
body[data-theme="light"] :is(.game-card,.learn-card,.modal-card,.win-card,
  .creators-card,.cell,.match-item,.blank-option,.blank-slot,.tray,
  .review-card,.panel,.rule,.progress,.learn-progress,.mem-stats,
  .mem-card .mem-face,.mem-card .mem-back,.mem-card .mem-front){
  color:#171715!important;
  background:#f4f1e9!important;
  border-color:#d7d2c7!important;
  box-shadow:0 5px 16px rgba(55,53,45,.07)!important;
}
body[data-theme="light"] .game-card:nth-child(3n+1){background:#f2e9e8!important;}
body[data-theme="light"] .game-card:nth-child(3n+2){background:#e9eff2!important;}
body[data-theme="light"] .game-card:nth-child(3n){background:#eaf0e7!important;}
body[data-theme="light"] :is(.cell,.tile,.blank-option,.blank-slot,.tray,.match-item){
  color:#171715!important;-webkit-text-fill-color:#171715!important;
  background:#eeeae1!important;border-color:#d5d0c5!important;
}
body[data-theme="light"] .tile:nth-child(3n+1){background:#eee8f0!important;}
body[data-theme="light"] .tile:nth-child(3n+2){background:#e7eef1!important;}
body[data-theme="light"] .tile:nth-child(3n){background:#e9efe6!important;}
/* Buttons use muted color, not neon; labels stay dark for consistency. */
body[data-theme="light"] :is(.btn:not(.ghost),.btn.check,.btn.primary){
  color:#171715!important;-webkit-text-fill-color:#171715!important;
  background:linear-gradient(135deg,#c5d1d9,#b9c9c1)!important;
  border:1px solid #aebdb8!important;
  box-shadow:0 4px 11px rgba(68,82,78,.12)!important;
  text-shadow:none!important;
}
body[data-theme="light"] .btn.ghost,
body[data-theme="light"] :is(.back,.mute-btn,#btnTheme){
  color:#171715!important;-webkit-text-fill-color:#171715!important;
  background:#e5e2d9!important;border:1px solid #d0cbbf!important;
  box-shadow:0 3px 9px rgba(55,53,45,.05)!important;
}
body[data-theme="light"] :is(input,textarea,select){
  color:#171715!important;-webkit-text-fill-color:#171715!important;
  background:#f5f2eb!important;border:1px solid #cfc9bc!important;
}
body[data-theme="light"] :is(input,textarea,select)::placeholder{color:#66635b!important;-webkit-text-fill-color:#66635b!important;opacity:1!important;}
body[data-theme="light"] .mem-card .mem-face,
body[data-theme="light"] .mem-card .mem-back,
body[data-theme="light"] .mem-card .mem-front,
body[data-theme="light"] .mem-card.matched .mem-front{
  background:#f3efe5!important;color:#171715!important;-webkit-text-fill-color:#171715!important;
  border:1px solid #d6cfc0!important;box-shadow:0 4px 12px rgba(55,48,35,.07)!important;
}
body[data-theme="light"] .mem-card .mem-symbol{color:#171715!important;-webkit-text-fill-color:#171715!important;text-shadow:none!important;}
body[data-theme="light"] :is(.cell.correct,.blank-slot.correct,.spelling-slot.correct){
  color:#171715!important;-webkit-text-fill-color:#171715!important;background:#dce9df!important;border-color:#9bb7a1!important;
}
body[data-theme="light"] :is(.cell.wrong,.blank-slot.wrong,.spelling-slot.wrong){
  color:#171715!important;-webkit-text-fill-color:#171715!important;background:#f0e0df!important;border-color:#c9a09d!important;
}
body[data-theme="light"] .blank-option.selected{background:#e3e6ef!important;border-color:#aab6ca!important;}
body[data-theme="light"] .modal{background:rgba(40,39,34,.24)!important;}
body[data-theme="light"] :is(.progress,.progress-bar){background:#dedbd1!important;}
body[data-theme="light"] :is(.progress-fill,.progress-inner){background:#aebfb1!important;}
body[data-theme="light"] :focus-visible{outline-color:#879b9a!important;}


/* LIGHT THEME — soft colorful glass palette */
body[data-theme="light"]{
  --bg:#f7f2ff;--accent:#8b5cf6;--accent-soft:#c084fc;
  --success:#0f9f8b;--danger:#e45b83;--text:#30204f;
  --muted:rgba(57,42,88,.76);--dim:rgba(57,42,88,.55);
  --border:rgba(126,91,190,.22);--border-strong:rgba(126,91,190,.36);
  background:
    radial-gradient(ellipse at 8% 8%,rgba(255,190,224,.78),transparent 35%),
    radial-gradient(ellipse at 92% 10%,rgba(174,213,255,.82),transparent 36%),
    radial-gradient(ellipse at 82% 88%,rgba(190,238,218,.7),transparent 34%),
    radial-gradient(ellipse at 12% 90%,rgba(255,220,170,.62),transparent 34%),
    linear-gradient(140deg,#fffaff 0%,#f2eaff 48%,#eaf4ff 100%) !important;
  color:var(--text)!important;
}
body[data-theme="light"] #bg{
  background:
    radial-gradient(circle at 12% 16%,rgba(255,158,210,.48),transparent 43%),
    radial-gradient(circle at 86% 16%,rgba(126,184,255,.42),transparent 46%),
    radial-gradient(circle at 78% 88%,rgba(105,220,185,.32),transparent 45%),
    radial-gradient(circle at 12% 88%,rgba(255,198,116,.32),transparent 42%),
    linear-gradient(145deg,#fffaff,#f1eaff 52%,#eaf4ff) !important;
}
body[data-theme="light"] .title{
  background:linear-gradient(100deg,#8b5cf6 0%,#ec69ad 38%,#e99a43 68%,#28a99b 100%) !important;
  -webkit-background-clip:text!important;background-clip:text!important;
  color:transparent!important;filter:drop-shadow(0 5px 15px rgba(145,91,205,.18))!important;
}
body[data-theme="light"] :is(.page-title,.game-title,.creators-card h2){
  color:#6941a5!important;
  text-shadow:0 2px 12px rgba(164,112,210,.12);
}
body[data-theme="light"] :is(.game-card,.learn-card,.modal-card,.creators-card,.cell,.rule,.review-card){
  color:#382653!important;
  background:linear-gradient(145deg,rgba(255,255,255,.88),rgba(247,237,255,.76))!important;
  border:1px solid rgba(151,119,197,.28)!important;
  box-shadow:0 12px 30px rgba(103,77,145,.12),inset 0 1px 0 rgba(255,255,255,.96)!important;
}
body[data-theme="light"] .game-card:nth-child(4n+1){background:linear-gradient(145deg,rgba(255,255,255,.94),rgba(255,224,240,.78))!important;border-color:rgba(225,139,184,.36)!important}
body[data-theme="light"] .game-card:nth-child(4n+2){background:linear-gradient(145deg,rgba(255,255,255,.94),rgba(224,235,255,.82))!important;border-color:rgba(126,164,221,.34)!important}
body[data-theme="light"] .game-card:nth-child(4n+3){background:linear-gradient(145deg,rgba(255,255,255,.94),rgba(222,246,236,.82))!important;border-color:rgba(112,183,154,.34)!important}
body[data-theme="light"] .game-card:nth-child(4n){background:linear-gradient(145deg,rgba(255,255,255,.94),rgba(255,239,211,.82))!important;border-color:rgba(218,171,105,.34)!important}
body[data-theme="light"] .game-card:hover:not(:disabled){
  box-shadow:0 17px 34px rgba(105,78,149,.17),0 0 22px rgba(174,130,226,.14)!important;
}
body[data-theme="light"] :is(.game-name,.subtitle,.learn-label,.learn-progress,.mem-stats,.progress-text){
  color:#62477f!important;
}
body[data-theme="light"] .btn{
  color:#fff!important;
  background:linear-gradient(120deg,#9870f2 0%,#d77bb9 52%,#65b9b0 100%)!important;
  border:1px solid rgba(255,255,255,.8)!important;
  box-shadow:0 8px 20px rgba(143,102,190,.2),inset 0 1px rgba(255,255,255,.48)!important;
}
body[data-theme="light"] .btn.ghost,
body[data-theme="light"] .back,
body[data-theme="light"] .mute-btn,
body[data-theme="light"] #btnTheme{
  color:#60427f!important;
  background:linear-gradient(140deg,rgba(255,255,255,.9),rgba(239,230,255,.78))!important;
  border:1px solid rgba(142,111,190,.28)!important;
}
body[data-theme="light"] :is(.progress,.learn-progress,.mem-stats,.back,.mute-btn){
  background:linear-gradient(120deg,rgba(255,255,255,.82),rgba(239,232,255,.76))!important;
  border-color:rgba(145,113,190,.25)!important;color:#60477e!important;
}
body[data-theme="light"] :is(.progress-fill,.progress-inner){
  background:linear-gradient(90deg,#9a75f2,#e58ab9,#62bcae)!important;
}
body[data-theme="light"] :is(.cell,.blank-option,.blank-slot,.spelling-slot,.spelling-letter){
  color:#3e2b59!important;background:linear-gradient(145deg,#fff, #f1eaff)!important;
  border-color:rgba(143,112,190,.3)!important;
  box-shadow:0 5px 14px rgba(102,79,142,.09),inset 0 1px #fff!important;
}
body[data-theme="light"] :is(.blank-option:hover,.spelling-letter:hover,.cell:hover){
  border-color:#b18be9!important;background:linear-gradient(145deg,#fff,#f8e8f4)!important;
}
body[data-theme="light"] :is(input,textarea,select){
  color:#382653!important;-webkit-text-fill-color:#382653!important;
  background:rgba(255,255,255,.86)!important;border:1px solid rgba(139,105,183,.32)!important;
}
body[data-theme="light"] :is(input,textarea,select)::placeholder{color:#8b7b9d!important;-webkit-text-fill-color:#8b7b9d!important}
body[data-theme="light"] :is(.mem-card .mem-face,.mem-card .mem-back,.mem-card .mem-front,.mem-card.matched .mem-front){
  color:#3c2b56!important;-webkit-text-fill-color:#3c2b56!important;
  background:linear-gradient(145deg,#fff,#f2eaff)!important;border:1px solid rgba(147,112,194,.3)!important;
  box-shadow:0 6px 16px rgba(103,77,145,.12)!important;
}
body[data-theme="light"] :is(.cell.correct,.blank-slot.correct,.spelling-slot.correct){
  color:#176b5b!important;-webkit-text-fill-color:#176b5b!important;background:#d9f5e9!important;border-color:#8bd0b5!important;
}
body[data-theme="light"] :is(.cell.wrong,.blank-slot.wrong,.spelling-slot.wrong){
  color:#963c61!important;-webkit-text-fill-color:#963c61!important;background:#ffe1eb!important;border-color:#efa0bb!important;
}
body[data-theme="light"] .blank-option.selected{background:#e8ddff!important;border-color:#ae91e9!important}
body[data-theme="light"] .modal{background:rgba(68,48,93,.22)!important}
body[data-theme="light"] :focus-visible{outline-color:#9870e8!important}



/* Soft sage-green buttons across the light theme */
body[data-theme="light"] :is(button,.btn,.back,.mute-btn,#btnTheme) {
  --light-button-green: #ccebd8;
}
body[data-theme="light"] :is(.btn:not(.ghost),.btn.check,.btn.primary) {
  background: linear-gradient(135deg, #d9f2df 0%, #c4e8d1 55%, #b8dfc8 100%) !important;
  border: 1px solid rgba(75, 145, 103, .28) !important;
  color: #234b35 !important;
  box-shadow: 0 5px 14px rgba(80, 145, 105, .13), inset 0 1px 0 rgba(255,255,255,.72) !important;
}
body[data-theme="light"] :is(.btn.ghost,.back,.mute-btn,#btnTheme) {
  background: linear-gradient(135deg, #e5f5e9 0%, #d2ecda 100%) !important;
  border: 1px solid rgba(75, 145, 103, .24) !important;
  color: #28543a !important;
  box-shadow: 0 4px 12px rgba(80, 145, 105, .10), inset 0 1px 0 rgba(255,255,255,.78) !important;
}
body[data-theme="light"] :is(.btn,.back,.mute-btn,#btnTheme):hover:not(:disabled) {
  background: linear-gradient(135deg, #d3efdc 0%, #bde3ca 100%) !important;
  border-color: rgba(65, 130, 91, .38) !important;
}
body[data-theme="light"] :is(.btn,.back,.mute-btn,#btnTheme):disabled {
  opacity: .58;
}



/* Home title: give the full word comfortable room so no letters are clipped. */
#screen-home .title{
  width:max-content;
  max-width:calc(100vw - 24px);
  padding:5px 12px 8px;
  flex:0 0 auto;
  overflow:visible;
  line-height:1.12;
  letter-spacing:-1.1px;
  box-sizing:content-box;
}
@media(max-width:520px){
  #screen-home .title{
    max-width:calc(100vw - 34px);
    padding-left:10px;
    padding-right:10px;
    letter-spacing:-.9px;
    font-size:calc(clamp(40px,12vw,62px) * var(--game-font-scale,1));
  }
}

/* Memory cards: clean, plain surfaces with only a question mark on the back.
   Keep the same restrained treatment in dark and black themes. */
body:not([data-theme="light"]) .mem-back{
  background:#30273d!important;
  border:0!important;
  box-shadow:none!important;
}
body:not([data-theme="light"]) .mem-back::after{
  content:none!important;
  display:none!important;
}
body:not([data-theme="light"]) .mem-symbol{
  color:#eeeeF2!important;
  -webkit-text-fill-color:#eeeeF2!important;
  font-size:calc((clamp(34px,10vw,54px)) * var(--game-font-scale,1))!important;
  font-weight:600!important;
  text-shadow:none!important;
  transform:none!important;
  animation:none!important;
}



/* Final mobile usability pass: centered actions, comfortable touch targets,
   safe-area spacing, and layouts that stay inside narrow phone screens. */
@media (max-width: 700px) {
  html, body {
    width: 100%;
    max-width: 100%;
    overflow-x: hidden;
  }

  .screen {
    align-items: stretch;
    text-align: center;
    padding-left: calc(12px + var(--safe-left));
    padding-right: calc(12px + var(--safe-right));
  }

  .screen > :is(.page-title, .game-title, .subtitle, .lesson-status-link, .learn-progress, .mem-stats) {
    align-self: center;
    max-width: 100%;
    overflow-wrap: anywhere;
    text-align: center;
  }

  /* Keep the home title fully visible on small screens. */
  #screen-home {
    align-items: center;
    justify-content: center;
    text-align: center;
  }
  #screen-home .title {
    width: auto;
    max-width: 100%;
    padding: 4px 8px 7px;
    font-size: calc(clamp(38px, 10.5vw, 58px) * var(--game-font-scale, 1));
    letter-spacing: -1px;
    line-height: 1.12;
    overflow: visible;
  }
  #screen-home .subtitle {
    width: 100%;
    max-width: 390px;
    margin-inline: auto;
  }
  #btnStart, #btnCreators {
    display: block;
    width: min(100%, 330px);
    min-height: 50px;
    margin-inline: auto;
    text-align: center;
  }

  /* Center main action buttons while keeping the fixed Back control in its
     familiar top-left position. */
  .screen .btn:not(.back) {
    display: block;
    width: fit-content;
    min-width: min(100%, 180px);
    max-width: 100%;
    min-height: 48px;
    margin-left: auto;
    margin-right: auto;
    white-space: normal;
    overflow-wrap: anywhere;
    text-align: center;
    touch-action: manipulation;
  }

  #screen-lessons .lesson-grid {
    width: 100%;
    max-width: 520px;
    margin-inline: auto;
  }
  #screen-lessons .lesson-grid .btn {
    width: 100%;
    min-height: 52px;
    justify-content: center;
    text-align: center;
  }

  #screen-lesson .lesson-status-link {
    display: block;
    width: fit-content;
    max-width: 100%;
    margin: 0 auto;
  }
  #screen-lesson .game-menu {
    width: 100%;
    max-width: 520px;
    margin-inline: auto;
    justify-items: stretch;
  }
  #screen-lesson .game-card {
    width: 100%;
    min-width: 0;
    min-height: 96px;
    align-items: center;
    justify-content: center;
    text-align: center;
    overflow-wrap: anywhere;
    touch-action: manipulation;
  }

  #screen-learn .learn-card {
    width: 100%;
    max-width: 560px;
    margin-inline: auto;
  }
  #screen-learn .learn-navigation {
    width: 100%;
    max-width: 560px;
    margin-inline: auto;
    justify-content: center;
    gap: 10px;
  }
  #screen-learn .learn-navigation .btn {
    width: calc(50% - 5px);
    min-width: 0;
    margin: 0;
    padding-left: 8px;
    padding-right: 8px;
  }

  #screen-puzzle .board,
  #screen-puzzle .tray,
  #screen-memory .memory-grid,
  #screen-match .match-wrap,
  #screen-spelling .spelling-card,
  #screen-blank .blank-question-card {
    max-width: 100%;
    margin-left: auto;
    margin-right: auto;
  }
  #screen-puzzle .board {
    width: min(92vw, 48vh, 430px);
  }
  #screen-puzzle .tray {
    width: min(100%, 460px);
    justify-content: center;
  }
  #btnCheck,
  #btnConfirmMatch,
  #btnSpellingCheck,
  #btnCheckBlank,
  #btnNextBlank {
    width: min(100%, 340px);
    min-height: 50px;
    margin: 12px auto 0;
  }

  #screen-match .match-wrap {
    width: 100%;
  }
  #screen-match #btnConfirmMatch {
    display: block;
    margin-inline: auto;
  }
  #screen-spelling .spelling-card {
    width: 100%;
  }
  #screen-blank .blank-question-card {
    width: 100%;
  }
  #screen-blank .blank-actions {
    display: flex;
    flex-wrap: wrap;
    align-items: center;
    justify-content: center;
    gap: 10px;
    width: 100%;
  }
  #screen-blank .blank-actions .btn {
    flex: 1 1 150px;
    width: auto;
    min-width: min(100%, 150px);
    max-width: 320px;
    margin: 0 auto;
  }

  .modal {
    padding: max(12px, var(--safe-top)) max(12px, var(--safe-right))
             max(12px, var(--safe-bottom)) max(12px, var(--safe-left));
  }
  .modal-card,
  .win-card {
    width: min(100%, 430px);
    max-width: 100%;
    margin: auto;
    align-items: center;
    text-align: center;
  }
  .modal-card .btn,
  .win-card .btn {
    width: min(100%, 320px);
  }

  .back {
    max-width: 38vw;
    min-height: 42px;
    display: inline-flex;
    align-items: center;
    justify-content: center;
    text-align: center;
  }
  .progress {
    max-width: 48vw;
  }
  .mute-btn, #btnTheme {
    width: 44px;
    height: 44px;
    min-width: 44px;
    min-height: 44px;
    display: flex;
    align-items: center;
    justify-content: center;
  }

  img, video, canvas, svg {
    max-width: 100%;
  }
}

@media (max-width: 380px) {
  .screen {
    padding-left: calc(10px + var(--safe-left));
    padding-right: calc(10px + var(--safe-right));
  }
  #screen-home .title {
    font-size: calc(clamp(36px, 10.2vw, 44px) * var(--game-font-scale, 1));
    letter-spacing: -.8px;
  }
  #screen-lesson .game-menu {
    gap: 8px;
  }
  #screen-lesson .game-card {
    min-height: 88px;
    padding: 10px 5px;
  }
  #screen-lesson .game-name {
    font-size: calc(clamp(10px, 3.2vw, 12px) * var(--game-font-scale, 1));
  }
  #screen-learn .learn-navigation {
    gap: 7px;
  }
  #screen-learn .learn-navigation .btn {
    font-size: calc(12px * var(--game-font-scale, 1));
    padding-left: 5px;
    padding-right: 5px;
  }
  #btnCheck, #btnConfirmMatch, #btnSpellingCheck, #btnCheckBlank, #btnNextBlank {
    width: min(100%, 300px);
  }
}

/* Mobile landscape: use the available width without letting controls collide. */
@media (max-width: 700px) and (orientation: landscape) {
  .screen {
    align-items: center;
  }
  .screen > * {
    max-width: 100%;
  }
  #screen-home .title {
    font-size: calc(clamp(34px, 7vw, 48px) * var(--game-font-scale, 1));
  }
  #screen-lesson .game-menu {
    max-width: 560px;
  }
  #screen-puzzle .board {
    width: min(46vw, 52vh, 310px);
  }
  #screen-puzzle .tray {
    width: min(92vw, 520px);
  }
}

</style>
<meta name="theme-color" content="#260078"><style>:root{--game-font-scale:1.1}</style></head>
<body>

<div id="bg"></div>
<div id="ghost"></div>

<button class="mute-btn" id="btnMute" aria-label="Toggle sound">🔊</button>
<button id="btnTheme" type="button" aria-label="Toggle theme">☀️</button>

<!-- HOME -->
<section class="screen active" id="screen-home">
  <h1 class="title">Language</h1>
  <p class="subtitle">learn English with mini games</p>
  <button class="btn" id="btnStart">Start Game</button>
  <button class="btn ghost" id="btnCreators">Creators</button>
</section>

<!-- LESSONS -->
<section class="screen" id="screen-lessons">
  <button class="back" data-go="home">← Back</button>
  <h2 class="page-title">Choose a Lesson</h2>
  <div class="lesson-grid" id="lessonGrid"></div>
</section>

<!-- LESSON -->
<section class="screen" id="screen-lesson">
  <button class="back" data-go="lessons">← Back</button>
  <h2 class="page-title" id="lessonTitle">Lesson</h2>
  <button class="lesson-status-link" id="lessonStatus" type="button" disabled>0 words loaded</button>
  <div class="game-menu">
    <button class="game-card" id="btnPuzzleGame" disabled>
      <div class="game-icon">🧩</div>
      <div class="game-name">Puzzle</div>
    </button>
    <button class="game-card" id="btnMemoryGame" disabled>
      <div class="game-icon">🎴</div>
      <div class="game-name">Memory</div>
    </button>
    <button class="game-card" id="btnMatchGame" disabled>
      <div class="game-icon">🔗</div>
      <div class="game-name">Match</div>
    </button>
    <button class="game-card" id="btnBlankGame" hidden>
      <div class="game-icon">✍️</div>
      <div class="game-name">Fill in the Blank</div>
    </button>
    <button class="game-card" id="btnSpellingGame" disabled>
      <div class="game-icon">🔤</div>
      <div class="game-name">Spelling</div>
    </button>
    <button class="game-card" id="btnPronunciationGame" disabled>
      <div class="game-icon">🎧</div>
      <div class="game-name">Pronunciation</div>
    </button>
  </div>
</section>

<!-- LEARN WORDS -->
<section class="screen" id="screen-learn">
  <button class="back" id="btnLearnBack" type="button">← Back</button>
  <h2 class="page-title">Learn Words</h2>
  <div class="learn-progress" id="learnProgress">1 / 1</div>
  <div class="learn-card" aria-live="polite" aria-atomic="true">
    <button class="learn-speak" id="btnLearnSpeak" type="button" aria-label="Pronounce English word">🔊</button>
    <div class="learn-label">ENGLISH</div>
    <div class="learn-word" id="learnWord" dir="ltr">Word</div>
    <div class="learn-divider" aria-hidden="true"></div>
    <div class="learn-label">TRANSLATION</div>
    <div class="learn-meaning" id="learnMeaning" dir="auto">Translation</div>
  </div>
  <div class="learn-navigation">
    <button class="btn ghost" id="btnLearnPrevious" type="button">← Previous</button>
    <button class="btn" id="btnLearnNext" type="button">Next →</button>
  </div>
</section>

<!-- PUZZLE -->
<section class="screen" id="screen-puzzle">
  <button class="back" id="btnPuzzleBack">← Back</button>
  <div class="progress">
    <div class="progress-bar"><div class="progress-fill" id="progressFill"></div></div>
    <span class="progress-text" id="progressText">0 / 9</span>
  </div>
  <h2 class="game-title" id="puzzleTitle">Lesson</h2>
  <div class="board" id="board"></div>
  <div class="tray" id="tray"></div>
  <button class="btn check" id="btnCheck">✔ Check Answers</button>
</section>

<!-- MEMORY -->
<section class="screen" id="screen-memory">
  <button class="back" id="btnMemoryBack">← Back</button>
  <div class="progress">
    <div class="progress-bar"><div class="progress-fill" id="memProgressFill"></div></div>
    <span class="progress-text" id="memProgressText">0 / 6</span>
  </div>
  <h2 class="game-title" id="memoryTitle">Lesson</h2>
  <div class="mem-stats">Moves <b id="memMoves">0</b></div>
  <div class="memory-grid" id="memoryGrid"></div>
</section>

<!-- MATCH -->
<section class="screen" id="screen-match">
  <button class="back" id="btnMatchBack">← Back</button>
  <div class="progress">
    <div class="progress-bar"><div class="progress-fill" id="matchProgressFill"></div></div>
    <span class="progress-text" id="matchProgressText">0 / 4</span>
  </div>
  <h2 class="game-title" id="matchTitle">Lesson</h2>
  <p class="subtitle" style="margin-bottom:4px;">Match each English word with its translation</p>
  <div class="match-wrap" id="matchWrap">
    <svg class="match-svg" id="matchSvg" xmlns="http://www.w3.org/2000/svg"></svg>
    <div class="match-col" id="matchLeft"></div>
    <div class="match-col" id="matchRight"></div>
  </div>
  <p id="matchFeedback" class="subtitle" aria-live="polite">Connect all pairs, then confirm your answers.</p>
  <button class="btn primary" id="btnConfirmMatch" type="button">Confirm Answers</button>
</section>

<!-- SPELLING -->
<section class="screen" id="screen-spelling">
  <button class="back" id="btnSpellingBack" type="button">← Back</button>
  <div class="progress">
    <div class="progress-bar"><div class="progress-fill" id="spellingProgressFill"></div></div>
    <span class="progress-text" id="spellingProgressText">0 / 0</span>
  </div>
  <h2 class="game-title" id="spellingTitle">Spelling</h2>
  <div class="spelling-card">
    <div class="spelling-meaning" id="spellingMeaning" dir="auto">Meaning</div>
    <div class="spelling-slots" id="spellingSlots" dir="ltr"></div>
    <div class="spelling-correct-answer" id="spellingCorrectAnswer" aria-live="polite"></div>
    <div class="spelling-letters" id="spellingLetters" dir="ltr"></div>
    <p class="spelling-feedback" id="spellingFeedback" aria-live="polite" hidden></p>
    <button class="btn check show" id="btnSpellingCheck" type="button" disabled>Check Answers</button>
  </div>
</section>

<!-- PRONUNCIATION -->
<section class="screen" id="screen-pronunciation">
  <button class="back" id="btnPronunciationBack" type="button">← Back</button>
  <div class="progress">
    <div class="progress-bar"><div class="progress-fill" id="pronunciationProgressFill"></div></div>
    <span class="progress-text" id="pronunciationProgressText">0 / 0</span>
  </div>
  <h2 class="game-title" id="pronunciationTitle">Pronunciation</h2>
  <div class="pronunciation-card">
    <p class="pronunciation-prompt">Listen and type the word</p>
    <button class="pronunciation-play" id="btnPronunciationPlay" type="button" aria-label="Play word audio">🔊</button>
    <input class="pronunciation-input" id="pronunciationAnswer" type="text" inputmode="text" autocomplete="off" autocapitalize="none" spellcheck="false" aria-label="Type the word you hear" placeholder="Type the word…">
    <p class="pronunciation-feedback" id="pronunciationFeedback" aria-live="polite"></p>
    <button class="btn check show" id="btnPronunciationCheck" type="button">Check Answer</button>
  </div>
</section>

<!-- FILL IN THE BLANK -->
<section class="screen" id="screen-blank">
  <button class="back" id="btnBlankBack">← Back</button>
  <div class="progress">
    <div class="progress-bar"><div class="progress-fill" id="blankProgressFill"></div></div>
    <span class="progress-text" id="blankProgressText">0 / 0</span>
  </div>
  <h2 class="game-title" id="blankTitle">Fill in the Blank</h2>
  <p class="subtitle" id="blankInstruction">Drag an answer from the options into the blank.</p>
  <div class="blank-question-card">
    <div class="blank-question" id="blankQuestion"></div>
    <div class="blank-options" id="blankOptions"></div>
    <p class="blank-feedback" id="blankFeedback" aria-live="polite"></p>
    <div class="blank-actions">
      <button class="btn check show" id="btnCheckBlank" disabled>Check Answer</button>
      <button class="btn" id="btnNextBlank" hidden>Next</button>
    </div>
  </div>
</section>


<!-- CREATORS MODAL -->
<div class="modal" id="creatorsModal" role="dialog" aria-modal="true" aria-labelledby="creatorsTitle">
  <div class="modal-card creators-card">
    <div class="creator-orbit" aria-hidden="true"><span>✦</span></div>
    <h2 id="creatorsTitle">Creators</h2>
    <div class="creator-credit">
      <span class="creator-kicker">Created by</span>
      <strong>Ata DN</strong>
    </div>
    <div class="creator-divider"><span>With thanks to</span></div>
    <div class="creator-thanks">
      <strong>Master Salimi</strong>
      <span>(Shahid Ghaffari School)</span>
    </div>
    <button class="btn ghost" id="btnCloseModal">Close</button>
  </div>
</div>

<!-- RESULT -->
<div class="win" id="win">
  <div class="win-card">
    <div class="win-emoji" id="winEmoji">🎯</div>
    <h2 id="winTitle">Results</h2>
    <p id="winScore">—</p>
    <div class="detail" id="winDetail"></div>
    <div class="win-actions" id="winActions">
      <button class="btn" id="btnPlayAgain">Play Again</button>
      <button class="btn ghost" data-go="lesson">Back to Lesson</button>
    </div>
  </div>
</div>

<!-- DETAILED ROUND REVIEW -->
<div class="win" id="detailWin" role="dialog" aria-modal="true" aria-labelledby="detailWinTitle">
  <div class="win-card review-card">
    <div class="win-emoji">📊</div>
    <h2 id="detailWinTitle">Round Report</h2>
    <div class="review-counts">
      <div class="review-count good"><strong id="reviewCorrectCount">0</strong><span>Correct</span></div>
      <div class="review-count bad"><strong id="reviewWrongCount">0</strong><span>Wrong</span></div>
    </div>
    <div class="review-list" id="reviewList"></div>
    <div class="win-actions">
      <button class="btn" id="btnReviewPlayAgain">Play Again</button>
      <button class="btn ghost" id="btnReviewBack">Back to Lesson</button>
    </div>
  </div>
</div>

<script>
(function(){
  "use strict";

  /* Theme and typography preferences */
  (function(){
    const root=document.body;
    try{
      const saved=localStorage.getItem('language-game-theme');
      if(saved==='light') root.dataset.theme='light';
    }catch(e){}
    const themeButton=document.getElementById('btnTheme');
    function syncThemeButton(){
      if(themeButton){
        const isLight=root.dataset.theme==='light';
        themeButton.textContent=isLight?'🌙':'☀️';
        themeButton.setAttribute('aria-label',isLight?'Switch to dark theme':'Switch to light theme');
        themeButton.setAttribute('title',isLight?'Switch to dark theme':'Switch to light theme');
      }
    }
    syncThemeButton();
    if(themeButton) themeButton.addEventListener('click',()=>{
      root.dataset.theme=root.dataset.theme==='light'?'dark':'light';
      try{localStorage.setItem('language-game-theme',root.dataset.theme);}catch(e){}
      syncThemeButton();
    });
    const scale=Number(new URLSearchParams(location.search).get('fontScale'));
    if(scale>=.8&&scale<=1.5) document.documentElement.style.setProperty('--game-font-scale',String(scale));
  })();


  const LESSON_COUNT = 4;
  const LESSON_TITLES = {
    1: "Lesson 1 'My Nationality'",
    2: "Lesson 2 'My Week'",
    3: "Lesson 3 'My Abilities'",
    4: "Lesson 4 'My Health'"
  };
  const MEMORY_PAIRS = 6;
  const PUZZLE_SIZE  = 9;
  const MATCH_PAIRS  = 4;

  const lessonLabel = n => LESSON_TITLES[n] || ('Lesson ' + n);
  const $  = (s, r=document) => r.querySelector(s);
  const $$ = (s, r=document) => Array.from(r.querySelectorAll(s));

  /* ============ OFFLINE STORAGE ============ */
  function readLocalSetting(key){
    try { return window.localStorage.getItem(key); } catch(e) { return null; }
  }
  function writeLocalSetting(key, value){
    try { window.localStorage.setItem(key, value); } catch(e) {}
  }

  /* ============ SOUND ============ */
  const Sound = (function(){
    let ctx = null;
    let muted = readLocalSetting('lang-muted') === '1';
    function getCtx(){
      if(!ctx){
        try { ctx = new (window.AudioContext || window.webkitAudioContext)(); }
        catch(e){ return null; }
      }
      if(ctx.state === 'suspended'){ try{ ctx.resume(); }catch(e){} }
      return ctx;
    }
    function tone(freq, duration, type, volume, delay){
      if(muted) return;
      const c = getCtx(); if(!c) return;
      try{
        const t0 = c.currentTime + (delay || 0);
        const osc = c.createOscillator(), gain = c.createGain();
        osc.type = type || 'sine';
        osc.frequency.setValueAtTime(freq, t0);
        gain.gain.setValueAtTime(0.0001, t0);
        gain.gain.linearRampToValueAtTime(volume || 0.12, t0 + 0.01);
        gain.gain.exponentialRampToValueAtTime(0.0001, t0 + duration);
        osc.connect(gain); gain.connect(c.destination);
        osc.start(t0); osc.stop(t0 + duration + 0.02);
      }catch(e){}
    }
    function seq(notes){ notes.forEach(n => tone(n.f, n.d, n.t, n.v, n.at)); }
    return {
      click(){ tone(680, 0.06, 'sine', 0.08); },
      tap(){ tone(880, 0.04, 'sine', 0.05); },
      flip(){ tone(520, 0.09, 'triangle', 0.09); tone(720, 0.07, 'sine', 0.06, 0.03); },
      drag(){ tone(340, 0.05, 'sine', 0.06); },
      drop(){ tone(460, 0.07, 'triangle', 0.1); },
      correct(){ seq([
        {f:660, d:0.14, t:'sine', v:0.13, at:0},
        {f:880, d:0.16, t:'sine', v:0.13, at:0.1},
        {f:1175,d:0.22, t:'sine', v:0.12, at:0.2}
      ]); },
      wrong(){ seq([
        {f:320, d:0.14, t:'sawtooth', v:0.09, at:0},
        {f:200, d:0.22, t:'sawtooth', v:0.09, at:0.1}
      ]); },
      win(){ seq([
        {f:523, d:0.18, t:'sine', v:0.13, at:0},
        {f:659, d:0.18, t:'sine', v:0.13, at:0.13},
        {f:784, d:0.18, t:'sine', v:0.13, at:0.26},
        {f:1047,d:0.4,  t:'sine', v:0.14, at:0.39},
        {f:1319,d:0.5,  t:'sine', v:0.1,  at:0.55}
      ]); },
      toggle(){ muted = !muted; writeLocalSetting('lang-muted', muted ? '1' : '0'); return muted; },
      isMuted(){ return muted; }
    };
  })();

  window.__playGameSound = name => { if(typeof Sound[name] === 'function') Sound[name](); };
  const muteBtn = $('#btnMute');
  function updateMuteIcon(){ muteBtn.textContent = Sound.isMuted() ? '🔇' : '🔊'; }
  updateMuteIcon();
  muteBtn.addEventListener('click', () => {
    Sound.toggle(); updateMuteIcon();
    if(!Sound.isMuted()) Sound.correct();
  });

  function showConfetti(){
    const colors = ['#8b7cff','#4dd4c6','#ff7096','#ffd93d','#6b52ff','#ffffff'];
    const container = document.createElement('div');
    container.className = 'confetti-container';
    for(let i = 0; i < 60; i++){
      const c = document.createElement('div');
      c.className = 'confetti';
      c.style.left = (Math.random() * 100) + '%';
      c.style.background = colors[Math.floor(Math.random() * colors.length)];
      c.style.animationDelay = (Math.random() * 0.6) + 's';
      c.style.animationDuration = (1.6 + Math.random() * 1.6) + 's';
      c.style.width = (6 + Math.random() * 8) + 'px';
      c.style.height = (8 + Math.random() * 10) + 'px';
      c.style.opacity = (0.6 + Math.random() * 0.4);
      container.appendChild(c);
    }
    document.body.appendChild(container);
    setTimeout(() => container.remove(), 4200);
  }

  /* ============ STATE ============ */
  const state = {
    lesson:null, data:null, blankRules:[], blankConfig:{}, lastGame:null, learnIndex:0,
    puzzle:{ total:9, checked:false, session:0 },
    memory:{ cards:[], flipped:[], matched:0, moves:0, locked:false, total:MEMORY_PAIRS, session:0 },
    match:{ connections:[], matched:0, total:MATCH_PAIRS, session:0, dragging:null },
    blank:{ index:0, selected:null, checked:false, dragging:null, questions:[], score:0, session:0 }
  };

  function shuffle(a){
    for(let i=a.length-1;i>0;i--){ const j=Math.floor(Math.random()*(i+1)); [a[i],a[j]]=[a[j],a[i]]; }
    return a;
  }

  window.__setLastGame = name => { state.lastGame = name; };
  function show(name){
    endDrag(); endMatchDrag();
    $('#creatorsModal').classList.remove('show');
    $('#win').classList.remove('show');
    $$('.screen').forEach(s => s.classList.toggle('active', s.id === 'screen-' + name));
  }

  window.__getLessonWords = () => Array.isArray(state.data) ? state.data : [];
  window.__showGameScreen = show;

  document.addEventListener('click', e => {
    const go = e.target.closest('[data-go]');
    if(go) show(go.dataset.go);
  });

  $('#btnStart').addEventListener('click', () => show('lessons'));
  $('#btnCreators').addEventListener('click', () => $('#creatorsModal').classList.add('show'));
  $('#btnCloseModal').addEventListener('click', () => $('#creatorsModal').classList.remove('show'));
  $('#creatorsModal').addEventListener('click', e => {
    if(e.target.id === 'creatorsModal') e.currentTarget.classList.remove('show');
  });
  document.addEventListener('keydown', e => {
    if(e.key !== 'Escape') return;
    document.querySelectorAll('.modal.show,.win.show').forEach(modal => modal.classList.remove('show'));
  });

  $('#btnPuzzleBack').addEventListener('click', () => show('lesson'));
  $('#btnMemoryBack').addEventListener('click', () => show('lesson'));
  $('#btnMatchBack').addEventListener('click', () => show('lesson'));
  $('#btnBlankBack').addEventListener('click', () => show('lesson'));
  $('#btnLearnBack').addEventListener('click', () => show('lesson'));
  $('#btnLearnPrevious').addEventListener('click', () => {
    if(!state.data || state.learnIndex <= 0) return;
    state.learnIndex--;
    renderLearnWord();
    Sound.tap();
  });
  $('#btnLearnNext').addEventListener('click', () => {
    if(!state.data || state.learnIndex >= state.data.length - 1) return;
    state.learnIndex++;
    renderLearnWord();
    Sound.tap();
  });
  $('#lessonStatus').addEventListener('click', () => {
    if(!state.data || !state.data.length) return;
    state.learnIndex = 0;
    renderLearnWord();
    show('learn');
  });

  function getEnglishVoice(){
    if(!('speechSynthesis' in window)) return null;
    const voices = window.speechSynthesis.getVoices() || [];
    return voices.find(voice => /^en(?:-|$)/i.test(voice.lang || '') && voice.default)
      || voices.find(voice => /^en(?:-|$)/i.test(voice.lang || ''))
      || null;
  }
  window.__getEnglishVoice = getEnglishVoice;

  // Online fallback: Google Translate's English MP3 speech endpoint.
  // It needs an internet connection and does not require an API key.
  // The endpoint is unofficial and may be rate-limited or changed by its provider.
  function speakRemoteEnglishWord(text){
    const cleanText = String(text || '').trim();
    if(!cleanText) return false;
    try {
      if(window.__activeRemoteSpeech){
        window.__activeRemoteSpeech.pause();
        window.__activeRemoteSpeech = null;
      }
      const audio = new Audio('https://translate.google.com/translate_tts?ie=UTF-8&client=tw-ob&tl=en&q=' + encodeURIComponent(cleanText));
      audio.preload = 'auto';
      audio.volume = 1;
      window.__activeRemoteSpeech = audio;
      audio.onended = audio.onerror = () => {
        if(window.__activeRemoteSpeech === audio) window.__activeRemoteSpeech = null;
      };
      const playResult = audio.play();
      if(playResult && typeof playResult.catch === 'function'){
        playResult.catch(() => {
          if(window.__activeRemoteSpeech === audio) window.__activeRemoteSpeech = null;
          const learnButton = document.querySelector('#btnLearnSpeak');
          if(learnButton) learnButton.title = 'Online speech could not be loaded. Check your internet connection.';
        });
      }
      return true;
    } catch(error) {
      window.__activeRemoteSpeech = null;
      return false;
    }
  }

  function speakEnglishWord(text){
    const cleanText = String(text || '').trim();
    if(!cleanText) return false;
    const hasBrowserTTS = 'speechSynthesis' in window && 'SpeechSynthesisUtterance' in window;
    const voice = hasBrowserTTS ? getEnglishVoice() : null;

    // If the device has no English voice, use online MP3 speech instead.
    if(!voice) return speakRemoteEnglishWord(cleanText);

    const synth = window.speechSynthesis;
    const utterance = new SpeechSynthesisUtterance(cleanText);
    utterance.lang = voice.lang || 'en-US';
    utterance.voice = voice;
    utterance.rate = 0.9;
    utterance.volume = 1;
    synth.cancel();
    synth.resume();
    if(window.__activeRemoteSpeech){
      window.__activeRemoteSpeech.pause();
      window.__activeRemoteSpeech = null;
    }
    window.__activeSpeechUtterance = utterance;
    utterance.onend = () => { if(window.__activeSpeechUtterance === utterance) window.__activeSpeechUtterance = null; };
    utterance.onerror = () => {
      if(window.__activeSpeechUtterance === utterance) window.__activeSpeechUtterance = null;
      speakRemoteEnglishWord(cleanText);
    };
    try { synth.speak(utterance); return true; }
    catch(error) {
      window.__activeSpeechUtterance = null;
      return speakRemoteEnglishWord(cleanText);
    }
  }
  window.__speakEnglishWord = speakEnglishWord;
  function speakLearnWord(){
    const word = Array.isArray(state.data) ? state.data[state.learnIndex] : null;
    const text = word ? String(word.name || '').trim() : '';
    if(!text) return;
    if(!speakEnglishWord(text)){
      const button = $('#btnLearnSpeak');
      if(button) button.title = 'Speech could not be started. Check your internet connection and try again.';
    }
  }
  $('#btnLearnSpeak').addEventListener('click', speakLearnWord);

  function renderLearnWord(){
    const words = Array.isArray(state.data) ? state.data : [];
    const word = words[state.learnIndex];
    if(!word) return;
    $('#learnWord').textContent = String(word.name);
    $('#learnMeaning').textContent = String(word.meaning);
    $('#learnProgress').textContent = (state.learnIndex + 1) + ' / ' + words.length;
    $('#btnLearnPrevious').disabled = state.learnIndex <= 0;
    $('#btnLearnNext').disabled = state.learnIndex >= words.length - 1;
  }

  $('#btnPlayAgain').addEventListener('click', () => {
    $('#win').classList.remove('show');
    if(state.lastGame === 'memory') buildMemory();
    else if(state.lastGame === 'match') buildMatch();
    else if(state.lastGame === 'blank') startBlankGame();
    else if(state.lastGame === 'spelling') window.startSpellingGame && window.startSpellingGame();
    else if(state.lastGame === 'pronunciation') window.startPronunciationGame && window.startPronunciationGame();
    else buildPuzzle();
  });

  function resetWinActions(){
    const actions = $('#winActions');
    const temporary = $('#btnResultOk');
    if(temporary) temporary.remove();
    Array.from(actions.children).forEach(button => { button.style.display = ''; });
  }

  function startFreshRound(){
    resetWinActions();
    $('#win').classList.remove('show');
    $('#detailWin').classList.remove('show');
    if(state.lastGame === 'memory') buildMemory();
    else if(state.lastGame === 'match') buildMatch();
    else if(state.lastGame === 'blank') startBlankGame();
    else if(state.lastGame === 'spelling') window.startSpellingGame && window.startSpellingGame();
    else if(state.lastGame === 'pronunciation') window.startPronunciationGame && window.startPronunciationGame();
    else buildPuzzle();
  }

  function renderReviewRows(rows, wrongOnly){
    const list = $('#reviewList');
    list.innerHTML = '';
    const visible = wrongOnly ? rows.filter(row => !row.correct) : rows;
    if(!visible.length){
      const empty = document.createElement('p');
      empty.className = 'subtitle';
      empty.textContent = 'No mistakes in this round. Excellent work!';
      list.appendChild(empty);
      return;
    }
    visible.forEach(row => {
      const item = document.createElement('div');
      item.className = 'review-row ' + (row.correct ? 'is-correct' : 'is-wrong');
      const mark = document.createElement('span');
      mark.className = 'review-mark';
      mark.textContent = row.correct ? '✓' : '✕';
      const body = document.createElement('div');
      const title = document.createElement('strong');
      title.textContent = row.label || 'Answer';
      body.appendChild(title);
      const detail = document.createElement('small');
      detail.textContent = row.correct ? 'Correct' : ('Your answer: ' + (row.chosen || '—') + ' · Correct answer: ' + (row.expected || '—'));
      body.appendChild(detail);
      item.append(mark, body);
      list.appendChild(item);
    });
  }

  function showTwoStageReview(rows, title){
    const correct = rows.filter(row => row.correct).length;
    const wrong = rows.length - correct;
    $('#winEmoji').textContent = '📝';
    $('#winTitle').textContent = 'Review Your Mistakes';
    $('#winScore').textContent = correct + ' correct · ' + wrong + ' wrong';
    $('#winDetail').textContent = '';
    renderReviewRows(rows, true);
    $('#reviewCorrectCount').textContent = correct;
    $('#reviewWrongCount').textContent = wrong;
    $('#detailWinTitle').textContent = title || 'Round Report';
    const actions = $('#winActions');
    const normalButtons = Array.from(actions.children);
    normalButtons.forEach(button => { button.style.display = 'none'; });
    const okButton = document.createElement('button');
    okButton.className = 'btn';
    okButton.id = 'btnResultOk';
    okButton.type = 'button';
    okButton.textContent = 'OK';
    okButton.addEventListener('click', () => {
      $('#win').classList.remove('show');
      okButton.remove();
      normalButtons.forEach(button => { button.style.display = ''; });
      renderReviewRows(rows, false);
      $('#detailWin').classList.add('show');
    });
    actions.appendChild(okButton);
    $('#win').classList.add('show');
  }

  $('#btnReviewPlayAgain').addEventListener('click', startFreshRound);
  $('#btnReviewBack').addEventListener('click', () => {
    $('#detailWin').classList.remove('show');
    show('lesson');
  });

  document.addEventListener('pointerdown', (e) => {
    const btn = e.target.closest('button');
    if(!btn || btn.id === 'btnMute') return;
    Sound.tap();
  }, { passive: true });

  /* ============ LESSON GRID ============ */
  const lessonGrid = $('#lessonGrid');
  function computeLessonColumns(n){
    if(n<=4) return 1;
    if(n<=9) return 3;
    if(n<=12) return 4;
    return Math.ceil(Math.sqrt(n));
  }
  function applyLessonGridColumns(){
    let cols = computeLessonColumns(LESSON_COUNT);
    // Keep lesson buttons readable on phones instead of squeezing too many columns.
    if(window.innerWidth < 520) cols = Math.min(cols, 2);
    if(window.innerWidth < 340) cols = 1;
    lessonGrid.style.gridTemplateColumns = `repeat(${cols}, minmax(0,1fr))`;
  }
  const gameMenu = $('#screen-lesson .game-menu');
  function applyGameMenuColumns(){
    const visibleGames = Array.from(gameMenu.querySelectorAll('.game-card'))
      .filter(button => !button.hidden && getComputedStyle(button).display !== 'none');
    gameMenu.classList.toggle('single-column', visibleGames.length <= 4);
    if(visibleGames.length > 4) gameMenu.style.removeProperty('grid-template-columns');
  }
  for(let i=1;i<=LESSON_COUNT;i++){
    const b = document.createElement('button');
    b.className = 'btn';
    b.textContent = lessonLabel(i);
    b.addEventListener('click', () => openLesson(i));
    lessonGrid.appendChild(b);
  }
  applyLessonGridColumns();
  applyGameMenuColumns();
  window.addEventListener('resize', () => { applyLessonGridColumns(); applyGameMenuColumns(); });
  window.addEventListener('orientationchange', () => setTimeout(() => { applyLessonGridColumns(); applyGameMenuColumns(); redrawMatchLines(); }, 120));

  /* ============ LOADER ============ */
  function loadLessonScript(n){
    return new Promise((resolve, reject) => {
      const old = document.getElementById('lesson-script');
      if(old) old.remove();
      window.LESSON_DATA = null;
      window.LESSON_BLANK_RULES = [];
      window.LESSON_BLANK_CONFIG = {};
      const s = document.createElement('script');
      s.id  = 'lesson-script';
      const embedded = window.__INLINE_LESSONS && window.__INLINE_LESSONS[n - 1];
      if (embedded) {
        window.LESSON_DATA = Array.isArray(embedded.words) ? embedded.words : [];
        window.LESSON_BLANK_RULES = Array.isArray(embedded.rules) ? embedded.rules : [];
        window.LESSON_BLANK_CONFIG = embedded.config || {};
        resolve({
          words: window.LESSON_DATA,
          blankRules: window.LESSON_BLANK_RULES,
          blankConfig: window.LESSON_BLANK_CONFIG
        });
        return;
      }
      s.src = './lesson' + n + '/code.js';
      s.onload  = () => resolve({
        words: Array.isArray(window.LESSON_DATA) ? window.LESSON_DATA : [],
        blankRules: Array.isArray(window.LESSON_BLANK_RULES) ? window.LESSON_BLANK_RULES : [],
        blankConfig: window.LESSON_BLANK_CONFIG || {}
      });
      s.onerror = () => reject(new Error('not found'));
      document.head.appendChild(s);
    });
  }

  async function openLesson(n){
    state.lesson = n;
    state.data = null;
    state.blankRules = [];
    state.blankConfig = {};
    state.learnIndex = 0;
    $('#btnBlankGame').hidden = true;
    $('#btnBlankGame').disabled = true;
    applyGameMenuColumns();
    $('#lessonTitle').textContent = lessonLabel(n);
    const status = $('#lessonStatus');
    status.textContent = '0 words loaded';
    status.disabled = true;
    status.title = 'Loading lesson data from local files';
    $('#btnPuzzleGame').disabled = true;
    $('#btnMemoryGame').disabled = true;
    $('#btnMatchGame').disabled = true;
    $('#btnSpellingGame').disabled = true;
    $('#btnPronunciationGame').disabled = true;
    show('lesson');
    try{
      const loaded = await loadLessonScript(n);
      const data = loaded.words;
      if(!data.length) throw new Error('The local lesson has no words.');
      const bad = data.find(w => !w || !String(w.name || '').trim() || !String(w.meaning || '').trim());
      if(bad) throw new Error('Each word needs both name and meaning fields.');
      state.data = data;
      state.blankRules = loaded.blankRules;
      state.blankConfig = loaded.blankConfig;
      status.textContent = data.length + ' words loaded';
      status.disabled = false;
      status.title = 'Open the word list to study';
      $('#btnPuzzleGame').disabled = data.length < PUZZLE_SIZE;
      $('#btnMemoryGame').disabled = data.length < 1;
      $('#btnMatchGame').disabled = data.length < MATCH_PAIRS;
      $('#btnSpellingGame').disabled = data.length < 1;
      $('#btnPronunciationGame').disabled = !data.some(w => w && /^[a-zA-Z]+(?:[ '-][a-zA-Z]+)*$/.test(String(w.name || '').trim()));
      $('#btnBlankGame').hidden = loaded.blankRules.length === 0;
      $('#btnBlankGame').disabled = loaded.blankRules.length === 0;
      applyGameMenuColumns();
      $('#btnPuzzleGame').title = data.length < PUZZLE_SIZE ? 'This game needs at least ' + PUZZLE_SIZE + ' words' : '';
      $('#btnMatchGame').title = data.length < MATCH_PAIRS ? 'This game needs at least ' + MATCH_PAIRS + ' words' : '';
    }catch(err){
      state.data = null;
      $('#btnBlankGame').hidden = true;
      applyGameMenuColumns();
      status.textContent = '0 words loaded';
      status.disabled = true;
      status.title = err && err.message ? err.message : 'Could not load the local lessonN/code.js file';
    }
  }

  /* ============ PUZZLE ============ */
  const ghost = $('#ghost');
  const tray  = $('#tray');
  const puzzleScreen = $('#screen-puzzle');
  let drag = null, press = null;
  const DRAG_THRESHOLD = 5;

  $('#btnPuzzleGame').addEventListener('click', () => {
    if(!state.data) return;
    state.lastGame = 'puzzle';
    buildPuzzle(); show('puzzle');
  });

  const puzzleCountFilled = () => $$('.cell.filled').length;

  function updatePuzzleUI(){
    const filled = puzzleCountFilled();
    const total  = state.puzzle.total;
    $('#progressText').textContent = filled + ' / ' + total;
    $('#progressFill').style.width = ((filled/total)*100) + '%';
    $('#btnCheck').classList.toggle('show', filled===total && !state.puzzle.checked);
  }

  function buildPuzzle(){
    resetWinActions();
    state.puzzle.session++;
    const picked = shuffle(state.data.slice()).slice(0, PUZZLE_SIZE);
    const board = $('#board');
    board.innerHTML = ''; tray.innerHTML = '';
    state.puzzle.total = picked.length;
    state.puzzle.checked = false;
    $('#win').classList.remove('show');
    $('#btnCheck').textContent = '✔ Check Answers';
    $('#btnCheck').classList.remove('show');
    $('#puzzleTitle').textContent = lessonLabel(state.lesson);
    updatePuzzleUI();
    picked.forEach((item, i) => {
      const cell = document.createElement('div');
      cell.className = 'cell';
      cell.dataset.name = item.name;
      cell.style.animation = 'popIn .3s ease';
      cell.style.animationDelay = (i*40)+'ms';
      cell.style.animationFillMode = 'backwards';
      const hint = document.createElement('span');
      hint.className = 'hint';
      hint.textContent = item.name;
      cell.appendChild(hint);
      board.appendChild(cell);
    });
    shuffle(picked.slice()).forEach(item => tray.appendChild(makeTile(item)));
  }

  function makeTile(item){
    const tile = document.createElement('div');
    tile.className = 'tile';
    tile.dataset.name = item.name;
    const label = document.createElement('span');
    label.className = 'tile-label';
    label.textContent = item.meaning;
    tile.appendChild(label);
    return tile;
  }

  function placeTileInCell(cell, tile){
    const ex = cell.querySelector('.tile'); if(ex) ex.remove();
    cell.appendChild(tile);
    cell.classList.add('filled'); cell.classList.remove('lifted');
    cell.dataset.placed = tile.dataset.name;
    void tile.offsetWidth;
  }
  function emptyCell(cell){
    const t = cell.querySelector('.tile'); if(t) t.remove();
    cell.classList.remove('filled','lifted','over');
    cell.dataset.placed = '';
  }
  function swapTilesInCells(a,b){
    const ta = a.querySelector('.tile'), tb = b.querySelector('.tile');
    if(!ta || !tb || ta===tb) return;
    ta.remove(); tb.remove();
    a.appendChild(tb); b.appendChild(ta);
    a.dataset.placed = tb.dataset.name;
    b.dataset.placed = ta.dataset.name;
  }

  const cellAt = (x,y) => { const el=document.elementFromPoint(x,y); return el?el.closest('.cell'):null; };
  const overTray = (x,y) => { const r=tray.getBoundingClientRect(); return x>=r.left&&x<=r.right&&y>=r.top&&y<=r.bottom; };
  const moveGhost = (x,y) => { ghost.style.left=x+'px'; ghost.style.top=y+'px'; };

  function buildGhostFromTile(tile, r){
    ghost.innerHTML = '';
    const clone = tile.cloneNode(true);
    clone.classList.remove('dragging'); clone.style.animation = 'none';
    ghost.appendChild(clone);
    ghost.style.width = r.width+'px'; ghost.style.height= r.height+'px';
    ghost.style.display='block';
  }
  function beginDrag(tile, x, y){
    const sourceCell = tile.closest('.cell');
    const r = tile.getBoundingClientRect();
    buildGhostFromTile(tile, r); moveGhost(x,y);
    tile.classList.add('dragging');
    if(sourceCell) sourceCell.classList.add('lifted');
    tray.classList.add('drag-active');
    drag = { tile, sourceCell };
    Sound.drag();
  }
  function endDrag(){
    if(drag){
      drag.tile.classList.remove('dragging');
      if(drag.sourceCell) drag.sourceCell.classList.remove('lifted');
    }
    ghost.style.display='none'; ghost.innerHTML='';
    $$('.cell').forEach(c => c.classList.remove('over'));
    tray.classList.remove('drag-active');
    drag = null;
  }
  function updateDragHover(x,y){
    const cell = cellAt(x,y);
    $$('.cell').forEach(c => c.classList.toggle('over', c === cell));
  }

  function onPointerDown(e){
    if(drag || press || state.puzzle.checked) return;
    if(!puzzleScreen.classList.contains('active')) return;
    const tile = e.target.closest('.tile'); if(!tile) return;
    e.preventDefault();
    press = { tile, x:e.clientX, y:e.clientY };
  }
  function onPointerMove(e){
    if(press && !drag){
      const dx = e.clientX - press.x, dy = e.clientY - press.y;
      if(dx*dx + dy*dy > DRAG_THRESHOLD*DRAG_THRESHOLD){
        const t = press.tile; press = null;
        beginDrag(t, e.clientX, e.clientY);
      } else return;
    }
    if(drag){ moveGhost(e.clientX, e.clientY); updateDragHover(e.clientX, e.clientY); }
  }
  function onPointerUp(e){
    if(press && !drag){ press = null; return; }
    if(!drag) return;
    const dropCell = cellAt(e.clientX, e.clientY);
    const dropTray = overTray(e.clientX, e.clientY);
    const { tile, sourceCell } = drag;
    endDrag();
    let didSomething = false;
    if(dropCell && dropCell !== sourceCell){
      if(dropCell.classList.contains('filled')){
        if(sourceCell){ swapTilesInCells(sourceCell, dropCell); didSomething = true; }
        else{
          const targetTile = dropCell.querySelector('.tile');
          if(targetTile) targetTile.remove();
          placeTileInCell(dropCell, tile);
          if(targetTile) tray.appendChild(targetTile);
          didSomething = true;
        }
      }else{
        if(sourceCell) emptyCell(sourceCell);
        placeTileInCell(dropCell, tile);
        didSomething = true;
      }
    }else if(dropTray && sourceCell && !dropCell){
      tile.remove(); emptyCell(sourceCell); tray.appendChild(tile);
      didSomething = true;
    }
    if(didSomething) Sound.drop();
    updatePuzzleUI();
  }
  function onPointerCancel(){ press = null; endDrag(); }

  puzzleScreen.addEventListener('pointerdown', onPointerDown);
  document.addEventListener('pointermove', onPointerMove);
  document.addEventListener('pointerup', onPointerUp);
  document.addEventListener('pointercancel', onPointerCancel);
  window.addEventListener('blur', onPointerCancel);
  document.addEventListener('dragstart', e => { if(e.target.closest('.tile,.blank-option')) e.preventDefault(); });

  $('#btnCheck').addEventListener('click', () => {
    // First click checks and colors every puzzle cell. If mistakes exist,
    // the same button becomes OK and opens the simple score screen.
    if(state.puzzle.checked){
      Sound.click();
      showPuzzleResult();
      return;
    }
    if(puzzleCountFilled() !== state.puzzle.total) return;
    state.puzzle.checked = true;
    $('#btnCheck').classList.remove('show');
    Sound.click();
    evaluatePuzzle();
  });

  function showPuzzleResult(){
    const cells = $$('.cell');
    const total = state.puzzle.total;
    const correct = cells.filter(cell => cell.dataset.name === cell.dataset.placed).length;

    $('#winScore').textContent = correct + ' / ' + total + ' correct';
    $('#winDetail').textContent = '';
    if(correct === total){
      $('#winEmoji').textContent = '🏆';
      $('#winTitle').textContent = 'Perfect!';
      $('#winDetail').textContent = 'You solved the whole puzzle.';
      showConfetti();
    }else{
      $('#winEmoji').textContent = correct === 0 ? '😅' : '🎯';
      $('#winTitle').textContent = correct === 0 ? 'Try Again' : 'Nice Try';
      $('#winDetail').textContent = '';
    }
    $('#win').classList.add('show');
  }

  function evaluatePuzzle(){
    const session = state.puzzle.session;
    const total = state.puzzle.total;
    $$('.cell').forEach((cell, i) => {
      const expected = cell.dataset.name;
      const placed = cell.dataset.placed;
      setTimeout(() => {
        if(state.puzzle.session !== session) return;
        if(expected === placed){
          cell.classList.add('correct');
          Sound.correct();
        }else{
          cell.classList.add('wrong');
          const tag = document.createElement('div');
          tag.className = 'answer-tag';
          tag.textContent = expected;
          cell.appendChild(tag);
          Sound.wrong();
        }
      }, i*90);
    });

    setTimeout(() => {
      if(state.puzzle.session !== session) return;
      const correct = $$('.cell').filter(cell => cell.dataset.name === cell.dataset.placed).length;
      if(correct < total){
        // Keep the colored board visible; only now reveal the OK button.
        $('#btnCheck').textContent = 'OK';
        $('#btnCheck').classList.add('show');
      }else{
        // A perfect round goes straight to the score screen without OK.
        showPuzzleResult();
      }
    }, total*90 + 250);
  }

  /* ============ MEMORY ============ */
  const memGrid = $('#memoryGrid');

  $('#btnMemoryGame').addEventListener('click', () => {
    if(!state.data) return;
    state.lastGame = 'memory';
    buildMemory();
    show('memory');
  });

  function updateMemoryUI(){
    const m = state.memory;
    $('#memProgressText').textContent = m.matched + ' / ' + m.total;
    $('#memProgressFill').style.width = ((m.matched/m.total)*100) + '%';
    $('#memMoves').textContent = m.moves;
  }

  function buildMemory(){
    state.memory.session++;
    const m = state.memory;
    const pairs = Math.min(MEMORY_PAIRS, state.data.length);
    const picked = shuffle(state.data.slice()).slice(0, pairs);
    const cards = [];
    picked.forEach((w, i) => {
      cards.push({ type:'en', name:w.name, meaning:w.meaning, pairId:i });
      cards.push({ type:'fa', name:w.name, meaning:w.meaning, pairId:i });
    });
    m.cards = shuffle(cards);
    m.flipped=[]; m.matched=0; m.moves=0; m.locked=false; m.total=pairs;
    $('#win').classList.remove('show');
    $('#memoryTitle').textContent = lessonLabel(state.lesson);
    updateMemoryUI();
    memGrid.innerHTML = '';
    m.cards.forEach((card, i) => {
      const el = document.createElement('button');
      el.type = 'button';
      el.className = 'mem-card';
      el.dataset.index = i;
      el.style.animationDelay = (i*25)+'ms';

      const inner = document.createElement('div');
      inner.className = 'mem-inner';

      const back = document.createElement('div');
      back.className = 'mem-face mem-back';
      const sym = document.createElement('span');
      sym.className = 'mem-symbol';
      sym.textContent = '?';
      back.appendChild(sym);

      const front = document.createElement('div');
      front.className = 'mem-face mem-front ' + card.type;

      if(card.type === 'en') front.textContent = card.name;
      else front.textContent = card.meaning;

      inner.appendChild(back); inner.appendChild(front);
      el.appendChild(inner);
      el.addEventListener('click', () => onMemClick(i));
      memGrid.appendChild(el);
    });
  }

  function onMemClick(i){
    const m = state.memory;
    if(m.locked) return;
    if(m.flipped.includes(i)) return;
    if(m.cards[i].matched) return;
    const session = m.session;
    const el = memGrid.querySelector('.mem-card[data-index="'+i+'"]');
    if(!el) return;
    el.classList.add('flipped');
    Sound.flip();
    m.flipped.push(i);
    if(m.flipped.length !== 2) return;
    m.locked = true;
    m.moves++;
    $('#memMoves').textContent = m.moves;
    const [a,b] = m.flipped;
    const ca = m.cards[a], cb = m.cards[b];
    const isMatch = (ca.pairId === cb.pairId) && (ca.type !== cb.type);
    if(isMatch){
      setTimeout(() => {
        if(state.memory.session !== session) return;
        m.cards[a].matched = true; m.cards[b].matched = true;
        const ea = memGrid.querySelector('.mem-card[data-index="'+a+'"]');
        const eb = memGrid.querySelector('.mem-card[data-index="'+b+'"]');
        if(ea) ea.classList.add('matched');
        if(eb) eb.classList.add('matched');
        m.flipped=[]; m.locked=false; m.matched++;
        updateMemoryUI(); Sound.correct();
        if(m.matched === m.total){
          setTimeout(() => {
            if(state.memory.session !== session) return;
            showMemoryWin();
          }, 500);
        }
      }, 550);
    }else{
      const ea = memGrid.querySelector('.mem-card[data-index="'+a+'"]');
      const eb = memGrid.querySelector('.mem-card[data-index="'+b+'"]');
      if(ea) ea.classList.add('shake');
      if(eb) eb.classList.add('shake');
      Sound.wrong();
      setTimeout(() => {
        if(state.memory.session !== session) return;
        if(ea) ea.classList.remove('flipped','shake');
        if(eb) eb.classList.remove('flipped','shake');
        m.flipped=[]; m.locked=false;
      }, 800);
    }
  }

  function showMemoryWin(){
    const m = state.memory;
    $('#winEmoji').textContent='🎉';
    $('#winTitle').textContent='Well Done';
    $('#winScore').textContent = 'All ' + m.total + ' pairs matched';
    $('#winDetail').textContent = 'Finished in ' + m.moves + ' move' + (m.moves===1?'':'s') + '.';
    $('#win').classList.add('show');
    Sound.win(); showConfetti();
  }

  /* ============ MATCH ============ */
  const matchScreen = $('#screen-match');
  const matchWrap   = $('#matchWrap');
  const matchSvg    = $('#matchSvg');
  const matchLeft   = $('#matchLeft');
  const matchRight  = $('#matchRight');

  $('#btnMatchGame').addEventListener('click', () => {
    if(!state.data) return;
    state.lastGame = 'match';
    buildMatch(); show('match');
  });

  function updateMatchUI(){
    const m = state.match;
    $('#matchProgressText').textContent = m.matched + ' / ' + m.total;
    $('#matchProgressFill').style.width = ((m.matched/m.total)*100) + '%';
  }

  function buildMatch(){
    resetWinActions();
    state.match.session++;
    const m = state.match;
    m.connections = []; m.matched = 0; m.dragging = null; m.confirmed = false; m.checked = false;
    $('#btnConfirmMatch').disabled = false;
    $('#btnConfirmMatch').textContent = '✔ Check Answers';
    $('#matchFeedback').textContent = 'Connect all pairs, then confirm your answers.';

    const pairs = Math.min(MATCH_PAIRS, state.data.length);
    const picked = shuffle(state.data.slice()).slice(0, pairs);
    m.total = pairs;

    const leftList  = shuffle(picked.slice());
    const rightList = shuffle(picked.slice());

    const longestName = Math.max(1, ...picked.map(item => String(item.name || '').length));
    const wrapWidth = Math.max(140, (matchWrap.clientWidth || 540) / 2 - 34);
    const approxCharsPerLine = Math.max(9, Math.floor(wrapWidth / 9));
    const estimatedLines = Math.min(4, Math.max(1, Math.ceil(longestName / approxCharsPerLine)));
    const rowHeight = Math.min(148, Math.max(68, 58 + estimatedLines * 19));
    matchWrap.style.setProperty('--match-row-height', rowHeight + 'px');

    $('#win').classList.remove('show');
    $('#matchTitle').textContent = lessonLabel(state.lesson);
    matchSvg.innerHTML = ''; matchLeft.innerHTML = ''; matchRight.innerHTML = '';

    leftList.forEach(item => {
      const el = document.createElement('div');
      el.className = 'match-item left';
      el.dataset.pairId = item.name;
      el.dataset.side = 'left';
      el.textContent = item.name;
      matchLeft.appendChild(el);
    });

    rightList.forEach(item => {
      const el = document.createElement('div');
      el.className = 'match-item right';
      el.dataset.pairId = item.name;
      el.dataset.side = 'right';
      el.textContent = item.meaning;
      el.setAttribute('dir', 'auto');
      matchRight.appendChild(el);
    });

    updateMatchUI();
  }

  function itemConnPoint(el){
    const r = el.getBoundingClientRect();
    const w = matchWrap.getBoundingClientRect();
    const side = el.dataset.side;
    const x = (side === 'left') ? (r.right - w.left) : (r.left - w.left);
    const y = r.top + r.height/2 - w.top;
    return {x, y};
  }
  function cursorPoint(cx, cy){
    const w = matchWrap.getBoundingClientRect();
    return { x: cx - w.left, y: cy - w.top };
  }
  function makePath(p1, p2){
    const dx = Math.abs(p2.x - p1.x) * 0.4;
    const dir = p2.x > p1.x ? 1 : -1;
    return `M ${p1.x},${p1.y} C ${p1.x + dx*dir},${p1.y} ${p2.x - dx*dir},${p2.y} ${p2.x},${p2.y}`;
  }
  function matchItemAt(x, y){
    const el = document.elementFromPoint(x, y);
    return el ? el.closest('.match-item') : null;
  }
  function endMatchDrag(){
    const m = state.match;
    if(m.dragging){
      if(m.dragging.tempPath && m.dragging.tempPath.parentNode) m.dragging.tempPath.remove();
      if(m.dragging.sourceEl) m.dragging.sourceEl.classList.remove('dragging');
      m.dragging = null;
    }
    $$('.match-item').forEach(el => el.classList.remove('potential','hover'));
  }
  function removeMatchConnectionForItem(item){
    const m = state.match;
    if(!item || m.matched === m.total) return;
    const index = m.connections.findIndex(c => c.leftEl === item || c.rightEl === item);
    if(index < 0) return;
    const conn = m.connections[index];
    if(conn.pathEl && conn.pathEl.parentNode) conn.pathEl.remove();
    conn.leftEl.classList.remove('pending','connected','correct','incorrect');
    conn.rightEl.classList.remove('pending','connected','correct','incorrect');
    m.connections.splice(index,1);
    m.confirmed = false; m.matched = 0;
    $('#btnConfirmMatch').disabled = false;
    $('#btnConfirmMatch').textContent = '✔ Check Answers';
    m.connections.forEach(c => {
      c.pathEl.classList.remove('correct','incorrect');
      c.pathEl.classList.add('pending');
      c.leftEl.classList.remove('correct','incorrect');
      c.rightEl.classList.remove('correct','incorrect');
      c.leftEl.classList.add('pending'); c.rightEl.classList.add('pending');
    });
    $('#matchFeedback').textContent = 'Connection removed. You can connect it again.';
    $('#matchProgressText').textContent = m.connections.length + ' / ' + m.total + ' connected';
    updateMatchUI(); Sound.tap();
  }

  let suppressMatchClick = false;
  matchScreen.addEventListener('click', e => {
    if(suppressMatchClick){ suppressMatchClick = false; e.preventDefault(); return; }
    const item = e.target.closest('.match-item');
    if(item && item.classList.contains('connected')) removeMatchConnectionForItem(item);
  });

  function onMatchPointerDown(e){
    suppressMatchClick = false;
    if(!matchScreen.classList.contains('active')) return;
    const m = state.match;
    if(m.dragging || m.confirmed) return;
    if(m.matched === m.total) return;
    const item = e.target.closest('.match-item'); if(!item) return;
    if(item.classList.contains('connected') || item.classList.contains('pending')) return;
    e.preventDefault();

    const start = itemConnPoint(item);
    const tempPath = document.createElementNS('http://www.w3.org/2000/svg','path');
    tempPath.setAttribute('class','match-path temp');
    tempPath.setAttribute('d', makePath(start, start));
    matchSvg.appendChild(tempPath);

    item.classList.add('dragging');
    m.dragging = {
      sourceEl: item, sourceId: item.dataset.pairId,
      sourceSide: item.dataset.side, sourcePoint: start, tempPath: tempPath
    };
    Sound.drag();

    $$('.match-item').forEach(el => {
      if(el !== item && el.dataset.side !== m.dragging.sourceSide && !el.classList.contains('connected') && !el.classList.contains('pending')){
        el.classList.add('potential');
      }
    });
  }

  function onMatchPointerMove(e){
    const m = state.match;
    if(!m.dragging) return;
    const c = cursorPoint(e.clientX, e.clientY);
    m.dragging.tempPath.setAttribute('d', makePath(m.dragging.sourcePoint, c));
    const over = matchItemAt(e.clientX, e.clientY);
    $$('.match-item').forEach(el => {
      el.classList.toggle('hover', el === over && el !== m.dragging.sourceEl && el.classList.contains('potential'));
    });
  }

  function onMatchPointerUp(e){
    if(!matchScreen.classList.contains('active')) return;
    const m = state.match;
    if(!m.dragging) return;
    const drag = m.dragging;
    m.dragging = null;
    if(drag.tempPath && drag.tempPath.parentNode) drag.tempPath.remove();
    drag.sourceEl.classList.remove('dragging');
    $$('.match-item').forEach(el => el.classList.remove('potential','hover'));
    const target = matchItemAt(e.clientX, e.clientY);
    suppressMatchClick = true;
    if(!target || target === drag.sourceEl) return;
    if(target.classList.contains('connected') || target.classList.contains('pending')) return;
    if(target.dataset.side === drag.sourceSide) return;

    drag.sourceEl.classList.add('pending');
    target.classList.add('pending');
    const leftEl  = drag.sourceEl.dataset.side === 'left' ? drag.sourceEl : target;
    const rightEl = drag.sourceEl.dataset.side === 'right' ? drag.sourceEl : target;
    const path = document.createElementNS('http://www.w3.org/2000/svg','path');
    path.setAttribute('class','match-path pending');
    path.setAttribute('d', makePath(itemConnPoint(leftEl), itemConnPoint(rightEl)));
    matchSvg.appendChild(path);
    m.connections.push({ leftEl, rightEl, pathEl:path, isCorrect:leftEl.dataset.pairId === rightEl.dataset.pairId });
    leftEl.classList.add('connected'); rightEl.classList.add('connected');
    $('#matchFeedback').textContent = m.connections.length + ' / ' + m.total + ' connections made.';
    $('#matchProgressText').textContent = m.connections.length + ' / ' + m.total + ' connected';
    Sound.drop();
  }

  function showMatchResult(){
    const m = state.match;
    const correct = m.connections.filter(conn => conn.leftEl.dataset.pairId === conn.rightEl.dataset.pairId).length;
    $('#winEmoji').textContent = correct === m.total ? '🏆' : (correct === 0 ? '😅' : '🎯');
    $('#winTitle').textContent = correct === m.total ? 'Perfect!' : (correct === 0 ? 'Try Again' : 'Nice Try');
    $('#winScore').textContent = correct + ' / ' + m.total + ' correct';
    $('#winDetail').textContent = correct === m.total ? 'You matched every pair.' : '';
    $('#win').classList.add('show');
    if(correct === m.total){ Sound.win(); showConfetti(); }
  }

  function confirmMatchAnswers(){
    const m = state.match;
    if(m.checked){ Sound.click(); showMatchResult(); return; }
    if(m.connections.length !== m.total){
      $('#matchFeedback').textContent = 'Connect all pairs first (' + m.connections.length + ' of ' + m.total + ').';
      Sound.wrong(); return;
    }
    m.confirmed = true; m.checked = true;
    $('#btnConfirmMatch').disabled = true;
    $('#matchFeedback').textContent = 'Checking your connections...';
    const session = m.session;
    let correct = 0;
    m.connections.forEach((conn, index) => {
      const ok = conn.leftEl.dataset.pairId === conn.rightEl.dataset.pairId;
      if(ok) correct++;
      setTimeout(() => {
        if(state.match.session !== session) return;
        conn.pathEl.classList.remove('pending');
        conn.pathEl.classList.add(ok ? 'correct' : 'incorrect');
        conn.leftEl.classList.remove('pending'); conn.rightEl.classList.remove('pending');
        conn.leftEl.classList.add(ok ? 'correct' : 'incorrect', 'match-reveal');
        conn.rightEl.classList.add(ok ? 'correct' : 'incorrect', 'match-reveal');
        if(!ok){
          const expected = Array.from(matchRight.children).find(el => el.dataset.pairId === conn.leftEl.dataset.pairId);
          const tag = document.createElement('div');
          tag.className = 'match-answer-tag';
          tag.textContent = 'Correct: ' + (expected ? expected.textContent : '');
          conn.leftEl.appendChild(tag);
          if(expected) expected.classList.add('correct');
          Sound.wrong();
        }else Sound.correct();
      }, index * 150);
    });
    m.matched = correct; updateMatchUI();
    setTimeout(() => {
      if(state.match.session !== session) return;
      if(correct < m.total){
        $('#matchFeedback').textContent = correct + ' / ' + m.total + ' pairs correct.';
        $('#btnConfirmMatch').disabled = false;
        $('#btnConfirmMatch').textContent = 'OK';
        $('#btnConfirmMatch').classList.add('show');
      }else{
        $('#matchFeedback').textContent = 'Great job! All connections are correct.';
        showMatchResult();
      }
    }, m.total * 150 + 450);
  }
  $('#btnConfirmMatch').addEventListener('click', confirmMatchAnswers);

  matchScreen.addEventListener('pointerdown', onMatchPointerDown);
  document.addEventListener('pointermove', onMatchPointerMove);
  document.addEventListener('pointerup', onMatchPointerUp);
  document.addEventListener('pointercancel', endMatchDrag);
  window.addEventListener('blur', endMatchDrag);

  function redrawMatchLines(){
    if(!state.match) return;
    state.match.connections.forEach(conn => {
      if(!conn.leftEl.isConnected || !conn.rightEl.isConnected) return;
      const p1 = itemConnPoint(conn.leftEl);
      const p2 = itemConnPoint(conn.rightEl);
      conn.pathEl.setAttribute('d', makePath(p1, p2));
    });
  }
  window.addEventListener('resize', redrawMatchLines);
  matchScreen.addEventListener('scroll', redrawMatchLines);

  function showMatchWin(){
    const m = state.match;
    $('#winEmoji').textContent='🎉';
    $('#winTitle').textContent='Perfect Match';
    $('#winScore').textContent = 'All ' + m.total + ' pairs connected';
    $('#winDetail').textContent = 'Nice work!';
    $('#win').classList.add('show');
    Sound.win(); showConfetti();
  }

  /* ============ FILL IN THE BLANK ============ */
  const blankQuestionEl = $('#blankQuestion');
  const blankOptionsEl = $('#blankOptions');
  const blankFeedbackEl = $('#blankFeedback');
  const blankState = state.blank;

  function fillTemplate(text, vars){
    return String(text).replace(/\{([a-zA-Z0-9_]+)\}/g, (whole, key) =>
      Object.prototype.hasOwnProperty.call(vars, key) ? String(vars[key]) : whole
    );
  }
  function ruleMatches(when, vars){
    if(!when || typeof when !== 'object') return true;
    return Object.entries(when).every(([key, expected]) => {
      const actual = String(vars[key]);
      return Array.isArray(expected) ? expected.map(String).includes(actual) : String(expected) === actual;
    });
  }
  function chooseAnswer(rule, vars){
    const answerRules = Array.isArray(rule.answerRules) ? rule.answerRules : [];
    const matched = answerRules.find(r => ruleMatches(r.when, vars));
    if(matched) return fillTemplate(matched.answer, vars);
    if(rule.answer != null) return fillTemplate(rule.answer, vars);
    return null;
  }
  function makeQuestionFromRule(rule){
    const vars = {};
    const definitions = rule.variables || {};
    for(const [key, values] of Object.entries(definitions)){
      if(!Array.isArray(values) || !values.length) return null;
      vars[key] = values[Math.floor(Math.random() * values.length)];
    }
    const answer = chooseAnswer(rule, vars);
    const template = String(rule.template || '');
    if(answer == null || (template.match(/\{blank\}/g) || []).length !== 1) return null;
    const sentence = fillTemplate(template, vars);
    let options = Array.isArray(rule.options) ? rule.options.map(v => fillTemplate(v, vars)) : [];
    if(Array.isArray(rule.distractors)) options.push(...rule.distractors.map(v => fillTemplate(v, vars)));
    options = [...new Set([...options.map(String), String(answer)])];
    if(options.length < 2) return null;
    return {
      sentence, answer: String(answer), options: shuffle(options),
      explanation: rule.explanation ? fillTemplate(rule.explanation, vars) : '',
      ruleId: rule.id || ''
    };
  }
  function generateBlankQuestions(){
    const rules = Array.isArray(state.blankRules) ? state.blankRules : [];
    const requested = Math.max(1, Math.min(50, Number(state.blankConfig.questionCount) || 10));
    const questions = [];
    const seen = new Set();
    let attempts = 0;
    while(questions.length < requested && attempts < requested * Math.max(20, rules.length * 15)){
      attempts++;
      const rule = rules[Math.floor(Math.random() * rules.length)];
      if(!rule) break;
      const q = makeQuestionFromRule(rule);
      if(!q || seen.has(q.sentence)) continue;
      seen.add(q.sentence); questions.push(q);
    }
    return questions;
  }
  function updateBlankProgress(){
    const total = blankState.questions.length;
    $('#blankProgressText').textContent = (blankState.index + 1) + ' / ' + total;
    $('#blankProgressFill').style.width = (total ? ((blankState.index + (blankState.checked ? 1 : 0)) / total) * 100 : 0) + '%';
  }
  function renderBlankQuestion(){
    const q = blankState.questions[blankState.index];
    if(!q) return;
    blankState.selected = null;
    blankState.checked = false;
    blankState.dragging = null;
    blankQuestionEl.innerHTML = '';
    const parts = q.sentence.split('{blank}');
    blankQuestionEl.append(document.createTextNode(parts[0]));
    const slot = document.createElement('button');
    slot.type = 'button';
    slot.className = 'blank-slot';
    slot.id = 'activeBlankSlot';
    slot.textContent = '________';
    slot.setAttribute('aria-label','Answer blank');
    slot.addEventListener('click', () => {
      if(blankState.checked) return;
      blankState.selected = null;
      slot.textContent = '________';
      slot.classList.remove('filled','correct','wrong');
      $('#btnCheckBlank').disabled = true;
      blankOptionsEl.querySelectorAll('.blank-option').forEach(b => b.classList.remove('used','selected'));
      Sound.tap();
    });
    blankQuestionEl.append(slot, document.createTextNode(parts.slice(1).join('{blank}')));

    blankOptionsEl.innerHTML = '';
    q.options.forEach((option) => {
      const b = document.createElement('button');
      b.type = 'button';
      b.className = 'blank-option';
      b.textContent = option;
      b.draggable = true;
      b.dataset.option = option;
      b.addEventListener('click', () => selectBlankOption(option, b));
      b.addEventListener('dragstart', e => {
        if(blankState.checked) { e.preventDefault(); return; }
        blankState.dragging = option;
        e.dataTransfer.setData('text/plain', option);
        e.dataTransfer.effectAllowed = 'copy';
        b.classList.add('dragging');
      });
      b.addEventListener('dragend', () => { blankState.dragging = null; b.classList.remove('dragging'); });
      blankOptionsEl.appendChild(b);
    });
    slot.addEventListener('dragover', e => {
      if(blankState.checked) return;
      e.preventDefault();
      slot.classList.add('over');
    });
    slot.addEventListener('dragleave', () => slot.classList.remove('over'));
    slot.addEventListener('drop', e => {
      e.preventDefault();
      slot.classList.remove('over');
      if(blankState.checked) return;
      const value = e.dataTransfer.getData('text/plain') || blankState.dragging;
      if(value) selectBlankOption(value);
    });
    blankFeedbackEl.textContent = 'Choose an answer or drag it into the blank.';
    blankFeedbackEl.className = 'blank-feedback';
    $('#btnCheckBlank').hidden = false;
    $('#btnCheckBlank').disabled = true;
    $('#btnNextBlank').hidden = true;
    $('#btnNextBlank').textContent = blankState.index === blankState.questions.length - 1 ? 'See Results' : 'Next';
    updateBlankProgress();
  }
  function selectBlankOption(value, sourceButton){
    if(blankState.checked) return;
    blankState.selected = String(value);
    const slot = $('#activeBlankSlot'); if(!slot) return;
    slot.textContent = String(value);
    slot.classList.add('filled');
    slot.classList.remove('correct','wrong');
    blankOptionsEl.querySelectorAll('.blank-option').forEach(b => {
      b.classList.toggle('selected', b.dataset.option === String(value));
    });
    $('#btnCheckBlank').disabled = false;
    blankFeedbackEl.textContent = 'Answer selected. Press Check Answer.';
    blankFeedbackEl.className = 'blank-feedback';
    Sound.tap();
  }
  function startBlankGame(){
    if(!state.blankRules || !state.blankRules.length) return;
    blankState.questions = generateBlankQuestions();
    blankState.index = 0;
    blankState.score = 0;
    blankState.session++;
    state.lastGame = 'blank';
    if($('#blankTitle')) $('#blankTitle').textContent = lessonLabel(state.lesson);
    if(!blankState.questions.length){
      blankFeedbackEl.textContent = "No valid questions could be generated. Check this lesson's code.js rules.";
      show('blank'); return;
    }
    renderBlankQuestion(); show('blank');
  }
  function checkBlankAnswer(){
    if(blankState.checked || !blankState.selected) return;
    const q = blankState.questions[blankState.index];
    const correct = blankState.selected === q.answer;
    blankState.checked = true;
    if(correct){
      blankState.score++;
      blankFeedbackEl.textContent = 'Correct! ' + (q.explanation || 'Well done.');
      blankFeedbackEl.classList.add('correct');
      Sound.correct();
    }else{
      blankFeedbackEl.textContent = 'Not quite. Correct answer: ' + q.answer + (q.explanation ? ' — ' + q.explanation : '');
      blankFeedbackEl.classList.add('wrong');
      Sound.wrong();
    }
    blankOptionsEl.querySelectorAll('.blank-option').forEach(b => {
      b.disabled = true;
      if(b.dataset.option === q.answer) b.classList.add('answer-correct');
    });
    const slot = $('#activeBlankSlot');
    if(slot){ slot.classList.toggle('correct', correct); slot.classList.toggle('wrong', !correct); }
    $('#btnCheckBlank').hidden = true;
    $('#btnNextBlank').hidden = false;
    updateProgressBlank();
    updateBlankProgress();
  }
  function updateProgressBlank(){ /* kept for compat */ }
  function nextBlankQuestion(){
    if(!blankState.checked) return;
    if(blankState.index < blankState.questions.length - 1){
      blankState.index++; renderBlankQuestion(); return;
    }
    const perfect = blankState.score === blankState.questions.length;
    $('#winEmoji').textContent = perfect ? '🏆' : '📝';
    $('#winTitle').textContent = 'Grammar Practice Complete';
    $('#winScore').textContent = blankState.score + ' / ' + blankState.questions.length + ' correct';
    $('#winDetail').textContent = Math.round(blankState.score / blankState.questions.length * 100) + '% accuracy';
    $('#win').classList.add('show');
    if(perfect){ Sound.win(); showConfetti(); }
  }

  $('#btnBlankGame').addEventListener('click', startBlankGame);
  $('#btnCheckBlank').addEventListener('click', checkBlankAnswer);
  $('#btnNextBlank').addEventListener('click', nextBlankQuestion);

})();
</script>

<script>
/* One stable universal 3D hover/press controller. */
(()=>{
 'use strict';
 const selector='button:not(:disabled),[role="button"]:not([aria-disabled="true"]),.tile,.cell,.blank-option,.match-item,.mem-card';
 let active=null,pressed=false;
 const clamp=(v,a,b)=>Math.max(a,Math.min(b,v));
 function apply(el,x,y,isPressed){
  const r=el.getBoundingClientRect();if(!r.width||!r.height)return;
  const nx=clamp((x-r.left)/r.width*2-1,-1,1);
  const ny=clamp((y-r.top)/r.height*2-1,-1,1);
  const p=isPressed?13:8;
  el.style.setProperty('--tilt-x',(-ny*p).toFixed(2)+'deg');
  el.style.setProperty('--tilt-y',(nx*p).toFixed(2)+'deg');
  el.style.setProperty('--tilt-depth',isPressed?'7px':'4px');
  el.classList.add('pointer-tilt');
 }
 function clear(el){
  if(!el)return;
  el.classList.remove('pointer-tilt');
  ['--tilt-x','--tilt-y','--tilt-depth'].forEach(k=>el.style.removeProperty(k));
 }
 document.addEventListener('pointermove',e=>{
  if(e.pointerType==='touch')return;
  if(pressed&&active){apply(active,e.clientX,e.clientY,true);return;}
  const el=e.target?.closest?.(selector)||null;
  if(active!==el){clear(active);active=el;}
  if(el)apply(el,e.clientX,e.clientY,false);
 },{passive:true});
 document.addEventListener('pointerdown',e=>{
  if(e.pointerType==='mouse'&&e.button!==0)return;
  const el=e.target?.closest?.(selector);if(!el)return;
  if(active!==el)clear(active);
  active=el;pressed=true;apply(el,e.clientX,e.clientY,true);
 },{passive:true});
 function release(e){
  if(!pressed)return;
  pressed=false;
  const el=active;
  if(e?.pointerType!=='touch'&&el?.matches(':hover'))apply(el,e.clientX,e.clientY,false);
  else{clear(el);active=null;}
 }
 document.addEventListener('pointerup',release,{passive:true});
 document.addEventListener('pointercancel',()=>{pressed=false;clear(active);active=null;},{passive:true});
 document.addEventListener('pointerleave',e=>{if(e.target===document&&!pressed){clear(active);active=null;}});
 window.addEventListener('blur',()=>{pressed=false;clear(active);active=null;});
 document.addEventListener('visibilitychange',()=>{if(document.hidden){pressed=false;clear(active);active=null;}});
})();
</script>


<script>
/* Spelling: selectable letter bank, editable answer slots, explicit checking. */
(()=>{
 'use strict';
 const $=s=>document.querySelector(s);
 const state={words:[],index:0,correctWords:0,attempts:0,locked:false,tiles:[],slots:[]};
 const meaning=$('#spellingMeaning'),slotRoot=$('#spellingSlots'),bank=$('#spellingLetters');
 const feedback=$('#spellingFeedback'),check=$('#btnSpellingCheck'),correctAnswer=$('#spellingCorrectAnswer');
 const screen=name=>window.__showGameScreen?.(name);
 const words=()=>window.__getLessonWords?.()||[];
 const shuffle=a=>{for(let i=a.length-1;i>0;i--){const j=Math.floor(Math.random()*(i+1));[a[i],a[j]]=[a[j],a[i]];}return a;};

 function start(){
  state.words=shuffle(words().filter(w=>w&&String(w.name||'').trim()&&String(w.meaning||'').trim()&&/^[a-zA-Z]+$/.test(String(w.name).trim())));
  state.index=0;state.correctWords=0;state.attempts=0;state.locked=false;correctAnswer.textContent='';correctAnswer.classList.remove('visible');
  if(!state.words.length){
   meaning.textContent='No words available';
   feedback.textContent='This lesson has no suitable spelling words.';
   slotRoot.replaceChildren();bank.replaceChildren();check.disabled=true;
   screen('spelling');return;
  }
  window.__setLastGame?.('spelling');
  $('#spellingTitle').textContent='Spelling';
  render();screen('spelling');
 }
 function render(){
  const word=String(state.words[state.index].name).trim();
  meaning.textContent=String(state.words[state.index].meaning);
  correctAnswer.textContent='';correctAnswer.classList.remove('visible');
  slotRoot.replaceChildren();bank.replaceChildren();
  state.tiles=shuffle([...word].map((letter,id)=>({letter,id,slot:-1})));
  state.slots=Array(word.length).fill(null);
  state.locked=false;
  state.slots.forEach((_,i)=>{
   const slot=document.createElement('button');slot.type='button';slot.className='spelling-slot';
   slot.textContent='';slot.setAttribute('aria-label','Answer position '+(i+1));
   slot.addEventListener('click',()=>removeFromSlot(i));slotRoot.appendChild(slot);
  });
  state.tiles.forEach(tile=>{
   const b=document.createElement('button');b.type='button';b.className='spelling-letter';
   b.textContent=tile.letter;b.dataset.tile=String(tile.id);
   b.setAttribute('aria-label','Letter '+tile.letter);
   b.addEventListener('click',()=>toggleTile(tile.id));tile.button=b;bank.appendChild(b);
  });
  feedback.className='spelling-feedback';
  feedback.textContent='Select letters in order. Select a chosen letter again to return it.';
  check.textContent='Check Answers';check.disabled=true;
  $('#spellingProgressText').textContent=(state.index+1)+' / '+state.words.length;
  $('#spellingProgressFill').style.width=(state.index/state.words.length*100)+'%';
 }
 function nextEmpty(){
  return state.slots.findIndex(v=>v===null);
 }
 function place(tile){
  const i=nextEmpty();if(i<0||state.locked)return;
  state.slots[i]=tile.id;tile.slot=i;
  const slot=slotRoot.children[i];slot.textContent=tile.letter;slot.classList.add('filled');
  tile.button.classList.add('chosen');tile.button.setAttribute('aria-pressed','true');
  check.disabled=state.slots.some(v=>v===null);
 }
 function returnTile(tile){
  if(tile.slot<0)return;
  const i=tile.slot;state.slots[i]=null;tile.slot=-1;
  const slot=slotRoot.children[i];slot.textContent='';slot.classList.remove('filled','correct','wrong');
  tile.button.classList.remove('chosen');tile.button.setAttribute('aria-pressed','false');
  check.disabled=true;
 }
 function toggleTile(id){
  if(state.locked)return;
  const tile=state.tiles.find(t=>t.id===id);if(!tile)return;
  if(tile.slot>=0)returnTile(tile);else place(tile);
  feedback.className='spelling-feedback';
  feedback.textContent='Select letters in order. You can tap a selected letter to return it.';
 }
 function removeFromSlot(i){
  if(state.locked)return;
  const id=state.slots[i];if(id===null)return;
  const tile=state.tiles.find(t=>t.id===id);if(tile)returnTile(tile);
 }
 function advanceWord(){
  if(state.index<state.words.length-1){state.index++;render();return;}
  showResult();
 }
 function checkAnswers(){
  // After feedback, OK always moves on to the next word.
  if(state.locked){advanceWord();return;}
  if(state.slots.some(v=>v===null))return;
  const answer=String(state.words[state.index].name).trim();
  let errors=0;
  state.slots.forEach((id,i)=>{
   const tile=state.tiles.find(t=>t.id===id);
   const ok=tile.letter.toLowerCase()===answer[i].toLowerCase();
   const slot=slotRoot.children[i];
   slot.classList.toggle('correct',ok);slot.classList.toggle('wrong',!ok);
   slot.classList.toggle('spelling-correct',ok);slot.classList.toggle('spelling-wrong',!ok);
   slot.replaceChildren(document.createTextNode(tile.letter));
   if(!ok) errors++;
  });
  state.attempts++;
  if(window.__playGameSound)window.__playGameSound(errors?'wrong':'correct');
  if(errors){
   state.locked=true;
   correctAnswer.textContent='Correct: '+answer;
   correctAnswer.classList.add('visible');
   feedback.className='spelling-feedback bad';
   feedback.textContent='Incorrect letters are marked in red. Press OK to continue.';
   check.textContent='OK';check.disabled=false;
   return;
  }
  state.correctWords++;
  advanceWord();
 }
 function showResult(){
  $('#winEmoji').textContent='🔤';$('#winTitle').textContent='Spelling Results';
  $('#winScore').textContent=state.correctWords+' / '+state.words.length+' words correct';
  $('#winDetail').textContent='Checks: '+state.attempts+' · Completed without mistakes: '+(state.correctWords===state.words.length?'Yes':'No');
  $('#win').classList.add('show');
  if(window.__playGameSound)window.__playGameSound('win');
  if(state.correctWords===state.words.length&&window.showSpellingConfetti)window.showSpellingConfetti();
 }
 window.startSpellingGame=start;
 $('#btnSpellingGame')?.addEventListener('click',start);
 $('#btnSpellingBack')?.addEventListener('click',()=>screen('lesson'));
 check?.addEventListener('click',checkAnswers);
})();
</script>

<script>
/* Pronunciation: listen to an English word, then type what you hear. */
(()=>{
 'use strict';
 const $=s=>document.querySelector(s);
 const state={words:[],index:0,correct:0,locked:false};
 const answer=$('#pronunciationAnswer'),feedback=$('#pronunciationFeedback'),check=$('#btnPronunciationCheck');
 const clean=value=>String(value||'').trim().toLocaleLowerCase('en-US').replace(/[’]/g,"'").replace(/\s+/g,' ');
 function play(){
  const word=state.words[state.index];if(!word)return;
  if(!window.__speakEnglishWord?.(word.name)){
   feedback.className='pronunciation-feedback bad';
   feedback.textContent='Speech is unavailable. Tap the speaker button to try again.';
  }
 }
 function render(){
  const word=state.words[state.index];if(!word)return;
  answer.value='';answer.disabled=false;state.locked=false;
  feedback.className='pronunciation-feedback';feedback.textContent='';
  check.textContent='Check Answer';check.disabled=false;
  $('#pronunciationProgressText').textContent=(state.index+1)+' / '+state.words.length;
  $('#pronunciationProgressFill').style.width=(state.index/state.words.length*100)+'%';
  answer.focus({preventScroll:true});
  window.setTimeout(play,220);
 }
 function start(){
  state.words=(window.__getLessonWords?.()||[]).filter(w=>w&&/^[a-zA-Z]+(?:[ '-][a-zA-Z]+)*$/.test(String(w.name||'').trim())&&String(w.meaning||'').trim());
  for(let i=state.words.length-1;i>0;i--){const j=Math.floor(Math.random()*(i+1));[state.words[i],state.words[j]]=[state.words[j],state.words[i]];}
  state.index=0;state.correct=0;state.locked=false;
  window.__setLastGame?.('pronunciation');
  $('#pronunciationTitle').textContent='Pronunciation';
  if(!state.words.length){answer.value='';answer.disabled=true;feedback.className='pronunciation-feedback bad';feedback.textContent='No suitable English words in this lesson.';check.disabled=true;$('#pronunciationProgressText').textContent='0 / 0';$('#pronunciationProgressFill').style.width='0%';window.__showGameScreen?.('pronunciation');return;}
  render();window.__showGameScreen?.('pronunciation');
 }
 function checkAnswer(){
  if(state.locked){
   if(state.index<state.words.length-1){state.index++;render();return;}
   $('#winEmoji').textContent='🎧';$('#winTitle').textContent='Pronunciation Results';
   $('#winScore').textContent=state.correct+' / '+state.words.length+' correct';
   $('#winDetail').textContent='Pronunciation practice completed.';
   $('#win').classList.add('show');return;
  }
  const expected=clean(state.words[state.index].name),given=clean(answer.value);
  if(!given){feedback.className='pronunciation-feedback bad';feedback.textContent='Type the word you heard.';return;}
  state.locked=true;answer.disabled=true;
  if(given===expected){state.correct++;feedback.className='pronunciation-feedback good';feedback.textContent='Correct!';window.__playGameSound?.('correct');}
  else{feedback.className='pronunciation-feedback bad';feedback.textContent='Correct word: '+state.words[state.index].name;window.__playGameSound?.('wrong');}
  check.textContent=state.index<state.words.length-1?'Next':'Finish';
  $('#pronunciationProgressFill').style.width=((state.index+1)/state.words.length*100)+'%';
 }
 $('#btnPronunciationGame')?.addEventListener('click',start);
 $('#btnPronunciationBack')?.addEventListener('click',()=>window.__showGameScreen?.('lesson'));
 $('#btnPronunciationPlay')?.addEventListener('click',play);
 check?.addEventListener('click',checkAnswer);
 answer?.addEventListener('keydown',event=>{if(event.key==='Enter'){event.preventDefault();check.click();}});
 window.startPronunciationGame=start;
})();
</script>
<script>window.__INLINE_LESSONS = [{"words":[{"name":"Continents","meaning":"قاره ها"},{"name":"North America","meaning":"آمریکای شمالی"},{"name":"South America","meaning":"آمیرکای جنوبی"},{"name":"Europe","meaning":"اروپا"},{"name":"Asia","meaning":"آسیا"},{"name":"Africa","meaning":"آفریقا"},{"name":"Australia","meaning":"استرالیا"},{"name":"Countries","meaning":"کشور ها"},{"name":"country","meaning":"کشور"},{"name":"Iran","meaning":"ایران"},{"name":"China","meaning":"چین"},{"name":"Germany","meaning":"آلمان"},{"name":"German","meaning":"آلمانی"},{"name":"Japan","meaning":"ژاپن"},{"name":"Indonesia","meaning":"اندونزی"},{"name":"India","meaning":"هند"},{"name":"Egypt","meaning":"مصر"},{"name":"Italy","meaning":"ایتالیا"},{"name":"Iraq","meaning":"عراق"},{"name":"nationality","meaning":"ملیّت"},{"name":"cousin","meaning":"عمو زاده/خاله زاده"},{"name":"beautiful","meaning":"زیبا"},{"name":"pronunciation","meaning":"تلفظ"},{"name":"role play","meaning":"نقش بازی کردن"}],"rules":[],"config":{"questionCount":10}},{"words":[{"name":"Week","meaning":"هفته"},{"name":"day","meaning":"روز"},{"name":"Saturday","meaning":"شنبه"},{"name":"Sunday","meaning":"یکشنبه"},{"name":"Monday","meaning":"دوشنبه"},{"name":"Tuesday","meaning":"سه‌شنبه"},{"name":"Wednesday","meaning":"چهارشنبه"},{"name":"Thursday","meaning":"پنجشنبه"},{"name":"Friday","meaning":"جمعه"},{"name":"Weekdays","meaning":"روزهای کاری"},{"name":"the Weekend","meaning":"آخر هفته"},{"name":"Morning","meaning":"صبح"},{"name":"sunrise","meaning":"طلوع خورشید"},{"name":"midday","meaning":"ظهر"},{"name":"afternoon","meaning":"بعدازظهر"},{"name":"evening","meaning":"عصر"},{"name":"sunset","meaning":"غروب خورشید"},{"name":"Night","meaning":"شب"},{"name":"midnight","meaning":"نیمه‌شب"},{"name":"activities","meaning":"فعالیت‌ها"},{"name":"go to school","meaning":"رفتن به مدرسه"},{"name":"school","meaning":"مدرسه"},{"name":"go to the gym","meaning":"رفتن به باشگاه"},{"name":"Gym","meaning":"باشگاه"},{"name":"play sports","meaning":"ورزش کردن"},{"name":"study lessons","meaning":"درس خواندن"},{"name":"library","meaning":"کتابخانه"},{"name":"shopping","meaning":"خرید کردن"},{"name":"visit relatives","meaning":"ملاقات خویشاوندان"},{"name":"relatives","meaning":"خویشاوندان"},{"name":"relax","meaning":"استراحت کردن"},{"name":"watch TV","meaning":"تماشای تلوزیون"},{"name":"correct","meaning":"صحیح"}],"rules":[],"config":{"questionCount":10}},{"words":[{"name":"ability","meaning":"توانایی"},{"name":"well","meaning":"خوب"},{"name":"very good","meaning":"خیلی خوب"},{"name":"cook food","meaning":"غذا پختن"},{"name":"make","meaning":"ساختن"},{"name":"make a cake","meaning":"کیک پختن"},{"name":"tea","meaning":"چای"},{"name":"draw","meaning":"نقاشی کشیدن"},{"name":"drawing book","meaning":"دفتر نقاشی"},{"name":"take photos","meaning":"عکس گرفتن"},{"name":"read","meaning":"خواندن"},{"name":"puzzle","meaning":"معما"},{"name":"ride a bicycle","meaning":"دوچرخه سواری"},{"name":"bicycle","meaning":"دوچرخه"},{"name":"ride a horse","meaning":"اسب سواری"},{"name":"run","meaning":"دویدن"},{"name":"swim","meaning":"شنا کردن"},{"name":"speak","meaning":"صحبت کردن"},{"name":"playing football","meaning":"فوتبال بازی کردن"},{"name":"play chess","meaning":"شطرنج بازی کردن"},{"name":"recite the Holy Quran","meaning":"تلاوت قرآن کریم"},{"name":"work with a computer","meaning":"کار کردن با کامپیوتر"},{"name":"search the web","meaning":"گشت و گزار در اینترنت"},{"name":"between","meaning":"بین"},{"name":"use","meaning":"استفاده کردن"}],"rules":[],"config":{"questionCount":10}},{"words":[{"name":"Health","meaning":"سلامتی"},{"name":"pain","meaning":"درد"},{"name":"headache","meaning":"سردرد"},{"name":"backache","meaning":"کمر درد"},{"name":"stomachache","meaning":"شکم درد"},{"name":"toothache","meaning":"دندان درد"},{"name":"earache","meaning":"گوش درد"},{"name":"sore throat","meaning":"سوزش گلو"},{"name":"sore eyes","meaning":"سوزش چشم"},{"name":"running nose","meaning":"آبریزش بینی"},{"name":"flu","meaning":"آنفولانزا"},{"name":"doctor","meaning":"دکتر"}],"rules":[],"config":{"questionCount":10}}];</script><script>if("serviceWorker" in navigator && location.protocol!=="file:"){window.addEventListener("load",()=>navigator.serviceWorker.register("./sw.js").then(reg=>reg.update()).catch(()=>{}));}</script></body>
</html>
