# AGENTS.md — Estándares obligatorios del Mini Arcade Launcher

Este documento es **obligatorio** para cualquier agente de IA (o persona) que cree, modifique o registre juegos en este proyecto. Léelo COMPLETO antes de escribir una sola línea de código. Si una regla entra en conflicto con tu preferencia personal, **gana la regla de este documento**.

---

## 1. Estructura del proyecto

```
ArcadeLauncher/
├─ AGENTS.md                  ← este archivo (no tocar sin pedido explícito)
├─ capacitor.config.json      ← appId: com.yo.arcadelauncher, webDir: "www"
├─ android/                   ← proyecto Android nativo (Capacitor)
└─ www/                       ← raíz web servida por la app
   ├─ index.html              ← menú principal (launcher). NO duplicar lógica aquí
   ├─ icon.svg                ← icono vectorial del launcher
   └─ juegos/                 ← TODOS los juegos viven aquí, uno por archivo
      └─ <nombre-juego>.html  ← autocontenido, ver regla 2
```

- Cada juego nuevo se crea en `www/juegos/<nombre-juego>.html`. Nombre en minúsculas, sin espacios ni tildes (ej. `snake.html`, `breakout2k.html`).
- **NUNCA** crear `sw.js`, `manifest.json`, carpetas de assets externas, ni archivos `.css`/`.js` sueltos para un juego.

---

## 2. Reglas de juego (OBLIGATORIAS)

### 2.1 Archivo único autocontenido
- Todo el juego (HTML + CSS + JS + audio) vive en **un solo archivo `.html`**.
- Prohibido: `sw.js`, `manifest.json`, imports de librerías externas (sin CDN, sin npm), `fetch` a recursos remotos.
- Todo el audio se genera con **Web Audio API** (osciladores, ruido). Prohibido archivos `.mp3`/`.wav`.

### 2.2 Layout vertical fijo
Todo juego debe aplicar exactamente este layout en su contenedor raíz:

```css
html, body {
  height: 100dvh;
  margin: 0;
  overflow: hidden;
  touch-action: none;
  user-select: none;
  -webkit-user-select: none;
}
body {
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  padding-top: max(env(safe-area-inset-top), 24px);
  padding-bottom: max(env(safe-area-inset-bottom), 16px);
}
```

- **Viewport meta obligatorio** en el `<head>`:
  `<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">`
- Sin scroll, sin zoom accidental (`touch-action: none`), sin selección de texto.

### 2.3 Áreas seguras de Android
- `padding-top: max(env(safe-area-inset-top), 24px)` y `padding-bottom: max(env(safe-area-inset-bottom), 16px)` **siempre**.
- Nada interactivo puede quedar bajo la barra de estado ni bajo los gestos de navegación del sistema.

### 2.4 Estructura de 3 bloques (obligatoria)
El `<body>` debe contener exactamente tres bloques, en este orden:

**A) Barra superior compacta**
- Botón `← Menú` a la izquierda, con `href="../index.html"`.
- A la derecha: estadísticas compactas del juego y el récord (ej. `Puntos: 0 · 🏆 120`).
- Altura fija y pequeña (ej. `flex: 0 0 auto; padding: 6px 10px;`).

**B) Área central con `<canvas>`**
- Contenedor `flex: 1 1 auto; min-height: 0;` que envuelve el `<canvas>`.
- El canvas se escala **dinámicamente por JavaScript** con una función `fitCanvas()` que:
  1. Mide las alturas reales de la barra superior y la barra inferior con `getBoundingClientRect()`.
  2. Resta esas alturas + márgenes del alto disponible (`innerHeight` menos paddings).
  3. Ajusta `canvas.width`/`canvas.height` (píxeles CSS) para que **nada se recorte nunca**.
- `fitCanvas()` debe llamarse al iniciar, en `resize`, en `orientationchange` y antes de empezar cada partida si cambió el layout.
- El canvas nunca lleva `width="800" height="600"` fijo sin `fitCanvas()`; el tamaño lo manda el JS.

**C) Barra inferior de controles táctiles**
- Controles en **UNA sola fila horizontal** (`flex-direction: row; flex-wrap: nowrap;`).
- Botones grandes (mín. ~56px de alto) aptos para pulgar, con `touch-action: manipulation`.
- Soporte táctil obligatorio: `pointerdown`/`pointerup`/`pointercancel` (no solo `click`).

### 2.5 Récords en localStorage (exactitud obligatoria)
- El récord es **numérico** y se guarda con la clave EXACTA declarada en el registro `JUEGOS` (`claveRecord`).
- Ejemplo en el juego:

```js
function guardarRecord(nuevoPuntaje){
  const anterior = Number(localStorage.getItem(claveRecord)) || 0;
  if (nuevoPuntaje > anterior) {
    localStorage.setItem(claveRecord, String(Math.floor(nuevoPuntaje)));
  }
}
```

- La clave `claveRecord` declarada en `www/index.html` (arreglo `JUEGOS`) y la usada dentro del juego deben ser **idénticas, carácter por carácter**.
- El juego debe leer el récord al cargar y mostrarlo en la barra superior (bloque A).

---

## 3. Registro en el menú principal

Cada juego nuevo debe añadirse al arreglo `JUEGOS` de `www/index.html` con este formato exacto:

```js
{
  id: 'snake',                        // único, minúsculas, sin espacios
  titulo: 'Snake Neón',
  genero: 'Arcade',                   // usado por el filtro de géneros
  descripcion: 'Come, crece y no choques.',
  archivo: 'juegos/snake.html',       // ruta relativa a www/
  claveRecord: 'record_snake',        // clave EXACTA de localStorage
  icono: '🐍',                        // emoji o URL/ruta de imagen
  color: '#00ff9d'                    // color neón de la tarjeta
}
```

