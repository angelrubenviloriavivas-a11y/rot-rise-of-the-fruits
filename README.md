<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>ROT – Rise of the Fruits (1v1 En Vivo)</title>
<style>
  :root {
    --line-red: #b93b3b;
    --verde: #2e7d32;
    --madura: #d97706;
    --podrida: #6b21a8;
    --stone-dark: #16191d;
    --stone-mid: #25292f;
    --stone-light: #353b44;
    --rad-green: #4ade80;
    --rad-amber: #f59e0b;
    --rad-purple: #a855f7;
  }

  * { box-sizing: border-box; font-family: 'Segoe UI', Tahoma, sans-serif; }

  body {
    margin: 0;
    background:
      radial-gradient(circle at 50% 15%, #1d2229 0%, #0b0d10 78%),
      #090a0c;
    color: #f4f4f5;
    display: flex;
    flex-direction: column;
    align-items: center;
    min-height: 100vh;
    padding: 6px;
    overflow-x: hidden;
  }

  header, #lobby-bar, #controls-panel, #board {
    width: 100%;
    max-width: 980px;
  }

  header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    background: #27272a;
    padding: 8px 12px;
    border-radius: 10px;
    margin-bottom: 6px;
    border: 1px solid #3f3f46;
    gap: 6px;
    flex-wrap: wrap;
  }

  header h1 {
    margin: 0;
    font-size: 1.05rem;
    letter-spacing: 1px;
    color: #facc15;
  }

  .hud-right {
    display: flex;
    align-items: center;
    gap: 8px;
    flex-wrap: wrap;
  }

  #timer-badge {
    background: #18181b;
    border: 1.5px solid #facc15;
    color: #fde047;
    padding: 3px 9px;
    border-radius: 999px;
    font-size: 0.82rem;
    font-weight: 800;
  }

  #deck-counter {
    background: #18181b;
    border: 1.5px solid rgba(74, 222, 128, 0.55);
    color: #86efac;
    padding: 3px 9px;
    border-radius: 999px;
    font-size: 0.8rem;
    font-weight: 800;
  }

  #timer-badge.urgent {
    border-color: #ef4444;
    color: #fca5a5;
    background: #450a0a;
    animation: pulseUrgent 0.6s infinite alternate;
  }

  @keyframes pulseUrgent {
    from { transform: scale(1); }
    to { transform: scale(1.06); }
  }

  #lobby-bar {
    display: flex;
    justify-content: space-between;
    align-items: center;
    background: #27272a;
    padding: 7px 12px;
    border-radius: 10px;
    margin-bottom: 6px;
    border: 1px solid #3f3f46;
    gap: 6px;
    flex-wrap: wrap;
    font-size: 0.82rem;
  }

  .role-controls {
    display: flex;
    align-items: center;
    gap: 5px;
    flex-wrap: wrap;
  }

  input {
    background: #18181b;
    color: #fff;
    border: 1px solid #52525b;
    border-radius: 6px;
    padding: 5px 8px;
    width: 108px;
    font-size: 0.8rem;
  }

  .btn {
    background: #dc2626;
    color: #fff;
    border: none;
    padding: 6px 10px;
    border-radius: 6px;
    font-weight: bold;
    cursor: pointer;
    font-size: 0.78rem;
    transition: transform 0.12s ease, background 0.15s ease;
  }
  .btn:hover { background: #b91c1c; }
  .btn:active:not(:disabled) { transform: scale(0.96); }
  .btn:disabled { background: #52525b; cursor: not-allowed; opacity: 0.65; }
  .btn-secondary { background: #2563eb; }
  .btn-draw { background: #16a34a; }
  .btn-role { background: #3f3f46; border: 1px solid #71717a; }
  .btn-role.active { background: #eab308; color: #18181b; border-color: #fef08a; }

  #status-bar {
    font-size: 0.85rem;
    font-weight: 700;
    color: #a7f3d0;
  }

  /* Mesa de Laboratorio 2.5D de Piedra/Concreto Envejecido del Dr. Rotnner */
  #board {
    position: relative;
    background:
      radial-gradient(circle at 50% 28%, rgba(74, 222, 128, 0.05) 0%, transparent 48%),
      radial-gradient(circle at 20% 80%, rgba(245, 158, 11, 0.05) 0%, transparent 45%),
      repeating-linear-gradient(
        -32deg,
        rgba(255, 255, 255, 0.015) 0px,
        rgba(255, 255, 255, 0.015) 2px,
        transparent 2px,
        transparent 9px
      ),
      linear-gradient(180deg, #2d3239 0%, #1e2227 55%, #15181c 100%);
    color: #e4e4e7;
    border: 2px solid #4b525c;
    border-radius: 16px;
    padding: 12px 14px 16px;
    transform: perspective(1150px) rotateX(6deg);
    transform-style: preserve-3d;
    box-shadow:
      0 4px 0 #16181c,
      0 8px 0 #101215,
      0 12px 0 #0b0c0e,
      0 24px 42px rgba(0, 0, 0, 0.85),
      inset 0 2px 2px rgba(255, 255, 255, 0.12),
      inset 0 -4px 10px rgba(0, 0, 0, 0.75);
    overflow: hidden;
  }

  #board::before {
    content: "";
    position: absolute;
    inset: 6px;
    border-radius: 11px;
    border: 1px dashed rgba(161, 161, 170, 0.22);
    pointer-events: none;
    z-index: 2;
  }

  .lab-pipe {
    position: absolute;
    top: 9%;
    bottom: 9%;
    width: 9px;
    background: linear-gradient(90deg, #171514 0%, #44372f 48%, #1d1917 100%);
    border: 1px solid #0c0b0b;
    border-radius: 6px;
    box-shadow: 0 4px 10px rgba(0, 0, 0, 0.75);
    pointer-events: none;
    z-index: 4;
  }
  .lab-pipe.left-pipe { left: 2px; }
  .lab-pipe.right-pipe { right: 2px; }

  .lab-pipe::after {
    content: "";
    position: absolute;
    left: 2px;
    right: 2px;
    top: 14%;
    bottom: 14%;
    border-radius: 4px;
    background: linear-gradient(180deg, #22c55e, #a3e635, #15803d);
    box-shadow: 0 0 8px rgba(74, 222, 128, 0.65);
    opacity: 0.82;
  }

  #lab-canvas {
    position: absolute;
    inset: 0;
    width: 100%;
    height: 100%;
    pointer-events: none;
    z-index: 20;
  }

  #fx-layer {
    position: absolute;
    inset: 0;
    pointer-events: none;
    z-index: 30;
  }

  .field-label {
    position: relative;
    z-index: 5;
    font-size: 0.68rem;
    font-weight: 800;
    letter-spacing: 0.6px;
    text-transform: uppercase;
    color: #cbd5e1;
    display: flex;
    justify-content: space-between;
    align-items: center;
    gap: 6px;
    flex-wrap: wrap;
    padding: 2px 6px;
  }

  .arena-split {
    position: relative;
    z-index: 5;
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 6px;
    padding: 5px 6px;
    border-radius: 10px;
    background: rgba(10, 12, 15, 0.45);
    box-shadow: inset 0 2px 8px rgba(0, 0, 0, 0.65);
  }

  .player-field {
    flex: 1;
    display: flex;
    flex-direction: column;
    gap: 4px;
  }

  .activators-col {
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 4px;
    background: rgba(15, 17, 21, 0.72);
    border: 1.5px dashed #52525b;
    border-radius: 8px;
    padding: 4px;
    min-width: 62px;
    box-shadow: inset 0 2px 6px rgba(0, 0, 0, 0.7);
  }

  .act-header {
    font-size: 0.55rem;
    font-weight: 900;
    color: #d4d4d8;
    text-transform: uppercase;
    text-align: center;
  }

  .act-slot {
    width: 54px;
    height: 54px;
    border-radius: 6px;
    border: 1.5px dashed #6b7280;
    background: rgba(24, 27, 32, 0.88);
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    cursor: pointer;
    font-size: 0.54rem;
    font-weight: 800;
    text-align: center;
    padding: 2px;
    color: #d1d5db;
    box-shadow: 0 2px 0 #0b0c0e, inset 0 1px 4px rgba(0, 0, 0, 0.8);
    transition: transform 0.15s ease, box-shadow 0.2s ease;
  }

  .act-slot.highlight {
    background: rgba(250, 204, 21, 0.22);
    color: #fef08a;
    border: 2px solid #facc15;
    box-shadow: 0 0 10px rgba(234, 179, 8, 0.75);
  }

  .act-slot.filled-own {
    background: #14161a;
    color: #fde047;
    border: 2px solid #eab308;
  }

  .act-slot.filled-enemy {
    background: #27272a;
    color: #f4f4f5;
    border: 2px solid #71717a;
    cursor: default;
  }

  .row {
    display: flex;
    justify-content: center;
    gap: 3px;
    flex-wrap: nowrap;
  }

  .slot {
    position: relative;
    width: 48px;
    height: 56px;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    cursor: pointer;
  }

  @media (min-width: 640px) {
    .slot { width: 68px; height: 72px; }
    .row { gap: 6px; }
    .act-slot { width: 68px; height: 64px; font-size: 0.62rem; }
  }

  .slot::before, .slot::after {
    content: "";
    position: absolute;
    background: linear-gradient(155deg, #2d3239 0%, #1b1e23 70%, #131518 100%);
    border: 1.5px solid #464d57;
    box-shadow: 0 2px 0 #0b0c0e, inset 0 1px 1px rgba(255, 255, 255, 0.08);
    z-index: 0;
    transition: box-shadow 0.2s ease, border-color 0.2s ease, background 0.2s ease;
  }
  .slot::before { width: 34px; height: 52px; border-radius: 5px; }
  .slot::after { width: 46px; height: 34px; border-radius: 5px; }

  @media (min-width: 640px) {
    .slot::before { width: 44px; height: 68px; }
    .slot::after { width: 64px; height: 44px; }
  }

  .slot.path-active::before, .slot.path-active::after {
    border-color: #4ade80;
    box-shadow: 0 0 9px rgba(74, 222, 128, 0.55);
  }

  .slot.highlight::before, .slot.highlight::after {
    background: rgba(250, 204, 21, 0.22);
    border-color: #facc15;
    box-shadow: 0 0 11px rgba(234, 179, 8, 0.8);
  }

  .slot.targetable::before, .slot.targetable::after {
    background: rgba(239, 68, 68, 0.25);
    border-color: #ef4444;
    box-shadow: 0 0 12px rgba(220, 38, 38, 0.85);
  }

  .slot.summon-flash::before, .slot.summon-flash::after {
    border-color: #facc15;
    box-shadow: 0 0 18px rgba(250, 204, 21, 0.95), inset 0 0 10px rgba(250, 204, 21, 0.6);
  }

  .slot.hit-flash::before, .slot.hit-flash::after {
    border-color: #ef4444;
    background: rgba(239, 68, 68, 0.35);
    box-shadow: 0 0 20px rgba(239, 68, 68, 0.95);
  }

  .slot-content {
    position: relative;
    z-index: 6;
    text-align: center;
    pointer-events: none;
  }

  .slot-title {
    font-size: 0.48rem;
    font-weight: 800;
    letter-spacing: 0.02em;
    color: #f3f4f6;
    background: rgba(11, 13, 16, 0.85);
    border: 1px solid rgba(255, 255, 255, 0.08);
    padding: 1px 3px;
    border-radius: 3px;
    margin-bottom: 1px;
  }

  @media (min-width: 640px) {
    .slot-title { font-size: 0.58rem; padding: 1px 4px; }
  }

  .center-divider {
    position: relative;
    z-index: 5;
    display: flex;
    align-items: center;
    justify-content: center;
    gap: 8px;
    margin: 7px 0;
    padding: 3px 0;
  }
  .center-divider::before {
    content: "";
    position: absolute;
    left: 6px;
    right: 6px;
    height: 5px;
    border-radius: 999px;
    background: linear-gradient(90deg, rgba(74, 222, 128, 0.12), rgba(74, 222, 128, 0.55), rgba(74, 222, 128, 0.12));
    box-shadow: 0 0 10px rgba(74, 222, 128, 0.25);
    z-index: 0;
  }

  .sandia-zone {
    position: relative;
    z-index: 2;
    border-radius: 8px;
    padding: 5px 14px;
    text-align: center;
    background: linear-gradient(180deg, #16261d 0%, #0e1812 100%);
    border: 1.5px solid #22c55e;
    box-shadow: 0 3px 8px rgba(0, 0, 0, 0.8), 0 0 12px rgba(34, 197, 94, 0.22);
    cursor: pointer;
    transition: transform 0.2s ease, box-shadow 0.2s ease;
  }
  .sandia-zone.highlight {
    background: #14532d;
    border-color: #86efac;
    box-shadow: 0 0 16px #22c55e;
  }
  .sandia-zone.occupied-sandia {
    background: #1e293b;
    border-color: #ef4444;
  }

  .board-card {
    width: 32px;
    height: 44px;
    border-radius: 4px;
    border: 1.5px solid #f4f4f5;
    display: flex;
    flex-direction: column;
    justify-content: space-between;
    align-items: center;
    color: #fff;
    font-size: 0.42rem;
    font-weight: bold;
    padding: 1px;
    background-size: cover;
    background-position: center;
    box-shadow: 0 4px 10px rgba(0, 0, 0, 0.65);
  }

  @media (min-width: 640px) {
    .board-card { width: 42px; height: 56px; font-size: 0.5rem; }
  }

  .board-card.invoked-anim {
    animation: summonPop 0.52s cubic-bezier(0.22, 1.35, 0.36, 1) forwards;
  }

  .board-card.state-verde:not(.invoked-anim) {
    animation: stateBounce 1.1s ease-in-out infinite;
  }
  .board-card.state-madura:not(.invoked-anim) {
    animation: statePulse 2.1s ease-in-out infinite;
    box-shadow: 0 0 10px rgba(245, 158, 11, 0.55);
  }
  .board-card.state-podrida:not(.invoked-anim) {
    animation: stateJitter 0.42s linear infinite;
    box-shadow: 0 0 11px rgba(168, 85, 247, 0.65);
  }

  @keyframes stateBounce {
    0%, 100% { transform: translateY(0px) scale(1); }
    50% { transform: translateY(-2.5px) scale(1.04, 0.97); }
  }
  @keyframes statePulse {
    0%, 100% { transform: scale(1); }
    50% { transform: scale(1.045); }
  }
  @keyframes stateJitter {
    0%, 100% { transform: rotate(0deg); }
    25% { transform: rotate(-2deg); }
    75% { transform: rotate(2deg); }
  }

  @keyframes summonPop {
    0% {
      transform: scale(0.2) translateY(10px) rotate(-8deg);
      filter: brightness(2.2) drop-shadow(0 0 12px #facc15);
      opacity: 0.2;
    }
    65% {
      transform: scale(1.18) translateY(-3px) rotate(2deg);
      filter: brightness(1.4) drop-shadow(0 0 10px #fde047);
      opacity: 1;
    }
    100% {
      transform: scale(1) translateY(0) rotate(0deg);
      filter: brightness(1);
      opacity: 1;
    }
  }

  .fx-ring {
    position: absolute;
    width: 44px;
    height: 44px;
    margin-left: -22px;
    margin-top: -22px;
    border-radius: 50%;
    border: 3px solid #facc15;
    box-shadow: 0 0 14px rgba(250, 204, 21, 0.9);
    animation: ringExpand 0.55s ease-out forwards;
  }

  .fx-ring.hit {
    border-color: #ef4444;
    box-shadow: 0 0 18px rgba(239, 68, 68, 0.95);
  }

  @keyframes ringExpand {
    0% { transform: scale(0.35); opacity: 1; }
    100% { transform: scale(1.85); opacity: 0; }
  }

  .fx-warp-card {
    position: absolute;
    width: 44px;
    height: 58px;
    margin-left: -22px;
    margin-top: -29px;
    border-radius: 6px;
    border: 2px solid #fde047;
    background-size: cover;
    background-position: center;
    display: flex;
    flex-direction: column;
    justify-content: flex-end;
    align-items: center;
    padding: 2px;
    color: #fff;
    font-size: 0.5rem;
    font-weight: 900;
    box-shadow: 0 0 18px rgba(250, 204, 21, 0.95);
    transition: left 0.42s cubic-bezier(0.2, 0.9, 0.3, 1.15), top 0.42s cubic-bezier(0.2, 0.9, 0.3, 1.15), transform 0.42s ease, opacity 0.42s ease;
  }

  .fx-warp-card.teleporting {
    transform: scale(1.28) rotate(8deg);
    filter: brightness(1.6) drop-shadow(0 0 14px #38bdf8);
  }

  .fx-warp-card.strike-done {
    transform: scale(0.75);
    opacity: 0;
  }

  .state-verde { background-color: var(--verde); }
  .state-madura { background-color: var(--madura); }
  .state-podrida { background-color: var(--podrida); }
  .state-especial { background: linear-gradient(135deg, #1e293b, #0f172a); border-color: #facc15; }

  .card-tag {
    background: rgba(0,0,0,0.78);
    padding: 1px 2px;
    border-radius: 2px;
    width: 100%;
    text-align: center;
    text-transform: uppercase;
    overflow: hidden;
    text-overflow: ellipsis;
    white-space: nowrap;
  }

  #controls-panel {
    background: #27272a;
    border: 1px solid #3f3f46;
    border-radius: 10px;
    padding: 8px 10px;
    margin-top: 6px;
    display: flex;
    flex-direction: column;
    gap: 8px;
  }

  .actions-row {
    display: flex;
    justify-content: space-between;
    align-items: center;
    flex-wrap: wrap;
    gap: 6px;
  }

  #hand {
    display: flex;
    gap: 7px;
    overflow-x: auto;
    padding: 4px 2px;
    min-height: 104px;
  }

  .hand-card {
    min-width: 74px;
    height: 98px;
    border-radius: 8px;
    border: 2px solid #71717a;
    padding: 4px;
    display: flex;
    flex-direction: column;
    justify-content: space-between;
    align-items: center;
    cursor: pointer;
    color: #fff;
    font-size: 0.62rem;
    font-weight: bold;
    background-size: cover;
    background-position: center;
    transition: transform 0.16s ease, box-shadow 0.16s ease, border-color 0.16s ease;
  }

  .hand-card:hover {
    transform: translateY(-3px);
  }

  .hand-card.selected {
    border: 3px solid #facc15;
    transform: translateY(-6px);
    box-shadow: 0 6px 14px rgba(250, 204, 21, 0.35);
  }

  #effect-modal {
    display: none;
    background: #18181b;
    border: 2px solid #facc15;
    border-radius: 8px;
    padding: 8px;
    gap: 6px;
    flex-direction: column;
  }

  #effect-modal.open {
    display: flex;
  }

  .effect-options {
    display: flex;
    flex-wrap: wrap;
    gap: 5px;
  }

  #log {
    font-size: 0.78rem;
    color: #e4e4e7;
    background: #18181b;
    padding: 7px 10px;
    border-radius: 6px;
    border-left: 3px solid #facc15;
  }
</style>
</head>
<body>

<header>
  <h1>ROT – 1v1 EN VIVO</h1>
  <div id="status-bar">Conectando sala...</div>
  <div class="hud-right">
    <div id="timer-badge">⏱ 20s</div>
    <div id="deck-counter">Mazo: 0</div>
  </div>
</header>

<div id="lobby-bar">
  <div class="role-controls">
    <span>Sala:</span>
    <input type="text" id="room-input" value="sala-rot-1">
    <button class="btn btn-secondary" id="join-room-btn">Entrar</button>
  </div>
  <div class="role-controls">
    <button class="btn btn-role active" id="role-p1-btn">Soy Jugador 1</button>
    <button class="btn btn-role" id="role-p2-btn">Soy Jugador 2</button>
    <button class="btn" id="reset-game-btn">Nueva Partida</button>
  </div>
</div>

<div id="board">
  <div class="lab-pipe left-pipe"></div>
  <div class="lab-pipe right-pipe"></div>
  <canvas id="lab-canvas"></canvas>
  <div id="fx-layer"></div>

  <div class="field-label">
    <span id="top-field-title">RIVAL (J2)</span>
    <span id="top-count">Campo: 0/15 • Mano: 0</span>
  </div>

  <div class="arena-split">
    <div class="player-field" id="top-field"></div>
    <div class="activators-col" id="top-activators"></div>
  </div>

  <div class="center-divider">
    <div class="sandia-zone" id="sandia-slot">
      <strong style="color:#4ade80; font-size:0.78rem;">🍉 META: SANDÍA 🍉</strong>
      <div id="sandia-status" style="font-size:0.66rem; color:#d1d5db;">Conecta 4 escalones hasta arriba</div>
    </div>
  </div>

  <div class="arena-split">
    <div class="player-field" id="bottom-field"></div>
    <div class="activators-col" id="bottom-activators"></div>
  </div>

  <div class="field-label">
    <span id="bottom-field-title">TU CAMPO (J1)</span>
    <span id="bottom-count">Campo: 0/15 • Mano: 0</span>
  </div>
</div>

<div id="controls-panel">
  <div class="actions-row">
    <div style="font-size:0.72rem; color:#d4d4d8;">
      20s/turno • Invocación y teletransporte de ataque • Más frutas en campo gana si se agota
    </div>
    <div style="display:flex; gap:5px; flex-wrap:wrap;">
      <button class="btn btn-secondary" id="attack-btn">Ataque (0/1)</button>
      <button class="btn" id="end-turn-btn">Terminar Turno</button>
    </div>
  </div>

  <div id="effect-modal">
    <div id="effect-title" style="font-size:0.78rem; font-weight:bold; color:#fde047;"></div>
    <div class="effect-options" id="effect-options"></div>
  </div>

  <div id="hand"></div>
  <div id="log">Elige tu rol (Jugador 1 o Jugador 2) y toca Nueva Partida.</div>
</div>

<script type="module">
  import { initializeApp } from "https://www.gstatic.com/firebasejs/10.12.2/firebase-app.js";
  import { getDatabase, ref, set, onValue } from "https://www.gstatic.com/firebasejs/10.12.2/firebase-database.js";

  const firebaseConfig = {
    apiKey: "AIzaSyBG8p70MQOzflBxNEovyhcPfW5Dw4tG05k",
    authDomain: "rot-juego.firebaseapp.com",
    databaseURL: "https://rot-juego-default-rtdb.firebaseio.com",
    projectId: "rot-juego",
    storageBucket: "rot-juego.firebasestorage.app",
    messagingSenderId: "589862192662",
    appId: "1:589862192662:web:c2a534a6efc1546c7a9737",
    measurementId: "G-TG93G0FSTH"
  };

  const app = initializeApp(firebaseConfig);
  const db = getDatabase(app);

  const TURN_SECONDS = 20;

  const ROW_1_BASE = ['pera', 'cereza', 'fresa', 'uva', 'kiwi', 'durazno'];
  const ROW_2 = ['banana', 'naranja', 'manzana', 'papaya', 'limon'];
  const ROW_3 = ['pina', 'coco', 'mango'];
  const ROW_4 = ['guayaba'];
  const FRUITS = [...ROW_1_BASE, ...ROW_2, ...ROW_3, ...ROW_4];
  const STATES = ['verde', 'madura', 'podrida'];
  const SPECIAL_TYPES = ['gusano', 'semilla', 'batido'];

  const VERTICAL_LANES = [
    { label: 'Carril 1 (Pera → Banana → Piña → Guayaba)', fruits: ['pera', 'banana', 'pina', 'guayaba'] },
    { label: 'Carril 2 (Cereza → Banana/Naranja → Piña/Coco → Guayaba)', fruits: ['cereza', 'banana', 'naranja', 'pina', 'coco', 'guayaba'] },
    { label: 'Carril 3 (Fresa → Naranja/Manzana → Coco → Guayaba)', fruits: ['fresa', 'naranja', 'manzana', 'coco', 'guayaba'] },
    { label: 'Carril 4 (Uva → Manzana/Papaya → Coco/Mango → Guayaba)', fruits: ['uva', 'manzana', 'papaya', 'coco', 'mango', 'guayaba'] },
    { label: 'Carril 5 (Kiwi → Papaya/Limón → Mango → Guayaba)', fruits: ['kiwi', 'papaya', 'limon', 'mango', 'guayaba'] },
    { label: 'Carril 6 (Durazno → Limón → Mango → Guayaba)', fruits: ['durazno', 'limon', 'mango', 'guayaba'] }
  ];

  const PREREQUISITES = {
    pera: [], cereza: [], fresa: [], uva: [], kiwi: [], durazno: [],
    banana: ['pera', 'cereza'],
    naranja: ['cereza', 'fresa'],
    manzana: ['fresa', 'uva'],
    papaya: ['uva', 'kiwi'],
    limon: ['kiwi', 'durazno'],
    pina: ['banana', 'naranja'],
    coco: ['naranja', 'manzana', 'papaya'],
    mango: ['papaya', 'limon'],
    guayaba: ['pina', 'coco', 'mango']
  };

  const PATH_GRAPH = {
    pera: ['banana'],
    cereza: ['banana', 'naranja'],
    fresa: ['naranja', 'manzana'],
    uva: ['manzana', 'papaya'],
    kiwi: ['papaya', 'limon'],
    durazno: ['limon'],
    banana: ['pina'],
    naranja: ['pina', 'coco'],
    manzana: ['coco'],
    papaya: ['coco', 'mango'],
    limon: ['mango'],
    pina: ['guayaba'],
    coco: ['guayaba'],
    mango: ['guayaba'],
    guayaba: ['sandia']
  };

  let myRole = 'p1';
  let roomId = 'sala-rot-1';
  let gameState = null;
  let selectedHandIndex = null;
  let attackMode = false;
  let activeSemillaSlot = null;
  let activeSemillaFruit = null;
  let activeBatidoSlot = null;
  let unsubscribeRoom = null;
  let timerInterval = null;
  let remainingSeconds = TURN_SECONDS;
  let autoAdvancingTurn = false;
  let pendingSummonKey = null;
  let pendingHitKey = null;

  const labCanvas = document.getElementById('lab-canvas');
  const labCtx = labCanvas ? labCanvas.getContext('2d') : null;
  const canvasParticles = [];
  const ambientSpores = [];

  function initAmbientSpores() {
    ambientSpores.length = 0;
    for (let i = 0; i < 24; i++) {
      ambientSpores.push({
        nx: Math.random(),
        ny: Math.random(),
        r: 1 + Math.random() * 1.8,
        speedY: 0.015 + Math.random() * 0.03,
        drift: Math.random() * Math.PI * 2,
        color: i % 3 === 0 ? 'rgba(74, 222, 128, 0.35)' :
               i % 3 === 1 ? 'rgba(245, 158, 11, 0.25)' :
               'rgba(168, 85, 247, 0.28)'
      });
    }
  }

  function resizeLabCanvas() {
    const boardEl = document.getElementById('board');
    if (!labCanvas || !boardEl) return;
    const rect = boardEl.getBoundingClientRect();
    const dpr = Math.min(window.devicePixelRatio || 1, 2);
    labCanvas.width = Math.max(1, rect.width * dpr);
    labCanvas.height = Math.max(1, rect.height * dpr);
    if (labCtx) labCtx.setTransform(dpr, 0, 0, dpr, 0, 0);
  }

  function spawnCanvasBurst(owner, fruit, variant = 'summon') {
    const boardEl = document.getElementById('board');
    const slotEl = getSlotElement(owner, fruit);
    if (!boardEl || !slotEl) return;
    const pos = getRelativeCenter(slotEl, boardEl);
    const palette = variant === 'hit'
      ? ['#ef4444', '#f97316', '#fde047']
      : ['#4ade80', '#facc15', '#c084fc'];

    for (let i = 0; i < 16; i++) {
      const angle = (Math.PI * 2 * i) / 16 + (Math.random() - 0.5) * 0.35;
      const speed = 1.1 + Math.random() * 2.5;
      canvasParticles.push({
        x: pos.x,
        y: pos.y,
        vx: Math.cos(angle) * speed,
        vy: Math.sin(angle) * speed - 0.9,
        gravity: 0.12,
        r: 1.6 + Math.random() * 2.2,
        color: palette[i % palette.length],
        life: 1,
        decay: 0.025 + Math.random() * 0.015
      });
    }
  }

  function renderLabCanvas(now) {
    const boardEl = document.getElementById('board');
    if (!labCanvas || !labCtx || !boardEl) {
      requestAnimationFrame(renderLabCanvas);
      return;
    }

    const rect = boardEl.getBoundingClientRect();
    labCtx.clearRect(0, 0, rect.width, rect.height);
    const t = now * 0.001;

    for (const sp of ambientSpores) {
      sp.ny -= sp.speedY * 0.016;
      if (sp.ny < 0) sp.ny = 1;
      const px = sp.nx * rect.width + Math.sin(t * 1.4 + sp.drift) * 6;
      const py = sp.ny * rect.height;
      labCtx.fillStyle = sp.color;
      labCtx.beginPath();
      labCtx.arc(px, py, sp.r, 0, Math.PI * 2);
      labCtx.fill();
    }

    if (gameState && gameState.board) {
      for (const owner of ['p1', 'p2']) {
        const field = gameState.board[owner] || {};
        for (const [fruit, placed] of Object.entries(field)) {
          if (!placed) continue;
          const slotEl = getSlotElement(owner, fruit);
          if (!slotEl) continue;
          const pos = getRelativeCenter(slotEl, boardEl);

          let shadowScaleX = 1;
          let shadowAlpha = 0.55;
          if (placed.state === 'verde') {
            const hop = Math.abs(Math.sin(t * 5.7));
            shadowScaleX = 1 - hop * 0.22;
            shadowAlpha = 0.55 - hop * 0.18;
          } else if (placed.state === 'madura') {
            shadowScaleX = 1 + Math.sin(t * 3.0) * 0.08;
            shadowAlpha = 0.62;
          } else if (placed.state === 'podrida') {
            shadowScaleX = 1 + Math.cos(t * 15) * 0.1;
            shadowAlpha = 0.68;
            if (Math.random() < 0.08) {
              canvasParticles.push({
                x: pos.x + (Math.random() - 0.5) * 18,
                y: pos.y,
                vx: (Math.random() - 0.5) * 0.4,
                vy: -0.65 - Math.random() * 0.5,
                gravity: -0.01,
                r: 1.3 + Math.random() * 1.5,
                color: '#c084fc',
                life: 1,
                decay: 0.03
              });
            }
          }

          labCtx.save();
          labCtx.translate(pos.x, pos.y + 18);
          labCtx.scale(shadowScaleX, 0.36);
          const grad = labCtx.createRadialGradient(0, 0, 1, 0, 0, 22);
          grad.addColorStop(0, `rgba(0, 0, 0, ${shadowAlpha})`);
          grad.addColorStop(1, 'rgba(0, 0, 0, 0)');
          labCtx.fillStyle = grad;
          labCtx.beginPath();
          labCtx.arc(0, 0, 22, 0, Math.PI * 2);
          labCtx.fill();
          labCtx.restore();
        }
      }
    }

    for (let i = canvasParticles.length - 1; i >= 0; i--) {
      const p = canvasParticles[i];
      p.x += p.vx;
      p.y += p.vy;
      p.vy += p.gravity;
      p.life -= p.decay;
      if (p.life <= 0) {
        canvasParticles.splice(i, 1);
        continue;
      }
      labCtx.globalAlpha = Math.max(0, p.life);
      labCtx.fillStyle = p.color;
      labCtx.beginPath();
      labCtx.arc(p.x, p.y, p.r, 0, Math.PI * 2);
      labCtx.fill();
    }
    labCtx.globalAlpha = 1;

    requestAnimationFrame(renderLabCanvas);
  }

  initAmbientSpores();
  window.addEventListener('resize', resizeLabCanvas);
  resizeLabCanvas();
  requestAnimationFrame(renderLabCanvas);

  function getCardImagePath(fruit, state, mode) {
    if (fruit === 'sandia') return `img/sandia_${state}.jpg`;
    if (SPECIAL_TYPES.includes(fruit)) return `img/${fruit}.jpg`;
    return `img/${fruit}_${state}_${mode}.jpg`;
  }

  function shuffleArray(arr) {
    for (let i = arr.length - 1; i > 0; i--) {
      const j = Math.floor(Math.random() * (i + 1));
      [arr[i], arr[j]] = [arr[j], arr[i]];
    }
    return arr;
  }

  function buildCoherentDeck() {
    const deck = [];
    for (const fruit of FRUITS) {
      for (const state of STATES) {
        deck.push({ fruit, state });
      }
    }
    for (const state of STATES) {
      deck.push({ fruit: 'sandia', state });
    }
    for (const sp of SPECIAL_TYPES) {
      deck.push({ fruit: sp, state: 'especial' });
      deck.push({ fruit: sp, state: 'especial' });
    }
    return shuffleArray(deck);
  }

  function createInitialGameState() {
    for (let attempt = 0; attempt < 50; attempt++) {
      const deck = buildCoherentDeck();
      const p1Hand = [];
      const p2Hand = [];
      for (let i = 0; i < 6; i++) {
        p1Hand.push(deck.pop());
        p2Hand.push(deck.pop());
      }
      if (p1Hand.some(c => ROW_1_BASE.includes(c.fruit)) && p2Hand.some(c => ROW_1_BASE.includes(c.fruit))) {
        if (deck.length > 0) {
          p1Hand.push(deck.pop());
        }
        return {
          deck,
          hands: { p1: p1Hand, p2: p2Hand },
          board: { p1: {}, p2: {} },
          activators: { p1: [null, null, null], p2: [null, null, null] },
          sandiaCard: null,
          sandiaOwner: null,
          usedFruitAttacks: { p1: {}, p2: {} },
          turn: 'p1',
          turnStartedAt: Date.now(),
          attackedThisTurn: false,
          winner: null,
          lastFx: null,
          lastLog: 'Nueva partida 1v1 (20s/turno, robo automático al iniciar turno). Turno de Jugador 1.'
        };
      }
    }
    return null;
  }

  function normalizeState(raw) {
    const act1 = raw?.activators?.p1 || [null, null, null];
    const act2 = raw?.activators?.p2 || [null, null, null];
    return {
      deck: raw?.deck || [],
      hands: {
        p1: raw?.hands?.p1 || [],
        p2: raw?.hands?.p2 || []
      },
      board: {
        p1: raw?.board?.p1 || {},
        p2: raw?.board?.p2 || {}
      },
      activators: {
        p1: [act1[0] || null, act1[1] || null, act1[2] || null],
        p2: [act2[0] || null, act2[1] || null, act2[2] || null]
      },
      sandiaCard: raw?.sandiaCard || null,
      sandiaOwner: raw?.sandiaOwner || null,
      usedFruitAttacks: {
        p1: raw?.usedFruitAttacks?.p1 || {},
        p2: raw?.usedFruitAttacks?.p2 || {}
      },
      turn: raw?.turn || 'p1',
      turnStartedAt: raw?.turnStartedAt || Date.now(),
      attackedThisTurn: Boolean(raw?.attackedThisTurn),
      winner: raw?.winner || null,
      lastFx: raw?.lastFx || null,
      lastLog: raw?.lastLog || 'Esperando jugada...'
    };
  }

  function getSlotElement(owner, fruit) {
    const containerId = owner === myRole ? 'bottom-field' : 'top-field';
    return document.querySelector(`#${containerId} [data-fruit="${fruit}"]`);
  }

  function getRelativeCenter(el, boardEl) {
    const elRect = el.getBoundingClientRect();
    const bRect = boardEl.getBoundingClientRect();
    return {
      x: elRect.left - bRect.left + elRect.width / 2,
      y: elRect.top - bRect.top + elRect.height / 2
    };
  }

  function playSummonVisual(owner, fruit) {
    pendingSummonKey = `${owner}:${fruit}`;
    const boardEl = document.getElementById('board');
    const fxLayer = document.getElementById('fx-layer');
    const slotEl = getSlotElement(owner, fruit);
    if (!slotEl || !boardEl || !fxLayer) return;

    slotEl.classList.add('summon-flash');
    const pos = getRelativeCenter(slotEl, boardEl);
    const ring = document.createElement('div');
    ring.className = 'fx-ring';
    ring.style.left = `${pos.x}px`;
    ring.style.top = `${pos.y}px`;
    fxLayer.appendChild(ring);
    spawnCanvasBurst(owner, fruit, 'summon');

    setTimeout(() => {
      slotEl.classList.remove('summon-flash');
      ring.remove();
      if (pendingSummonKey === `${owner}:${fruit}`) pendingSummonKey = null;
    }, 580);
  }

  function playTeleportAttackVisual(attackerRole, defenderRole, fruit, attackerState, onImpact) {
    const boardEl = document.getElementById('board');
    const fxLayer = document.getElementById('fx-layer');
    const fromSlot = getSlotElement(attackerRole, fruit) || document.getElementById('bottom-field');
    const toSlot = getSlotElement(defenderRole, fruit);

    if (!toSlot || !boardEl || !fxLayer) {
      if (onImpact) onImpact();
      return;
    }

    const startPos = getRelativeCenter(fromSlot, boardEl);
    const endPos = getRelativeCenter(toSlot, boardEl);

    const warpCard = document.createElement('div');
    warpCard.className = `fx-warp-card state-${attackerState || 'madura'} teleporting`;
    warpCard.style.backgroundImage = `url('${getCardImagePath(fruit, attackerState || 'madura', 'avance')}')`;
    warpCard.style.left = `${startPos.x}px`;
    warpCard.style.top = `${startPos.y}px`;
    warpCard.innerHTML = `<span class="card-tag">${fruit}</span>`;
    fxLayer.appendChild(warpCard);

    requestAnimationFrame(() => {
      requestAnimationFrame(() => {
        warpCard.style.left = `${endPos.x}px`;
        warpCard.style.top = `${endPos.y}px`;
      });
    });

    setTimeout(() => {
      warpCard.classList.remove('teleporting');
      warpCard.classList.add('strike-done');

      const hitRing = document.createElement('div');
      hitRing.className = 'fx-ring hit';
      hitRing.style.left = `${endPos.x}px`;
      hitRing.style.top = `${endPos.y}px`;
      fxLayer.appendChild(hitRing);

      toSlot.classList.add('hit-flash');
      pendingHitKey = `${defenderRole}:${fruit}`;
      spawnCanvasBurst(defenderRole, fruit, 'hit');

      if (onImpact) onImpact();

      setTimeout(() => {
        warpCard.remove();
        hitRing.remove();
        toSlot.classList.remove('hit-flash');
        if (pendingHitKey === `${defenderRole}:${fruit}`) pendingHitKey = null;
      }, 520);
    }, 430);
  }

  function triggerRemoteFxIfNew(prevState, nextState) {
    const fx = nextState?.lastFx;
    if (!fx || !fx.id) return;
    if (prevState?.lastFx?.id === fx.id) return;

    if (fx.type === 'summon') {
      playSummonVisual(fx.owner, fx.fruit);
    } else if (fx.type === 'teleport_attack') {
      playTeleportAttackVisual(fx.attackerRole, fx.defenderRole, fx.fruit, fx.attackerState, null);
    }
  }

  function countFieldFruits(stateObj, owner) {
    const field = stateObj?.board?.[owner] || {};
    return Object.keys(field).filter(fruit => FRUITS.includes(fruit)).length;
  }

  function hasAnyGuayabaAvailable(stateObj) {
    if ((stateObj.board?.p1 && stateObj.board.p1.guayaba) || (stateObj.board?.p2 && stateObj.board.p2.guayaba)) {
      return true;
    }
    if ((stateObj.deck || []).some(c => c.fruit === 'guayaba')) return true;
    if ((stateObj.hands?.p1 || []).some(c => c.fruit === 'guayaba')) return true;
    if ((stateObj.hands?.p2 || []).some(c => c.fruit === 'guayaba')) return true;

    const p1HasSemilla = (stateObj.hands?.p1 || []).some(c => c.fruit === 'semilla') ||
      (stateObj.activators?.p1 || []).some(a => a && a.type === 'semilla');
    const p2HasSemilla = (stateObj.hands?.p2 || []).some(c => c.fruit === 'semilla') ||
      (stateObj.activators?.p2 || []).some(a => a && a.type === 'semilla');

    return p1HasSemilla || p2HasSemilla;
  }

  function playerHasAnyPlayableMove(stateObj, role) {
    const hand = stateObj.hands?.[role] || [];
    const board = stateObj.board?.[role] || {};
    const enemy = role === 'p1' ? 'p2' : 'p1';
    const enemyBoard = stateObj.board?.[enemy] || {};
    const acts = stateObj.activators?.[role] || [null, null, null];

    for (const card of hand) {
      if (SPECIAL_TYPES.includes(card.fruit) && acts.some(a => a === null)) {
        return true;
      }
      if (card.fruit === 'sandia') {
        if (hasPathToSandiaForState(stateObj, role)) return true;
      } else if (FRUITS.includes(card.fruit) && !board[card.fruit]) {
        const reqs = PREREQUISITES[card.fruit] || [];
        if (reqs.length === 0 || reqs.some(r => Boolean(board[r]))) {
          return true;
        }
      }
    }

    for (const act of acts) {
      if (!act) continue;
      if (act.type === 'gusano' && stateObj.sandiaOwner === enemy) return true;
      if (act.type === 'batido' && Object.keys(enemyBoard).length > 0) return true;
      if (act.type === 'semilla') {
        const missing = FRUITS.filter(f => !board[f] &&
          ((PREREQUISITES[f] || []).length === 0 || (PREREQUISITES[f] || []).some(r => Boolean(board[r]))));
        if (missing.length > 0 || (hasPathToSandiaForState(stateObj, role) && stateObj.sandiaOwner !== role)) {
          return true;
        }
      }
    }

    if (!stateObj.attackedThisTurn && stateObj.turn === role) {
      for (const fruit of Object.keys(enemyBoard)) {
        if (stateObj.usedFruitAttacks?.[role]?.[fruit]) continue;
        if (board[fruit] || hand.some(c => c.fruit === fruit)) {
          return true;
        }
      }
    }

    return false;
  }

  function evaluateEndgameIfDeadlocked(stateObj) {
    if (stateObj.winner) return stateObj;

    const deckEmpty = (stateObj.deck || []).length === 0;
    const noGuayabaLeft = !hasAnyGuayabaAvailable(stateObj);
    const p1CanAct = playerHasAnyPlayableMove(stateObj, 'p1');
    const p2CanAct = playerHasAnyPlayableMove(stateObj, 'p2');

    const outOfCardsDeadlock = deckEmpty && !p1CanAct && !p2CanAct;
    const guayabaDeadlock = noGuayabaLeft && !stateObj.sandiaOwner;

    if (!outOfCardsDeadlock && !guayabaDeadlock) {
      return stateObj;
    }

    const p1Count = countFieldFruits(stateObj, 'p1');
    const p2Count = countFieldFruits(stateObj, 'p2');
    const reason = guayabaDeadlock
      ? 'Ya no hay guayabas disponibles para llegar a la Sandía'
      : 'Se agotó el mazo sin más jugadas';

    if (p1Count > p2Count) {
      stateObj.winner = 'p1';
      stateObj.lastLog = `🏁 ${reason}. ¡GANA JUGADOR 1 por mayor campo (${p1Count} vs ${p2Count} frutas)!`;
    } else if (p2Count > p1Count) {
      stateObj.winner = 'p2';
      stateObj.lastLog = `🏁 ${reason}. ¡GANA JUGADOR 2 por mayor campo (${p2Count} vs ${p1Count} frutas)!`;
    } else {
      stateObj.winner = 'draw';
      stateObj.lastLog = `🤝 ${reason}. ¡EMPATE! Ambos tienen ${p1Count} fruta(s) en su campo.`;
    }

    return stateObj;
  }

  async function saveGameState(nextState) {
    const evaluated = evaluateEndgameIfDeadlocked(nextState);
    await set(ref(db, `rooms/${roomId}`), evaluated);
  }

  function connectToRoom() {
    roomId = (document.getElementById('room-input').value || 'sala-rot-1').trim();
    if (unsubscribeRoom) unsubscribeRoom();
    const roomRef = ref(db, `rooms/${roomId}`);
    unsubscribeRoom = onValue(roomRef, async (snapshot) => {
      const val = snapshot.val();
      if (!val) {
        const fresh = createInitialGameState();
        await saveGameState(fresh);
        return;
      }
      const prevState = gameState;
      const nextNormalized = normalizeState(val);
      gameState = nextNormalized;
      autoAdvancingTurn = false;
      if (gameState.turn !== myRole) {
        selectedHandIndex = null;
        attackMode = false;
        activeSemillaSlot = null;
        activeSemillaFruit = null;
        activeBatidoSlot = null;
      }
      syncTimerState();
      renderAll();
      triggerRemoteFxIfNew(prevState, nextNormalized);
    });
  }

  function getRemainingSeconds() {
    if (!gameState || gameState.winner) return TURN_SECONDS;
    const elapsed = Math.floor((Date.now() - (gameState.turnStartedAt || Date.now())) / 1000);
    return Math.max(0, TURN_SECONDS - elapsed);
  }

  function canStillPlayInTurn() {
    if (!gameState || gameState.winner || gameState.turn !== myRole) return false;
    return getRemainingSeconds() > 0;
  }

  function syncTimerState() {
    remainingSeconds = getRemainingSeconds();
    if (timerInterval) clearInterval(timerInterval);

    timerInterval = setInterval(async () => {
      if (!gameState || gameState.winner) {
        remainingSeconds = TURN_SECONDS;
        renderTimerBadge();
        return;
      }
      remainingSeconds = getRemainingSeconds();
      renderTimerBadge();

      if (remainingSeconds <= 0 && gameState.turn === myRole && !autoAdvancingTurn) {
        autoAdvancingTurn = true;
        selectedHandIndex = null;
        attackMode = false;
        activeSemillaSlot = null;
        activeSemillaFruit = null;
        activeBatidoSlot = null;
        await handleEndTurn(true);
      }
    }, 250);
  }

  function renderTimerBadge() {
    const badge = document.getElementById('timer-badge');
    if (!gameState || gameState.winner) {
      badge.textContent = '⏱ 20s';
      badge.classList.remove('urgent');
      return;
    }
    badge.textContent = `⏱ ${remainingSeconds}s`;
    badge.classList.toggle('urgent', remainingSeconds <= 5 && gameState.turn === myRole);
  }

  function canPlaceFruitOnBoard(owner, fruit) {
    if (fruit === 'sandia') return hasPathToSandia(owner);
    const reqs = PREREQUISITES[fruit] || [];
    if (reqs.length === 0) return true;
    return reqs.some(reqFruit => Boolean(gameState.board[owner][reqFruit]));
  }

  function getOccupiedStatesForFruit(fruit) {
    const used = new Set();
    if (gameState.board.p1?.[fruit]?.state) used.add(gameState.board.p1[fruit].state);
    if (gameState.board.p2?.[fruit]?.state) used.add(gameState.board.p2[fruit].state);
    if (fruit === 'sandia' && gameState.sandiaCard?.state) {
      used.add(gameState.sandiaCard.state);
    }
    return used;
  }

  function getAvailableStatesForFruit(fruit) {
    const used = getOccupiedStatesForFruit(fruit);
    return STATES.filter(st => !used.has(st));
  }

  function getWinningPathFruitsForState(stateObj, owner) {
    const occupied = stateObj?.board?.[owner] || {};
    let bestPath = [];
    function dfs(currentFruit, visited) {
      if (!occupied[currentFruit]) return;
      const nextNodes = PATH_GRAPH[currentFruit] || [];
      if (nextNodes.includes('sandia') && visited.length > bestPath.length) {
        bestPath = [...visited];
      }
      for (const next of nextNodes) {
        if (next !== 'sandia' && occupied[next] && !visited.includes(next)) {
          dfs(next, [...visited, next]);
        }
      }
    }
    for (const startFruit of ROW_1_BASE) {
      if (occupied[startFruit]) dfs(startFruit, [startFruit]);
    }
    return bestPath;
  }

  function hasPathToSandiaForState(stateObj, owner) {
    return getWinningPathFruitsForState(stateObj, owner).length >= 4;
  }

  function getWinningPathFruits(owner) {
    return getWinningPathFruitsForState(gameState, owner);
  }

  function hasPathToSandia(owner) {
    return hasPathToSandiaForState(gameState, owner);
  }

  function resolveCombat(attackerState, defenderState) {
    if (attackerState === defenderState) return 'tie';
    if (
      (attackerState === 'podrida' && defenderState === 'madura') ||
      (attackerState === 'madura' && defenderState === 'verde') ||
      (attackerState === 'verde' && defenderState === 'podrida')
    ) return 'win';
    return 'lose';
  }

  function getEnemyRole() {
    return myRole === 'p1' ? 'p2' : 'p1';
  }

  function isMyTurn() {
    return gameState && !gameState.winner && gameState.turn === myRole;
  }

  function handleSelectHand(idx) {
    if (!canStillPlayInTurn()) return;
    activeSemillaSlot = null;
    activeSemillaFruit = null;
    activeBatidoSlot = null;
    selectedHandIndex = (selectedHandIndex === idx) ? null : idx;
    renderAll();
  }

  function handleToggleAttack() {
    if (!canStillPlayInTurn() || gameState.attackedThisTurn) return;
    activeSemillaSlot = null;
    activeSemillaFruit = null;
    activeBatidoSlot = null;
    attackMode = !attackMode;
    renderAll();
  }

  async function handleActivatorClick(slotIdx) {
    if (!canStillPlayInTurn()) return;
    const myActs = gameState.activators[myRole];
    const currentTrap = myActs[slotIdx];
    const myHand = gameState.hands[myRole];
    const selectedCard = selectedHandIndex !== null ? myHand[selectedHandIndex] : null;

    if (!currentTrap && selectedCard && SPECIAL_TYPES.includes(selectedCard.fruit)) {
      const next = structuredClone(gameState);
      next.activators[myRole][slotIdx] = { type: selectedCard.fruit };
      next.hands[myRole].splice(selectedHandIndex, 1);
      next.lastLog = `${myRole === 'p1' ? 'Jugador 1' : 'Jugador 2'} colocó un activador oculto.`;
      selectedHandIndex = null;
      await saveGameState(next);
      return;
    }

    if (!currentTrap) return;
    const enemyRole = getEnemyRole();
    const actorName = myRole === 'p1' ? 'Jugador 1' : 'Jugador 2';

    if (currentTrap.type === 'gusano') {
      if (gameState.sandiaOwner !== enemyRole) {
        alert('El rival aún no ha colocado la Sandía en la meta. El Gusano espera a que la ponga.');
        return;
      }
      const next = structuredClone(gameState);
      next.sandiaOwner = null;
      next.sandiaCard = null;
      next.activators[myRole][slotIdx] = null;
      next.lastLog = `🐛 ¡${actorName} ACTIVÓ EL GUSANO! Se comió la Sandía del rival y frenó su victoria.`;
      await saveGameState(next);
      return;
    }

    if (currentTrap.type === 'semilla') {
      activeBatidoSlot = null;
      activeSemillaFruit = null;
      activeSemillaSlot = (activeSemillaSlot === slotIdx) ? null : slotIdx;
      renderAll();
      return;
    }

    if (currentTrap.type === 'batido') {
      activeSemillaSlot = null;
      activeSemillaFruit = null;
      activeBatidoSlot = (activeBatidoSlot === slotIdx) ? null : slotIdx;
      renderAll();
    }
  }

  async function executeSemillaFinal(fruitChoice, stateChoice) {
    if (!canStillPlayInTurn() || activeSemillaSlot === null) return;
    const availableStates = getAvailableStatesForFruit(fruitChoice);
    if (!availableStates.includes(stateChoice)) return;

    const next = structuredClone(gameState);
    const actorName = myRole === 'p1' ? 'Jugador 1' : 'Jugador 2';
    next.activators[myRole][activeSemillaSlot] = null;

    if (fruitChoice === 'sandia') {
      const enemyHasGusano = next.activators[getEnemyRole()].some(a => a && a.type === 'gusano');
      next.sandiaOwner = myRole;
      next.sandiaCard = { fruit: 'sandia', state: stateChoice };
      if (!enemyHasGusano) {
        next.winner = myRole;
        next.lastLog = `🌱🏆 ¡${actorName} activó SEMILLA, brotó una SANDÍA (${stateChoice.toUpperCase()}) y GANÓ LA PARTIDA!`;
      } else {
        next.lastLog = `🌱🍉 ¡${actorName} germinó una SANDÍA (${stateChoice.toUpperCase()}) con su Semilla! (Si el rival no usa Gusano en su turno, gana).`;
      }
    } else {
      next.board[myRole][fruitChoice] = { state: stateChoice, mode: 'avance' };
      next.lastFx = {
        id: `${Date.now()}-${Math.random()}`,
        type: 'summon',
        owner: myRole,
        fruit: fruitChoice
      };
      next.lastLog = `🌱 ¡${actorName} invocó ${fruitChoice.toUpperCase()} (${stateChoice}) con su Semilla!`;
    }

    activeSemillaSlot = null;
    activeSemillaFruit = null;
    await saveGameState(next);
  }

  async function executeBatidoLane(laneIndex) {
    if (!canStillPlayInTurn() || activeBatidoSlot === null) return;
    const lane = VERTICAL_LANES[laneIndex];
    if (!lane) return;

    const enemyRole = getEnemyRole();
    const actorName = myRole === 'p1' ? 'Jugador 1' : 'Jugador 2';

    const next = structuredClone(gameState);
    let removedCount = 0;
    for (const f of lane.fruits) {
      if (next.board[enemyRole][f]) {
        delete next.board[enemyRole][f];
        removedCount++;
      }
    }
    next.activators[myRole][activeBatidoSlot] = null;
    next.lastLog = `🥤 ¡${actorName} activó BATIDO vertical y licuó ${removedCount} fruta(s) en ${lane.label} del rival!`;
    activeBatidoSlot = null;
    await saveGameState(next);
  }

  async function handleSlotClick(slotOwner, fruit) {
    if (!canStillPlayInTurn()) return;
    const enemyRole = getEnemyRole();
    const myHand = [...gameState.hands[myRole]];

    if (attackMode) {
      const targetEnemy = (slotOwner === enemyRole) || (slotOwner === myRole && gameState.board[myRole][fruit] && gameState.board[enemyRole][fruit]);
      if (!targetEnemy) return;
      if (gameState.usedFruitAttacks[myRole][fruit]) return;
      const enemyCard = gameState.board[enemyRole][fruit];
      if (!enemyCard) return;

      let attackerState = null;
      let fromHand = false;

      if (selectedHandIndex !== null && myHand[selectedHandIndex]?.fruit === fruit) {
        attackerState = myHand[selectedHandIndex].state;
        fromHand = true;
      } else if (gameState.board[myRole][fruit]) {
        attackerState = gameState.board[myRole][fruit].state;
      } else {
        return;
      }

      const next = structuredClone(gameState);
      next.usedFruitAttacks[myRole][fruit] = true;
      next.attackedThisTurn = true;

      if (fromHand) {
        next.hands[myRole].splice(selectedHandIndex, 1);
      }

      const result = resolveCombat(attackerState, enemyCard.state);
      const actorName = myRole === 'p1' ? 'Jugador 1' : 'Jugador 2';

      if (result === 'win') {
        delete next.board[enemyRole][fruit];
        next.board[myRole][fruit] = { state: attackerState, mode: 'avance' };
        next.lastLog = `⚡ ¡${actorName} se teletransportó con ${fruit.toUpperCase()} (${attackerState}) y eliminó la del rival!`;
      } else if (result === 'lose') {
        if (!fromHand) delete next.board[myRole][fruit];
        next.lastLog = `⚡ ${actorName} atacó con ${fruit.toUpperCase()} (${attackerState}) pero perdió contra ${enemyCard.state}.`;
      } else {
        delete next.board[enemyRole][fruit];
        if (!fromHand) next.board[myRole][fruit] = { state: attackerState, mode: 'avance' };
        next.lastLog = `⚡ ¡Empate en ${fruit.toUpperCase()}! La carta rival cayó.`;
      }

      next.lastFx = {
        id: `${Date.now()}-${Math.random()}`,
        type: 'teleport_attack',
        attackerRole: myRole,
        defenderRole: enemyRole,
        fruit,
        attackerState
      };

      selectedHandIndex = null;
      attackMode = false;

      playTeleportAttackVisual(myRole, enemyRole, fruit, attackerState, async () => {
        await saveGameState(next);
      });
      return;
    }

    if (selectedHandIndex !== null && slotOwner === myRole) {
      const card = myHand[selectedHandIndex];
      if (!card || card.fruit !== fruit) return;
      if (!canPlaceFruitOnBoard(myRole, fruit)) return;

      const next = structuredClone(gameState);
      next.board[myRole][fruit] = { state: card.state, mode: 'avance' };
      next.hands[myRole].splice(selectedHandIndex, 1);
      next.lastFx = {
        id: `${Date.now()}-${Math.random()}`,
        type: 'summon',
        owner: myRole,
        fruit
      };
      next.lastLog = `✨ ¡${myRole === 'p1' ? 'Jugador 1' : 'Jugador 2'} invocó ${fruit.toUpperCase()} (${card.state})!`;
      selectedHandIndex = null;
      await saveGameState(next);
    }
  }

  async function handlePlaceSandia() {
    if (!canStillPlayInTurn() || selectedHandIndex === null) return;
    const card = gameState.hands[myRole][selectedHandIndex];
    if (!card || card.fruit !== 'sandia') return;
    if (!hasPathToSandia(myRole)) return;

    const enemyRole = getEnemyRole();
    const enemyHasGusano = gameState.activators[enemyRole].some(a => a && a.type === 'gusano');
    const actorName = myRole === 'p1' ? 'Jugador 1' : 'Jugador 2';

    const next = structuredClone(gameState);
    next.hands[myRole].splice(selectedHandIndex, 1);
    next.sandiaOwner = myRole;
    next.sandiaCard = card;

    if (!enemyHasGusano) {
      next.winner = myRole;
      next.lastLog = `🏆 ¡${actorName} INVOCÓ LA SANDÍA (${card.state.toUpperCase()}) Y GANÓ LA PARTIDA! 🏆`;
    } else {
      next.lastLog = `🍉 ¡${actorName} colocó la SANDÍA (${card.state.toUpperCase()})! Si el rival no usa Gusano en su turno, ¡gana!`;
    }

    selectedHandIndex = null;
    await saveGameState(next);
  }

  async function handleEndTurn(byTimeout = false) {
    if (!isMyTurn()) return;
    const nextRole = getEnemyRole();
    const next = structuredClone(gameState);

    if (next.sandiaOwner === nextRole) {
      next.winner = nextRole;
      next.lastLog = `🏆 ¡${nextRole === 'p1' ? 'JUGADOR 1' : 'JUGADOR 2'} SOSTUVO LA SANDÍA Y GANÓ LA PARTIDA! 🏆`;
      await saveGameState(next);
      return;
    }

    let drewNote = ' (mazo vacío)';
    if (next.deck.length > 0) {
      const drawn = next.deck.pop();
      next.hands[nextRole].push(drawn);
      drewNote = ' (+1 carta automática)';
    }

    const prefix = byTimeout ? '⏱ Tiempo agotado. ' : '';
    next.turn = nextRole;
    next.turnStartedAt = Date.now();
    next.attackedThisTurn = false;
    next.lastLog = `${prefix}Turno de ${next.turn === 'p1' ? 'Jugador 1' : 'Jugador 2'}${drewNote}.`;
    selectedHandIndex = null;
    attackMode = false;
    activeSemillaSlot = null;
    activeSemillaFruit = null;
    activeBatidoSlot = null;
    await saveGameState(next);
  }

  function renderActivators(containerId, owner) {
    const col = document.getElementById(containerId);
    col.innerHTML = `<div class="act-header">Trampas</div>`;
    const list = gameState.activators[owner] || [null, null, null];
    const myHand = gameState.hands[myRole] || [];
    const selectedCard = selectedHandIndex !== null ? myHand[selectedHandIndex] : null;

    list.forEach((item, idx) => {
      const slot = document.createElement('div');
      slot.className = 'act-slot';

      if (owner === myRole) {
        if (!item) {
          slot.textContent = '+ Vacío';
          if (canStillPlayInTurn() && selectedCard && SPECIAL_TYPES.includes(selectedCard.fruit)) {
            slot.classList.add('highlight');
          }
        } else {
          slot.classList.add('filled-own');
          const icon = item.type === 'gusano' ? '🐛' : item.type === 'semilla' ? '🌱' : '🥤';
          slot.innerHTML = `<div>${icon}</div><div>${item.type.toUpperCase()}</div>`;
        }
        slot.onclick = () => handleActivatorClick(idx);
      } else {
        if (!item) {
          slot.textContent = 'Vacío';
        } else {
          slot.classList.add('filled-enemy');
          slot.innerHTML = `<div>❓</div><div>OCULTA</div>`;
        }
      }

      col.appendChild(slot);
    });
  }

  function renderEffectModal() {
    const modal = document.getElementById('effect-modal');
    const title = document.getElementById('effect-title');
    const opts = document.getElementById('effect-options');
    opts.innerHTML = '';

    if (!canStillPlayInTurn() || (activeSemillaSlot === null && activeBatidoSlot === null)) {
      modal.classList.remove('open');
      return;
    }

    modal.classList.add('open');

    if (activeSemillaSlot !== null) {
      if (!activeSemillaFruit) {
        title.textContent = '🌱 SEMILLA ACTIVADA: Elige la fruta que te falta (solo estados libres):';
        const candidateFruits = FRUITS.filter(f =>
          !gameState.board[myRole][f] &&
          canPlaceFruitOnBoard(myRole, f) &&
          getAvailableStatesForFruit(f).length > 0
        );
        if (hasPathToSandia(myRole) && gameState.sandiaOwner !== myRole && getAvailableStatesForFruit('sandia').length > 0) {
          candidateFruits.push('sandia');
        }

        if (candidateFruits.length === 0) {
          title.textContent = '🌱 No hay frutas disponibles con estados libres para germinar ahora.';
        } else {
          candidateFruits.forEach(f => {
            const freeStates = getAvailableStatesForFruit(f);
            const b = document.createElement('button');
            b.className = 'btn btn-draw';
            b.textContent = f === 'sandia'
              ? `🍉 SANDÍA (${freeStates.join(', ')})`
              : `${f.toUpperCase()} (${freeStates.join(', ')})`;
            b.onclick = () => {
              activeSemillaFruit = f;
              renderAll();
            };
            opts.appendChild(b);
          });
        }
      } else {
        const freeStates = getAvailableStatesForFruit(activeSemillaFruit);
        title.textContent = `🌱 ${activeSemillaFruit.toUpperCase()}: Elige el estado libre que no esté ocupado:`;
        freeStates.forEach(st => {
          const b = document.createElement('button');
          b.className = 'btn btn-draw';
          b.textContent = st.toUpperCase();
          b.onclick = () => executeSemillaFinal(activeSemillaFruit, st);
          opts.appendChild(b);
        });

        const backBtn = document.createElement('button');
        backBtn.className = 'btn btn-role';
        backBtn.textContent = 'Cambiar fruta';
        backBtn.onclick = () => { activeSemillaFruit = null; renderAll(); };
        opts.appendChild(backBtn);
      }

      const cancel = document.createElement('button');
      cancel.className = 'btn btn-role';
      cancel.textContent = 'Cancelar';
      cancel.onclick = () => { activeSemillaSlot = null; activeSemillaFruit = null; renderAll(); };
      opts.appendChild(cancel);
      return;
    }

    if (activeBatidoSlot !== null) {
      title.textContent = '🥤 BATIDO VERTICAL ACTIVADO: Elige qué línea vertical del rival quieres licuar:';
      VERTICAL_LANES.forEach((lane, idx) => {
        const b = document.createElement('button');
        b.className = 'btn';
        b.textContent = lane.label;
        b.onclick = () => executeBatidoLane(idx);
        opts.appendChild(b);
      });

      const cancel = document.createElement('button');
      cancel.className = 'btn btn-role';
      cancel.textContent = 'Cancelar';
      cancel.onclick = () => { activeBatidoSlot = null; renderAll(); };
      opts.appendChild(cancel);
    }
  }

  function renderFieldRows(containerId, owner, inverted) {
    const container = document.getElementById(containerId);
    container.innerHTML = '';
    const rows = inverted
      ? [ROW_1_BASE, ROW_2, ROW_3, ROW_4]
      : [ROW_4, ROW_3, ROW_2, ROW_1_BASE];

    const activePath = getWinningPathFruits(owner);
    const myHand = gameState.hands[myRole] || [];
    const selectedCard = selectedHandIndex !== null ? myHand[selectedHandIndex] : null;
    const enemyRole = getEnemyRole();

    rows.forEach(rowFruits => {
      const rowDiv = document.createElement('div');
      rowDiv.className = 'row';

      rowFruits.forEach(fruit => {
        const slot = document.createElement('div');
        slot.className = 'slot';
        slot.dataset.fruit = fruit;
        if (activePath.includes(fruit)) slot.classList.add('path-active');
        if (pendingHitKey === `${owner}:${fruit}`) slot.classList.add('hit-flash');

        if (canStillPlayInTurn()) {
          if (selectedCard && owner === myRole && selectedCard.fruit === fruit && canPlaceFruitOnBoard(myRole, fruit)) {
            slot.classList.add('highlight');
          }
          if (attackMode && owner === enemyRole && gameState.board[enemyRole][fruit] && !gameState.usedFruitAttacks[myRole][fruit]) {
            const hasAttacker = (selectedCard?.fruit === fruit) || Boolean(gameState.board[myRole][fruit]);
            if (hasAttacker) slot.classList.add('targetable');
          }
        }

        slot.onclick = () => handleSlotClick(owner, fruit);

        const content = document.createElement('div');
        content.className = 'slot-content';
        content.innerHTML = `<div class="slot-title">${fruit.toUpperCase()}</div>`;

        const placed = gameState.board[owner][fruit];
        if (placed) {
          const cardEl = document.createElement('div');
          const shouldAnimateSummon = pendingSummonKey === `${owner}:${fruit}`;
          cardEl.className = `board-card state-${placed.state} ${shouldAnimateSummon ? 'invoked-anim' : ''}`;
          cardEl.style.backgroundImage = `url('${getCardImagePath(fruit, placed.state, placed.mode)}')`;
          cardEl.innerHTML = `<span class="card-tag">${fruit}</span><span class="card-tag">${placed.state}</span>`;
          content.appendChild(cardEl);
        }

        slot.appendChild(content);
        rowDiv.appendChild(slot);
      });

      container.appendChild(rowDiv);
    });
  }

  function renderAll() {
    if (!gameState) return;
    const enemyRole = getEnemyRole();
    const myHand = gameState.hands[myRole] || [];
    const enemyHand = gameState.hands[enemyRole] || [];
    const canPlayNow = canStillPlayInTurn();

    document.getElementById('role-p1-btn').classList.toggle('active', myRole === 'p1');
    document.getElementById('role-p2-btn').classList.toggle('active', myRole === 'p2');

    document.getElementById('deck-counter').textContent = `Mazo: ${gameState.deck.length}`;
    document.getElementById('log').textContent = gameState.lastLog;
    renderTimerBadge();

    const enemyFieldCount = countFieldFruits(gameState, enemyRole);
    const myFieldCount = countFieldFruits(gameState, myRole);

    if (gameState.winner) {
      if (gameState.winner === 'draw') {
        document.getElementById('status-bar').textContent = '🤝 ¡EMPATE!';
      } else {
        document.getElementById('status-bar').textContent = gameState.winner === myRole ? '🏆 ¡GANASTE!' : '💀 GANÓ TU RIVAL';
      }
    } else if (isMyTurn()) {
      document.getElementById('status-bar').textContent = canPlayNow
        ? `TU TURNO (${myRole === 'p1' ? 'J1' : 'J2'})`
        : '⏱ Tiempo agotado: pasando turno...';
    } else {
      document.getElementById('status-bar').textContent = `Turno rival (${gameState.turn === 'p1' ? 'J1' : 'J2'})`;
    }

    document.getElementById('top-field-title').textContent = `RIVAL (${enemyRole === 'p1' ? 'J1' : 'J2'})`;
    document.getElementById('bottom-field-title').textContent = `TU CAMPO (${myRole === 'p1' ? 'J1' : 'J2'})`;
    document.getElementById('top-count').textContent = `Campo: ${enemyFieldCount}/15 • Mano: ${enemyHand.length}`;
    document.getElementById('bottom-count').textContent = `Campo: ${myFieldCount}/15 • Mano: ${myHand.length}`;

    const myPath = getWinningPathFruits(myRole);
    const canWin = myPath.length >= 4;
    const selectedCard = selectedHandIndex !== null ? myHand[selectedHandIndex] : null;
    const sandiaSlot = document.getElementById('sandia-slot');
    sandiaSlot.classList.toggle('highlight', !!(canPlayNow && selectedCard?.fruit === 'sandia' && canWin));
    sandiaSlot.classList.toggle('occupied-sandia', Boolean(gameState.sandiaOwner && !gameState.winner));

    if (gameState.winner) {
      if (gameState.winner === 'draw') {
        document.getElementById('sandia-status').textContent = `🤝 Empate (${myFieldCount} vs ${enemyFieldCount} frutas)`;
      } else {
        const winStateText = gameState.sandiaCard?.state ? ` (${gameState.sandiaCard.state.toUpperCase()})` : '';
        const winnerLabel = gameState.winner === 'p1' ? 'Jugador 1' : 'Jugador 2';
        document.getElementById('sandia-status').textContent = `🏆 Ganador: ${winnerLabel}${winStateText}`;
      }
    } else if (gameState.sandiaOwner) {
      const sState = gameState.sandiaCard?.state ? gameState.sandiaCard.state.toUpperCase() : '';
      document.getElementById('sandia-status').textContent = `⚠️ Sandía ${sState} (${gameState.sandiaOwner === 'p1' ? 'J1' : 'J2'})`;
    } else {
      document.getElementById('sandia-status').textContent = canWin
        ? '✅ ¡Camino listo para Sandía!'
        : `Tu camino conectado: ${myPath.length}/4 escalones`;
    }

    document.getElementById('attack-btn').disabled = !canPlayNow || gameState.attackedThisTurn;
    document.getElementById('attack-btn').textContent = attackMode ? 'Cancelar' : `Ataque (${gameState.attackedThisTurn ? '1' : '0'}/1)`;
    document.getElementById('end-turn-btn').disabled = !isMyTurn();

    renderFieldRows('top-field', enemyRole, true);
    renderFieldRows('bottom-field', myRole, false);
    renderActivators('top-activators', enemyRole);
    renderActivators('bottom-activators', myRole);
    renderEffectModal();
    resizeLabCanvas();

    const handDiv = document.getElementById('hand');
    handDiv.innerHTML = '';
    myHand.forEach((card, idx) => {
      const el = document.createElement('div');
      const isSpecial = SPECIAL_TYPES.includes(card.fruit);
      el.className = `hand-card state-${card.state} ${idx === selectedHandIndex ? 'selected' : ''}`;
      el.style.backgroundImage = `url('${getCardImagePath(card.fruit, card.state, 'avance')}')`;
      const subLabel = isSpecial ? 'ACTIVADOR' : card.state;
      el.innerHTML = `<span class="card-tag">${card.fruit}</span><span class="card-tag">${subLabel}</span>`;
      el.onclick = () => handleSelectHand(idx);
      handDiv.appendChild(el);
    });
  }

  document.getElementById('join-room-btn').onclick = connectToRoom;
  document.getElementById('role-p1-btn').onclick = () => { myRole = 'p1'; selectedHandIndex = null; attackMode = false; activeSemillaSlot = null; activeSemillaFruit = null; activeBatidoSlot = null; renderAll(); };
  document.getElementById('role-p2-btn').onclick = () => { myRole = 'p2'; selectedHandIndex = null; attackMode = false; activeSemillaSlot = null; activeSemillaFruit = null; activeBatidoSlot = null; renderAll(); };
  document.getElementById('reset-game-btn').onclick = async () => {
    const fresh = createInitialGameState();
    await saveGameState(fresh);
  };
  document.getElementById('attack-btn').onclick = handleToggleAttack;
  document.getElementById('end-turn-btn').onclick = () => handleEndTurn(false);
  document.getElementById('sandia-slot').onclick = handlePlaceSandia;

  connectToRoom();
</script>
</body>
</html>
