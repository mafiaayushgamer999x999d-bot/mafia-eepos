<!doctype html><html><head><meta charset=utf8><meta name=viewport content="width=device-width,initial-scale=1,viewport-fit=cover"><style>:root{color-scheme:light;box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}html{scroll-padding-top:env(safe-area-inset-top,0px)}body{margin:0;padding:0;font:14px -apple-system,BlinkMacSystemFont,sans-serif;background:#fff;color:#000}img{max-width:100%}[hidden]:not([hidden=until-found i]){display:none!important}</style></head><body>
<title>Header Hero</title>
<meta name="claude:viewport-fit-sides" content="cover">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Lilita+One&family=Nunito:wght@600;800&display=swap">
<style>
  /* Layout: one-screen game. Slim top bar, then a 360x600 canvas scaled to fit the remaining space. Night match under floodlights; committed single look. */
  :root {
    --night: #0d1a2b;
    --sky: #1b3a5c;
    --grass: #2f9150;
    --grass-deep: #277b43;
    --chalk: #f3f5ee;
    --kit: #ffbf1f;
    --kit-deep: #e79b00;
    --skin: #e7a870;
    --skin-keeper: #c68754;
    --hair: #2a1b14;
    --ink: #0f1826;
    --accent: #ff5733;
    --muted: #8fa6bf;
    --font-display: "Lilita One", "Arial Rounded MT Bold", system-ui, sans-serif;
    --font-body: "Nunito", system-ui, -apple-system, "Segoe UI", sans-serif;
    color-scheme: dark;
  }
  html, body { height: 100%; }
  body {
    margin: 0;
    box-sizing: border-box;
    display: flex;
    flex-direction: column;
    gap: 10px;
    padding-block: 12px;
    padding-left: max(16px, env(safe-area-inset-left, 0px));
    padding-right: max(16px, env(safe-area-inset-right, 0px));
    background: var(--night);
    color: var(--chalk);
    font: 600 14px/1.4 var(--font-body);
    overflow: hidden;
  }
  .bar { display: flex; align-items: baseline; justify-content: space-between; gap: 12px; flex: none; }
  .bar h1 { margin: 0; font: 400 22px/1 var(--font-display); letter-spacing: 0.04em; text-transform: uppercase; }
  .bar h1 span { color: var(--accent); }
  .best { color: var(--muted); font-weight: 800; letter-spacing: 0.08em; text-transform: uppercase; font-size: 12px; font-variant-numeric: tabular-nums; }
  .best b { color: var(--chalk); font-size: 15px; margin-left: 6px; }
  .stage { flex: 1; min-height: 0; min-width: 0; display: flex; align-items: center; justify-content: center; }
  canvas { display: block; border-radius: 12px; touch-action: none; user-select: none; -webkit-user-select: none; outline: none; background: var(--sky); }
  canvas:focus-visible { outline: 3px solid var(--accent); outline-offset: 3px; }
  .hint { flex: none; text-align: center; color: var(--muted); font-size: 12px; }
</style>

<div class="bar">
  <h1>Header <span>Hero</span></h1>
  <div class="best">Best<b id="best">0</b></div>
</div>
<div class="stage" id="stage">
  <canvas id="c" tabindex="0" aria-label="Header Hero game. Tap, click or press Space to flap."></canvas>
</div>
<div class="hint">Tap, click or press Space to flap. Squeeze between the goalkeepers.</div>

<script>
(function () {
  var W = 360, H = 600, GROUND = 70;
  var HW = 34;              // keeper half width used for collisions
  var SPACING = 190;
  var cv = document.getElementById('c');
  var ctx = cv.getContext('2d');
  var stage = document.getElementById('stage');
  var bestEl = document.getElementById('best');

  var css = getComputedStyle(document.documentElement);
  function tok(n) { return css.getPropertyValue(n).trim(); }
  var C = {
    night: tok('--night'), sky: tok('--sky'), grass: tok('--grass'), grassDeep: tok('--grass-deep'),
    chalk: tok('--chalk'), kit: tok('--kit'), kitDeep: tok('--kit-deep'), skin: tok('--skin'),
    skinKeeper: tok('--skin-keeper'), hair: tok('--hair'), ink: tok('--ink'), accent: tok('--accent'),
    display: tok('--font-display')
  };
  var reduceMotion = window.matchMedia && window.matchMedia('(prefers-reduced-motion: reduce)').matches;

  function resize() {
    var r = stage.getBoundingClientRect();
    var s = Math.min(r.width / W, r.height / H);
    if (!(s > 0)) s = 1;
    var cw = Math.floor(W * s), ch = Math.floor(H * s);
    var dpr = Math.min(window.devicePixelRatio || 1, 3);
    cv.style.width = cw + 'px';
    cv.style.height = ch + 'px';
    cv.width = Math.round(cw * dpr);
    cv.height = Math.round(ch * dpr);
  }
  window.addEventListener('resize', resize);
  resize();
  if (document.fonts && document.fonts.load) { document.fonts.load('28px "Lilita One"').catch(function () {}); }

  // ---- state
  var best = 0;
  try { best = parseInt(localStorage.getItem('header-hero-best') || '0', 10) || 0; } catch (e) {}
  bestEl.textContent = best;

  var state = 'ready';
  var bird, pipes, score, speed, groundX, particles, shake, t = 0, overAt = 0, newBest = false, flapT = 0;

  function reset() {
    bird = { x: 96, y: 250, vy: 0, rot: 0, r: 19 };
    pipes = []; score = 0; speed = 150; particles = []; shake = 0; newBest = false;
  }
  reset();
  groundX = 0;

  // fixed crowd pattern for the stand behind the pitch
  var crowd = [];
  (function () {
    var seed = 7;
    function rnd() { seed = (seed * 16807) % 2147483647; return seed / 2147483647; }
    var cols = ['#f3f5ee', '#ffbf1f', '#ff5733', '#6cc3ff', '#b58cff', '#8fe3a2'];
    for (var i = 0; i < 150; i++) {
      crowd.push({ x: rnd() * 400, y: rnd() * 78, c: cols[Math.floor(rnd() * cols.length)], r: 2 + rnd() * 2 });
    }
  })();

  function rand(a, b) { return a + Math.random() * (b - a); }
  function clamp(v, a, b) { return Math.max(a, Math.min(b, v)); }

  function flap() {
    if (state === 'ready') { state = 'play'; }
    if (state === 'play') { bird.vy = -440; flapT = 0.25; return; }
    if (state === 'over' && t - overAt > 0.5) { reset(); state = 'ready'; }
  }

  function spawn() {
    var gap = Math.max(128, 156 - score * 1.3);
    var minTop = 70, maxTop = H - GROUND - 70 - gap;
    pipes.push({ x: W + 50, top: rand(minTop, maxTop), gap: gap, passed: false });
  }

  function die() {
    if (state === 'over') return;
    state = 'over'; overAt = t;
    shake = reduceMotion ? 0 : 0.35;
    var cols = [C.accent, C.kit, C.chalk, C.skin];
    for (var i = 0; i < 18; i++) {
      particles.push({ x: bird.x, y: bird.y, vx: rand(-180, 180), vy: rand(-320, -40), life: rand(0.5, 1), c: cols[i % cols.length], s: rand(3, 6) });
    }
    if (score > best) {
      best = score; newBest = true; bestEl.textContent = best;
      try { localStorage.setItem('header-hero-best', String(best)); } catch (e) {}
    }
  }

  function circleRect(cx, cy, r, rx, ry, rw, rh) {
    var nx = clamp(cx, rx, rx + rw), ny = clamp(cy, ry, ry + rh);
    var dx = cx - nx, dy = cy - ny;
    return dx * dx + dy * dy < r * r;
  }

  function update(dt) {
    if (flapT > 0) flapT -= dt;
    if (state === 'ready') {
      bird.y = 250 + Math.sin(t * 4) * 8;
      bird.rot = Math.sin(t * 4) * 0.05;
      groundX = (groundX + 90 * dt) % 80;
      return;
    }
    if (state === 'play') {
      speed = 150 + Math.min(score * 3, 60);
      bird.vy += 1500 * dt;
      bird.y += bird.vy * dt;
      bird.rot = clamp(bird.vy / 600, -0.5, 1.2);
      if (bird.y < bird.r) { bird.y = bird.r; if (bird.vy < 0) bird.vy = 0; }
      groundX = (groundX + speed * dt) % 80;
      if (!pipes.length || pipes[pipes.length - 1].x < W - SPACING) spawn();
      var rr = bird.r - 3;
      for (var i = 0; i < pipes.length; i++) {
        var p = pipes[i];
        p.x -= speed * dt;
        if (!p.passed && p.x + HW < bird.x) { p.passed = true; score++; }
        if (circleRect(bird.x, bird.y, rr, p.x - HW, -10, HW * 2, p.top + 10) ||
            circleRect(bird.x, bird.y, rr, p.x - HW, p.top + p.gap, HW * 2, H)) die();
      }
      while (pipes.length && pipes[0].x < -60) pipes.shift();
      if (bird.y + bird.r >= H - GROUND) { bird.y = H - GROUND - bird.r; die(); }
    } else if (state === 'over') {
      if (bird.y + bird.r < H - GROUND) {
        bird.vy += 1500 * dt; bird.y += bird.vy * dt; bird.rot = Math.min(bird.rot + 6 * dt, 1.6);
        if (bird.y + bird.r > H - GROUND) bird.y = H - GROUND - bird.r;
      }
    }
    if (shake > 0) shake -= dt;
    for (var k = particles.length - 1; k >= 0; k--) {
      var q = particles[k];
      q.vy += 900 * dt; q.x += q.vx * dt; q.y += q.vy * dt; q.life -= dt;
      if (q.life <= 0) particles.splice(k, 1);
    }
  }

  // ---- drawing
  function ink() { ctx.strokeStyle = C.ink; ctx.lineWidth = 2.5; ctx.lineJoin = 'round'; ctx.lineCap = 'round'; }
  function circ(x, y, r) { ctx.beginPath(); ctx.arc(x, y, r, 0, Math.PI * 2); }
  function rr(x, y, w, h, r) {
    ctx.beginPath();
    ctx.moveTo(x + r, y); ctx.arcTo(x + w, y, x + w, y + h, r); ctx.arcTo(x + w, y + h, x, y + h, r);
    ctx.arcTo(x, y + h, x, y, r); ctx.arcTo(x, y, x + w, y, r); ctx.closePath();
  }

  function drawBackground() {
    var g = ctx.createLinearGradient(0, 0, 0, H - GROUND);
    g.addColorStop(0, C.night); g.addColorStop(1, C.sky);
    ctx.fillStyle = g; ctx.fillRect(0, 0, W, H);
    // floodlight glows
    [60, 300].forEach(function (lx) {
      var rg = ctx.createRadialGradient(lx, 20, 4, lx, 20, 190);
      rg.addColorStop(0, 'rgba(255,248,214,0.55)'); rg.addColorStop(1, 'rgba(255,248,214,0)');
      ctx.fillStyle = rg; ctx.fillRect(0, 0, W, 260);
      ctx.fillStyle = C.chalk;
      for (var i = 0; i < 3; i++) for (var j = 0; j < 2; j++) { circ(lx - 8 + i * 8, 14 + j * 8, 2.6); ctx.fill(); }
    });
    // stand with crowd
    var standTop = H - GROUND - 96;
    ctx.fillStyle = '#10243b'; ctx.fillRect(0, standTop, W, 96);
    var off = (t * 12) % 400;
    for (var i = 0; i < crowd.length; i++) {
      var c = crowd[i];
      var x = ((c.x - off * 0.3) % 400 + 400) % 400;
      if (x > W + 4) continue;
      var bob = reduceMotion ? 0 : Math.sin(t * 5 + c.x) * 1.2;
      ctx.fillStyle = c.c; circ(x, standTop + 10 + c.y + bob, c.r); ctx.fill();
    }
    ctx.fillStyle = 'rgba(13,26,43,0.55)'; ctx.fillRect(0, standTop, W, 96);
  }

  function drawGround() {
    var y = H - GROUND;
    for (var i = -2; i < W / 40 + 2; i++) {
      ctx.fillStyle = (i & 1) ? C.grassDeep : C.grass;
      ctx.fillRect(i * 40 - groundX, y, 40, GROUND);
    }
    ctx.fillStyle = C.chalk; ctx.fillRect(0, y, W, 4);
    ctx.fillStyle = C.ink; ctx.fillRect(0, y - 2, W, 2);
  }

  function drawKeeper(cx, len, t0) {
    // upright keeper: head at y=0, stretched jersey running down len px
    var bw = 54, hx = cx - bw / 2;
    // body
    ctx.fillStyle = C.kit; ink();
    rr(hx, 30, bw, len, 14); ctx.fill(); ctx.stroke();
    // stripes
    ctx.save(); rr(hx, 30, bw, len, 14); ctx.clip();
    ctx.fillStyle = C.kitDeep;
    for (var y = 96; y < len + 30; y += 36) ctx.fillRect(hx, y, bw, 10);
    ctx.restore();
    // collar + number
    ctx.fillStyle = C.ink; ctx.beginPath(); ctx.moveTo(cx - 10, 30); ctx.lineTo(cx, 44); ctx.lineTo(cx + 10, 30); ctx.closePath(); ctx.fill();
    ctx.font = '26px ' + C.display; ctx.textAlign = 'center'; ctx.textBaseline = 'alphabetic';
    ctx.fillStyle = C.ink; ctx.fillText('1', cx, 76);
    // gloves
    var bob = reduceMotion ? 0 : Math.sin(t0 * 6 + cx * 0.04) * 3;
    [-1, 1].forEach(function (s) {
      var gx = cx + s * (bw / 2 + 2), gy = 62 + bob * s;
      ctx.fillStyle = C.chalk; circ(gx, gy, 11); ctx.fill(); ink(); ctx.stroke();
      ctx.fillStyle = C.accent; rr(gx - 9, gy + 7, 18, 6, 3); ctx.fill(); ctx.stroke();
    });
    // head
    ctx.fillStyle = C.skinKeeper; circ(cx, 16, 19); ctx.fill(); ink(); ctx.stroke();
    // cap
    ctx.fillStyle = C.ink; ctx.beginPath(); ctx.arc(cx, 13, 19.5, Math.PI, Math.PI * 2); ctx.closePath(); ctx.fill();
    rr(cx - 28, 11, 22, 5, 2.5); ctx.fill();
    // eyes (look toward the player, left)
    ctx.fillStyle = C.chalk; circ(cx - 7, 18, 5); ctx.fill(); circ(cx + 5, 18, 5); ctx.fill();
    ctx.fillStyle = C.ink; circ(cx - 9, 19, 2.3); ctx.fill(); circ(cx + 3, 19, 2.3); ctx.fill();
    // brows + open mouth
    ctx.beginPath(); ctx.moveTo(cx - 13, 10); ctx.lineTo(cx - 3, 13); ctx.moveTo(cx + 11, 10); ctx.lineTo(cx + 1, 13); ink(); ctx.stroke();
    ctx.fillStyle = C.ink; ctx.beginPath(); ctx.ellipse(cx - 2, 28, 4, 3, 0, 0, Math.PI * 2); ctx.fill();
  }

  function drawPipes() {
    for (var i = 0; i < pipes.length; i++) {
      var p = pipes[i];
      // bottom keeper
      ctx.save(); ctx.translate(0, p.top + p.gap);
      drawKeeper(p.x, H - GROUND - (p.top + p.gap) + 40, t + i);
      ctx.restore();
      // top keeper, upside down
      ctx.save(); ctx.translate(0, p.top); ctx.scale(1, -1);
      drawKeeper(p.x, p.top + 50, t + i);
      ctx.restore();
    }
  }

  function drawHead(x, y, rot) {
    ctx.save(); ctx.translate(x, y); ctx.rotate(rot);
    // wing
    var wa = flapT > 0 ? Math.sin(t * 40) * 0.7 : 0.2;
    ctx.save(); ctx.translate(-14, 6); ctx.rotate(-0.5 + wa);
    ctx.fillStyle = C.chalk; ink(); ctx.beginPath(); ctx.ellipse(-8, 0, 13, 6, 0, 0, Math.PI * 2); ctx.fill(); ctx.stroke();
    ctx.restore();
    // ear + head
    ctx.fillStyle = C.skin; circ(-17, 4, 4.5); ctx.fill(); ink(); ctx.stroke();
    circ(0, 0, 19); ctx.fill(); ctx.stroke();
    // headband
    ctx.save(); circ(0, 0, 18.5); ctx.clip();
    ctx.fillStyle = C.accent; ctx.fillRect(-20, -9, 40, 6);
    ctx.restore();
    // hair spikes
    ctx.fillStyle = C.hair; ctx.beginPath();
    ctx.moveTo(-17, -9); ctx.lineTo(-17, -19); ctx.lineTo(-10, -14); ctx.lineTo(-6, -26);
    ctx.lineTo(0, -17); ctx.lineTo(7, -26); ctx.lineTo(10, -15); ctx.lineTo(17, -20); ctx.lineTo(17, -9);
    ctx.closePath(); ctx.fill(); ink(); ctx.stroke();
    // eyes
    ctx.fillStyle = C.chalk; circ(3, 1, 5.2); ctx.fill(); circ(13, 1, 5.2); ctx.fill();
    ctx.fillStyle = C.ink; circ(5, 1.5, 2.4); ctx.fill(); circ(15, 1.5, 2.4); ctx.fill();
    // grin
    ctx.beginPath(); ctx.arc(8, 6, 7.5, 0.15 * Math.PI, 0.85 * Math.PI); ink(); ctx.stroke();
    ctx.restore();
  }

  function text(str, x, y, size, fill, align) {
    ctx.font = size + 'px ' + C.display;
    ctx.textAlign = align || 'center'; ctx.textBaseline = 'alphabetic';
    ctx.lineJoin = 'round'; ctx.lineWidth = Math.max(4, size / 6); ctx.strokeStyle = C.ink;
    ctx.strokeText(str, x, y); ctx.fillStyle = fill || C.chalk; ctx.fillText(str, x, y);
  }

  function draw() {
    ctx.setTransform(cv.width / W, 0, 0, cv.height / H, 0, 0);
    ctx.save();
    if (shake > 0) ctx.translate(rand(-4, 4), rand(-4, 4));
    drawBackground();
    drawPipes();
    drawGround();
    drawHead(bird.x, bird.y, bird.rot);
    for (var i = 0; i < particles.length; i++) {
      var q = particles[i];
      ctx.globalAlpha = clamp(q.life * 2, 0, 1); ctx.fillStyle = q.c; ctx.fillRect(q.x, q.y, q.s, q.s);
    }
    ctx.globalAlpha = 1;
    ctx.restore();

    if (state === 'play') text(String(score), W / 2, 92, 58);
    if (state === 'ready') {
      text('HEADER HERO', W / 2, 150, 44, C.kit);
      text('Tap to flap', W / 2, 400, 28);
      text('Dodge the keepers', W / 2, 432, 20, C.chalk);
    }
    if (state === 'over') {
      ctx.fillStyle = 'rgba(13,26,43,0.82)'; rr(40, 170, W - 80, 230, 18); ctx.fill();
      ctx.strokeStyle = C.chalk; ctx.lineWidth = 3; ctx.stroke();
      text('FULL TIME', W / 2, 224, 34, C.kit);
      text('Score ' + score, W / 2, 278, 32);
      text('Best ' + best, W / 2, 318, 24, C.chalk);
      if (newBest && score > 0) text('NEW BEST!', W / 2, 352, 20, C.accent);
      if (t - overAt > 0.5) text('Tap to retry', W / 2, 384, 20, C.chalk);
    }
  }

  // ---- loop + input
  var last = performance.now();
  function frame(now) {
    var dt = Math.min((now - last) / 1000, 0.033); last = now; t += dt;
    update(dt); draw();
    requestAnimationFrame(frame);
  }
  requestAnimationFrame(frame);

  stage.addEventListener('pointerdown', function (e) { e.preventDefault(); flap(); try { cv.focus({ preventScroll: true }); } catch (x) {} });
  window.addEventListener('keydown', function (e) {
    if (e.code === 'Space' || e.code === 'ArrowUp' || e.code === 'KeyW') { e.preventDefault(); if (!e.repeat) flap(); }
  });
})();
</script>

</body></html>
