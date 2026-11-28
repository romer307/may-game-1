<!DOCTYPE html>
<html lang="ru">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>2D Minecraft</title>
  <style>
    body {
      margin: 0;
      background: #1a1a1a;
      color: #fff;
      font-family: system-ui, sans-serif;
      display: flex;
      flex-direction: column;
      align-items: center;
      user-select: none;
    }
    canvas {
      border: 3px solid #555;
      max-width: 100%;
      touch-action: none;
      margin-top: 8px;
      background: #70c5ff;
    }
    .hud {
      display: flex;
      gap: 6px;
      flex-wrap: wrap;
      justify-content: center;
      margin: 8px 0;
    }
    button {
      padding: 8px 12px;
      font-size: 14px;
      font-weight: bold;
      cursor: pointer;
      background: #333;
      color: #fff;
      border: 2px solid #666;
      border-radius: 6px;
    }
    button.active {
      border-color: #ffd700;
      background: #555;
    }
    #modeBtn {
      background: #2563eb;
      border-color: #60a5fa;
    }
    p {
      font-size: 12px;
      color: #bbb;
      margin: 4px;
      text-align: center;
    }
  </style>
</head>
<body>

  <div class="hud">
    <button id="grass" class="active">Трава</button>
    <button id="dirt">Земля</button>
    <button id="stone">Камень</button>
    <button id="wood">Дерево</button>
    <button id="modeBtn">Режим: Удар / Ломать</button>
    <button id="reset">Новый мир</button>
  </div>

  <canvas id="c" width="800" height="440"></canvas>

  <div class="hud">
    <button id="left">◀ Влево</button>
    <button id="jump">▲ Прыжок</button>
    <button id="right">Вправо ▶</button>
  </div>

  <p>Нажимай на животных (розовые) и монстров (зелёные), чтобы бить их!</p>