- El menú lee el récord con `localStorage.getItem(claveRecord)` y se refresca en el evento `pageshow` (bfcache). No tocar esa lógica.
- Estética del juego coherente con el launcher: tema oscuro tipo consola portátil (`#05070f`, `#0d1226`) + neones (`#00f0ff`, `#ff2ea6`, `#ffe600`, `#00ff9d`).

---

## 4. Plantilla mínima de referencia

Todo `www/juegos/*.html` debe seguir este esqueleto (adaptar contenido, no la estructura):

```html
<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Mi Juego</title>
<style>
  /* …estética neón… */
  html,body{height:100dvh;margin:0;overflow:hidden;touch-action:none;user-select:none}
  body{display:flex;flex-direction:column;justify-content:space-between;
       padding-top:max(env(safe-area-inset-top),24px);
       padding-bottom:max(env(safe-area-inset-bottom),16px);
       background:#05070f;color:#e8ecff;font-family:system-ui,sans-serif}
  #barraSup{flex:0 0 auto;display:flex;justify-content:space-between;align-items:center;padding:6px 10px}
  #barraSup a{color:#00f0ff;text-decoration:none;border:1px solid #00f0ff55;border-radius:10px;padding:6px 12px}
  #zonaCanvas{flex:1 1 auto;min-height:0;display:flex;align-items:center;justify-content:center}
  #barraInf{flex:0 0 auto;display:flex;flex-direction:row;flex-wrap:nowrap;gap:10px;justify-content:center;padding:8px}
</style>
</head>
<body>
  <!-- A) Barra superior -->
  <div id="barraSup">
    <a href="../index.html">← Menú</a>
    <div id="stats">Puntos: <span id="puntos">0</span> · 🏆 <span id="record">0</span></div>
  </div>

  <!-- B) Canvas central -->
  <div id="zonaCanvas"><canvas id="canvas"></canvas></div>

  <!-- C) Controles táctiles (una fila) -->
  <div id="barraInf">
    <button>◀</button><button>▼</button><button>▲</button><button>▶</button>
  </div>

<script>
'use strict';
const claveRecord = 'record_mi_juego'; // DEBE coincidir con el registro JUEGOS

const canvas = document.getElementById('canvas');
const ctx = canvas.getContext('2d');

// Escalado dinámico: resta alturas medidas de barras superior/inferior y márgenes
function fitCanvas(){
  const sup = document.getElementById('barraSup').getBoundingClientRect().height;
  const inf = document.getElementById('barraInf').getBoundingClientRect().height;
  const cs = getComputedStyle(document.body);
  const padTop = parseFloat(cs.paddingTop), padBot = parseFloat(cs.paddingBottom);
  const margen = 16; // margen de seguridad
  const w = document.body.clientWidth - 20;
  const h = window.innerHeight - padTop - padBot - sup - inf - margen * 2;
  canvas.width = Math.max(1, Math.floor(w));
  canvas.height = Math.max(1, Math.floor(h));
}
window.addEventListener('resize', fitCanvas);
window.addEventListener('orientationchange', fitCanvas);

// Audio con Web Audio API (prohibido archivos de audio)
let audioCtx = null;
function pitido(freq = 440, dur = 0.08, tipo = 'square'){
  audioCtx = audioCtx || new (window.AudioContext || window.webkitAudioContext)();
  const osc = audioCtx.createOscillator(), gain = audioCtx.createGain();
  osc.type = tipo; osc.frequency.value = freq;
  gain.gain.setValueAtTime(0.15, audioCtx.currentTime);
  gain.gain.exponentialRampToValueAtTime(0.001, audioCtx.currentTime + dur);
  osc.connect(gain).connect(audioCtx.destination);
  osc.start(); osc.stop(audioCtx.currentTime + dur);
}

// Récord
const recordEl = document.getElementById('record');
recordEl.textContent = Number(localStorage.getItem(claveRecord)) || 0;
function guardarRecord(p){
  const ant = Number(localStorage.getItem(claveRecord)) || 0;
  if (p > ant){ localStorage.setItem(claveRecord, String(Math.floor(p))); recordEl.textContent = Math.floor(p); }
}

fitCanvas();
// …bucle del juego con requestAnimationFrame, controles con pointerdown/pointerup…
</script>
</body>
</html>
```

---

## 5. Checklist final antes de dar un juego por terminado

- [ ] Un solo archivo `.html` en `www/juegos/`, sin `sw.js` ni `manifest.json`.
- [ ] Audio 100% Web Audio API, sin archivos externos.
- [ ] `100dvh` + `overflow:hidden` + `touch-action:none` + `user-select:none`.
- [ ] Paddings de área segura con `max(env(safe-area-inset-*), …)`.
- [ ] 3 bloques: barra sup (`← Menú` → `../index.html`) / canvas con `fitCanvas()` / barra inf en una fila.
- [ ] Nada se recorte en varios tamaños de pantalla (probar `fitCanvas()` con resize).
- [ ] Récord numérico guardado con la `claveRecord` EXACTA del registro.
- [ ] Entrada añadida al arreglo `JUEGOS` de `www/index.html`.

## 6. Build / despliegue en Android

```bash
npx cap sync android        # copia www/ al proyecto nativo
npx cap open android        # abre Android Studio (opcional)
```

No modificar `capacitor.config.json` ni `android/` para añadir juegos; el trabajo es siempre en `www/`.