<script>
(() => {
  const c = document.getElementById('c');
  const ctx = c.getContext('2d');
  const S = 40;
  const COLS = 60;
  const ROWS = 11;

  const colors = {
    grass: '#55b949',
    dirt: '#94623b',
    stone: '#87909b',
    wood: '#8b5a2b',
    leaf: '#2d8c45'
  };

  let world = [];
  let entities = [];
  let player = {};
  let cam = 0;
  let selected = 'grass';
  let buildMode = false;
  let left = false, right = false;

  function makeWorld() {
    world = Array.from({ length: COLS }, () => Array(ROWS).fill(null));
    for (let x = 0; x < COLS; x++) {
      const ground = 6 + Math.round(Math.sin(x * 0.28) * 1.4 + Math.cos(x * 0.09) * 1.5);
      for (let y = ground; y < ROWS; y++) {
        if (y === ground) world[x][y] = 'grass';
        else if (y - ground <= 2) world[x][y] = 'dirt';
        else world[x][y] = 'stone';
      }
    }

    // Деревья
    [8, 17, 29, 43, 52].forEach(x => {
      if (x >= COLS) return;
      const y = world[x].findIndex(b => b !== null);
      if (y < 4) return;
      for (let h = 1; h <= 3; h++) world[x][y - h] = 'wood';
      for (let dx = -2; dx <= 2; dx++) {
        for (let dy = -5; dy <= -3; dy++) {
          const nx = x + dx, ny = y + dy;
          if (nx >= 0 && nx < COLS && ny >= 0 && ny < ROWS && !world[nx][ny]) {
            world[nx][ny] = 'leaf';
          }
        }
      }
    });

    player = {
      x: 120, y: 80, w: 26, h: 34,
      vx: 0, vy: 0, onGround: false,
      hp: 100, maxHp: 100, invuln: 0
    };
    cam = 0;

    // Животные и монстры рядом со стартом, чтобы сразу их видеть
    entities = [
      { type: 'animal', x: 260, y: 60, w: 30, h: 22, vx: 0, vy: 0, hp: 30, maxHp: 30, dir: 1, timer: 40 },
      { type: 'animal', x: 480, y: 60, w: 30, h: 22, vx: 0, vy: 0, hp: 30, maxHp: 30, dir: -1, timer: 70 },
      { type: 'monster', x: 380, y: 60, w: 26, h: 34, vx: 0, vy: 0, hp: 50, maxHp: 50, dir: -1, timer: 0 },
      { type: 'monster', x: 750, y: 60, w: 26, h: 34, vx: 0, vy: 0, hp: 50, maxHp: 50, dir: 1, timer: 0 }
    ];
  }

  makeWorld();

  function solidAt(px, py) {
    const x = Math.floor(px / S), y = Math.floor(py / S);
    return x < 0 || x >= COLS || y >= ROWS ? true : (y >= 0 && world[x][y] !== null && world[x][y] !== 'leaf');
  }

  function jump(entity) {
    if (entity.onGround) {
      entity.vy = -10.5;
      entity.onGround = false;
    }
  }

  document.addEventListener('keydown', e => {
    if (['ArrowLeft', 'ArrowRight', 'ArrowUp', ' '].includes(e.key)) e.preventDefault();
    if (e.key === 'ArrowLeft' || e.key.toLowerCase() === 'a') left = true;
    if (e.key === 'ArrowRight' || e.key.toLowerCase() === 'd') right = true;
    if (e.key === 'ArrowUp' || e.key.toLowerCase() === 'w' || e.key === ' ') jump(player);
  });

  document.addEventListener('keyup', e => {
    if (e.key === 'ArrowLeft' || e.key.toLowerCase() === 'a') left = false;
    if (e.key === 'ArrowRight' || e.key.toLowerCase() === 'd') right = false;
  });

  function hold(id, dir) {
    const el = document.getElementById(id);
    const setMoving = val => { if (dir === 'left') left = val; else right = val; };
    el.addEventListener('pointerdown', e => { e.preventDefault(); el.setPointerCapture(e.pointerId); setMoving(true); });
    ['pointerup', 'pointercancel', 'lostpointercapture'].forEach(ev => el.addEventListener(ev, () => setMoving(false)));
  }

  hold('left', 'left');
  hold('right', 'right');
  document.getElementById('jump').addEventListener('pointerdown', e => { e.preventDefault(); jump(player); });

  ['grass', 'dirt', 'stone', 'wood'].forEach(id => {
    document.getElementById(id).onclick = e => {
      selected = id;
      ['grass', 'dirt', 'stone', 'wood'].forEach(b => document.getElementById(b).classList.remove('active'));
      e.target.classList.add('active');
    };
  });

  const modeBtn = document.getElementById('modeBtn');
  modeBtn.onclick = () => {
    buildMode = !buildMode;
    modeBtn.textContent = buildMode ? 'Режим: Ставить блок' : 'Режим: Удар / Ломать';
  };

  document.getElementById('reset').onclick = makeWorld;

  function screenToWorld(e) {
    const r = c.getBoundingClientRect();
    return {
      x: (e.clientX - r.left) * c.width / r.width + cam,
      y: (e.clientY - r.top) * c.height / r.height
    };
  }

  c.addEventListener('contextmenu', e => e.preventDefault());
  c.addEventListener('pointerdown', e => {
    const p = screenToWorld(e);

    // 1. Удар по животному или монстру
    if (e.button !== 2 && !buildMode) {
      for (let i = entities.length - 1; i >= 0; i--) {
        const ent = entities[i];
        const dist = Math.hypot((ent.x + ent.w / 2) - (player.x + player.w / 2), (ent.y + ent.h / 2) - (player.y + player.h / 2));
        if (p.x >= ent.x - 15 && p.x <= ent.x + ent.w + 15 && p.y >= ent.y - 15 && p.y <= ent.y + ent.h + 15 && dist < 160) {
          ent.hp -= 15;
          ent.vy = -5.5;
          ent.vx = (ent.x > player.x ? 7 : -7);
          if (ent.hp <= 0) {
            if (ent.type === 'animal') player.hp = Math.min(player.maxHp, player.hp + 20); // Лечение за еду
            entities.splice(i, 1);
          }
          return;
        }
      }
    }

    // 2. Блоки
    const x = Math.floor(p.x / S), y = Math.floor(p.y / S);
    if (x < 0 || x >= COLS || y < 0 || y >= ROWS) return;

    if (e.button === 2 || buildMode) {
      if (world[x][y] === null && !(x * S < player.x + player.w && x * S + S > player.x && y * S < player.y + player.h && y * S + S > player.y)) {
        world[x][y] = selected;
      }
    } else {
      if (world[x][y] !== null) world[x][y] = null;
    }
  });

  function applyPhysics(obj) {
    obj.x += obj.vx;
    if (obj.vx < 0 && (solidAt(obj.x, obj.y + 4) || solidAt(obj.x, obj.y + obj.h - 4))) {
      obj.x = Math.floor(obj.x / S + 1) * S;
      if (obj !== player) jump(obj);
    }
    if (obj.vx > 0 && (solidAt(obj.x + obj.w, obj.y + 4) || solidAt(obj.x + obj.w, obj.y + obj.h - 4))) {
      obj.x = Math.floor((obj.x + obj.w) / S) * S - obj.w;
      if (obj !== player) jump(obj);
    }

    obj.vy = Math.min(obj.vy + 0.45, 12);
    obj.y += obj.vy;
    obj.onGround = false;

    if (obj.vy < 0 && (solidAt(obj.x + 3, obj.y) || solidAt(obj.x + obj.w - 3, obj.y))) {
      obj.y = Math.floor(obj.y / S + 1) * S;
      obj.vy = 0;
    }
    if (obj.vy >= 0 && (solidAt(obj.x + 3, obj.y + obj.h) || solidAt(obj.x + obj.w - 3, obj.y + obj.h))) {
      obj.y = Math.floor((obj.y + obj.h) / S) * S - obj.h;
      obj.vy = 0;
      obj.onGround = true;
    }
  }

  function update() {
    player.vx = (right ? 3.2 : 0) - (left ? 3.2 : 0);
    applyPhysics(player);
    player.x = Math.max(0, Math.min(COLS * S - player.w, player.x));
    if (player.invuln > 0) player.invuln--;
    if (player.y > ROWS * S || player.hp <= 0) makeWorld();

    entities.forEach(ent => {
      if (ent.type === 'animal') {
        ent.timer--;
        if (ent.timer <= 0) {
          ent.dir = Math.floor(Math.random() * 3) - 1;
          ent.timer = 60 + Math.random() * 80;
        }
        ent.vx = ent.dir * 1.1;
      } else if (ent.type === 'monster') {
        const distX = player.x - ent.x;
        if (Math.abs(distX) < 320) {
          ent.vx = distX > 0 ? 2.0 : -2.0;
        } else {
          ent.vx = 0;
        }

        if (player.invuln === 0 &&
            player.x < ent.x + ent.w && player.x + player.w > ent.x &&
            player.y < ent.y + ent.h && player.y + player.h > ent.y) {
          player.hp -= 15;
          player.invuln = 50;
          player.vy = -5;
          player.vx = player.x < ent.x ? -6 : 6;
        }
      }

      applyPhysics(ent);
      ent.x = Math.max(0, Math.min(COLS * S - ent.w, ent.x));
    });

    cam = Math.max(0, Math.min(COLS * S - c.width, player.x - c.width / 2));
  }

  function draw() {
    ctx.clearRect(0, 0, c.width, c.height);

    const sky = ctx.createLinearGradient(0, 0, 0, c.height);
    sky.addColorStop(0, '#70c5ff');
    sky.addColorStop(1, '#d9f4ff');
    ctx.fillStyle = sky;
    ctx.fillRect(0, 0, c.width, c.height);

    for (let x = 0; x < COLS; x++) {
      for (let y = 0; y < ROWS; y++) {
        const b = world[x][y];
        if (!b) continue;
        const sx = x * S - cam, sy = y * S;
        
